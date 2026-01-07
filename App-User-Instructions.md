# TLS IoT Tool App User Instructions

This app can use X.509 certificate to communicate with the MQTT broker. Face ID/Touch ID is supported to provide better on-device security. If you have all the required information for this app to communicate with the MQTT broker, it should be quite straightforward to use.

### More information about this app and the project

When I tried to build a smartphone-based garage door controller, I could not find a good alternative that could meet all my needs, especially the security features. Most apps that support makers use RESTful-based control. It is easy to use but lacks security. All I wanted was an end-to-end secured and easy-to-use app, so I decided to create a new one.

This is the app screen.

<img src="https://raw.githubusercontent.com/wiki/tracmo/open-tls-iot-client/images/app/app-main-screen-original.png" width="40%" alt="The app main screen"/>

The remote control box built with an ESP32-PICO-MINI-02 kit.

<img src="https://raw.githubusercontent.com/wiki/tracmo/open-tls-iot-client/images/demos/final_box.png" width="60%" alt="The remote control box"/>

This is the video to demonstrate how it works.

[![final testing](https://img.youtube.com/vi/s7u8p_ucmuI/0.jpg)](https://youtu.be/s7u8p_ucmuI "final testing")

For more information about this project, please check [the project page](https://github.com/tracmo/open-tls-iot-client).

***

## The Main Screen

<img src="images/app/app-main-screen.png" width="40%" alt="The main screen"/>

This app supports maximum 4 buttons. Each button can be defined with its own MQTT message and the topic for the message to be sent to. The main screen is the first screen to open when the app is opened. If Face ID/Touch ID is enabled, the main screen will be opened after the Face ID/Touch ID authentication is passed. With the 4 buttons, you can send 4 different MQTT messages to the same broker. To configure the buttons and their message/topic, go to button editing. To setup the broker, go to the system settings.

***

## Setting Buttons

<img src="images/app/app-button-settings.png" width="40%" alt="The button settings"/>

In the button setting mode, you can choose the button you want to edit.

## Editing A Button

<img src="images/app/app-button-editing.png" width="40%" alt="The button Editing"/>

### Title

The title to use displayed in the main screen for this button.

### MQTT Topic

Topic to send the message to when this button is triggered.
For example,

```text
mycontrol/ctrl
```

The topic requires the permission from the policy attached to the certificate used in the clients, including this app and the ESP32 client.

### Message

The message to be sent to the MQTT broker. The message can be anything. The sample message is for the ESP32 client. JSON is an easier choice for the control message.

```JSON
{
    "otp-auth":"%T",
    "command":1,
    "sender":"samson"
}
```

**%T** is a meta keyword. When the message is about to be sent out, '%T' will be replaced with the encrypted OTP message. Please refer to [[Where is AES key used and how to prevent a middle-man attack?]].
"command" is different for each button. In this example, 1 is open, 2 is stop, 3 is close, 4 is auto. "sender" will be used by the AWS IoT rule engine for a log, so you can find who did what from the log.

### Trashcan Icon

You can reset the settings of this button by clicking the trashcan icon.

***

## NFC Tag Triggers

The app supports triggering actions via NFC tags, allowing you to execute MQTT commands by simply tapping your phone on an NFC tag. This bypasses biometric authentication (Face ID/Touch ID) since the NFC tag itself serves as a physical authentication factor.

<img src="images/app/nfc_trigger.png" width="40%" alt="The NFC trigger configuration"/>

### Requirements

- **iOS Version**: iOS 14.0 or later on an iPhone with NFC capability (iPhone 7 or newer)
- **NFC Tags**: You must use tags with sufficient storage capacity. The minimum requirement is **NTAG215** (504 bytes) or larger (such as NTAG216 with 888 bytes). Smaller tags like NTAG213 (144 bytes) do not have enough capacity for the signed URLs.

> **Note:** NFC configuration options are automatically hidden on devices without NFC support.

### How NFC Triggers Work

1. Each action button can have up to 3 NFC secrets configured
2. When you write an NFC tag, the app generates a signed URL containing:
   - Action index (which button to trigger)
   - Timestamp (when the tag was written)
   - HMAC-SHA256 signature (cryptographic proof the tag was written by this app)
   - Note: The secret key is NOT written to the tag (stored securely in your phone's Keychain)
3. When you tap an NFC tag, iOS opens the app with the signed URL
4. The app verifies the signature and shows a **3-second confirmation dialog**
5. You can cancel the action during the countdown by tapping "Cancel"
6. After the countdown, the MQTT action executes automatically
7. A double haptic vibration confirms successful execution

### Security Model

- **HMAC-SHA256 Signature**: Each tag is cryptographically signed using a unique 32-byte secret. Only tags written by your app will work.
- **Per-Button Secrets**: Each button can have up to 3 different secrets, allowing multiple NFC tags for the same action.
- **No Expiry**: Tags work permanently. The signature (not timestamp) provides security.
- **Revocation**: Removing a secret from the app invalidates all NFC tags written with that secret.

### Configuring NFC Tags

In the button editing screen, you'll find an "NFC Tag Trigger" section:

1. **Write New Tag**: Creates a new NFC secret and writes it to a tag
   - Optionally enter a label (e.g., "Kitchen", "Bedroom") to identify the tag
   - Hold an NTAG215 or larger tag near your phone
   - The tag will be configured with a signed URL

2. **Import via QR Code**: Imports an NFC secret from another phone using QR code scanning
   - Useful for sharing NFC access between trusted devices
   - Both phones can use their own NFC tags with the same secret
   - Requires camera permission for QR code scanning

3. **Manage Secrets**: View and remove configured NFC secrets
   - Each secret shows its label and creation date
   - Removing a secret invalidates all tags using that secret

### Cross-Phone Sharing

NFC secrets can be shared between trusted devices using QR codes:

**To share a secret:**
1. Phone A opens the action's edit screen
2. Tap the QR code icon next to any configured NFC secret
3. A fullscreen QR code is displayed with a security warning
4. Phone B scans this QR code

**To import a secret:**
1. Phone B opens the same action's edit screen
2. Tap "Import via QR Code" button
3. Scan the QR code displayed on Phone A
4. Enter a label for the imported secret
5. Both phones can now write their own NFC tags with the shared secret

**Security Notes:**
- QR codes contain the secret key - only share with your own trusted devices
- A warning is displayed when showing QR codes
- Each phone should write its own NFC tags (tags are device-specific)
- Physical NFC tags from one phone will NOT work on another phone (tags only contain signatures, not secrets)
- Revoking a secret on one phone doesn't affect other phones that imported it

<img src="images/demos/nfc_tags.jpg" width="40%" alt="The NFC tags on car"/>

### Feedback

- **Double vibration**: Successful NFC action execution (distinct from normal button presses)
- **Single error vibration**: Action failed (e.g., MQTT connection issue)

### Technical Details

For developers and advanced users, here are the technical specifications:

- **NFC URL Scheme**: `smp://action?idx={index}&ts={timestamp}&sig={hmac}`
  - `idx`: Action button index (0-3)
  - `ts`: Unix timestamp when tag was written (used in signature computation, not validated for expiry)
  - `sig`: HMAC-SHA256 signature (lowercase hex)
  - Note: Secrets are NOT stored in NFC tags for security reasons
- **QR Code URL Scheme**: `smpshare://secret?idx={index}&key={secret}&label={label}`
  - Used for sharing secrets between trusted devices via QR codes
  - `idx`: Action button index (0-3)
  - `key`: 32-byte secret (lowercase hex)
  - `label`: Human-readable label for the secret
- **Secret Size**: 32 bytes (256 bits), stored as 64-character hex string
- **Signature Algorithm**: HMAC-SHA256 over payload `idx={index}&ts={timestamp}`
- **Storage**: NFC secrets are stored in iOS Keychain alongside other app settings
- **Confirmation**: 3-second countdown dialog with cancel option before action execution

***

## System Settings

System setting is the place to configure the MQTT broker information and some app features. Currently, this app supports single MQTT broker only. If you are interested in making it support multiple brokers, please contact us.

<img src="images/app/app-system-settings-1.png" width="40%" alt="The system settings"/>

### MQTT Endpoint

The MQTT Endpoint is from the setting of your AWS IoT account. (If you are using non-AWS, this is the address of your broker.) The TCP port number is 8883. The current app cannot use another port number, so please set your broker on 8883 only.

<img src="images/aws/endpoint.png" width="90%" alt="The MQTT endpoint"/>

For AWS IoT, it is something like

```text
axxxxxxxxxxxxx-ats.iot.xx-xxxx-x.amazonaws.com
```

### Client ID

Client ID is for the broker to identify the MQTT client. It can be any string value. The most important rule is each client requires a unique client ID. If you are going to use multiple phones with this app and/or multiple ESP32 clients to communicate with the same MQTT broker, make sure each client has its own client ID. Just like the message topics, the client ID also requires the permissions from the policy attached to the certificate you are using with this app.

A client ID can be something like this, but you can invent your own:

```text
Client-c65b5995-cac7-4f73-846e-ccf40c357729
```

(The above is actually a 128-bit UUID.)

### Certificate

This is the X.509 certificate downloaded from AWS IoT. There is a security policy attached to this certificate. The policy shall grant the permissions to the client ID and the topics of the messages you are going to use.

Please refer to [[How to create the AWS IoT device certificate?]] for more information.

The certificate looks like this:
(Do not use my sample, you need to prepare your own certificate.)

```text
-----BEGIN CERTIFICATE-----
MIIDWjCCAkKgAwIBAgIVAOA/9ypgBEuGEcvjrewIM3+1wr2IMA0GCSqGSIb3DQEB

...partially deleted so you don't use mine....

OmN/Z6B7YWJ2jKKiFS9X/Ov3bOz8CdNbbePpZjfY8LlXKCqC8aQhQOEdqQbxfViG
tm+9GVYCs+FSbYlAHW24wgcnPXe3H05tL93rm7vjVaZfCJlhNbDkgrl6ZuSOtcl9
4mZXi+jlUzRh0LvSqAXml4iTuSKOqOz7dHYsAv2iPXmlEjU6D9A5ynEgpq5xiQ==
-----END CERTIFICATE-----
```

### Private Key

The private key comes with the certificate you created. It is also downloaded from AWS IoT.

The private key looks like this:
(Again, do not use mine!)

```text
-----BEGIN RSA PRIVATE KEY-----
MIIEogIBAAKCAQEAp7W+S4i/MFLqn6phLPD1OHDC5t4VB1BTqXspEJ4Lq2uPB5zA

...partially deleted so you don't use mine....

DYCjAoGAHZ2UDk3DLBmjjPdJJpv9aDqZxfIpyi15f4XQdj7/VfJjaaNtPgf8rdm5
nQBFaj02zm/C/39vluXC4bIbtO6TEFGo8lktXRVItwg+L53ezMmZKDsyhTdNelNc
/QmClNpjxg2rbrf99rskL+k4PURQofAoqMN2o7Fs9Xcb8ed8VcA=
-----END RSA PRIVATE KEY-----
```

<img src="images/app/app-system-settings-2.png" width="40%" alt="certificate and private key"/>

You can have different X.509 certificate-key pairs for each client, so you can activate them or deactivate them separately. However, all the certificates require the same policy attachment to have the permissions.

### ROOT CA

The ROOT CA certificate is used to certify that your client is talking to the trusted broker, so you will not be hijacked by a fake service. You can leave it blank if you don't want to do a Root CA authentication against the broker you are talking to. Since our example is talking to AWS IoT, we will use the AWS Root CA1. Here is the information:

[AWS Server Authentication](https://docs.aws.amazon.com/iot/latest/developerguide/server-authentication.html)

This is AWS Root CA1:
(Ok, this one you can use mine, which is a public information from AWS.)

```text
-----BEGIN CERTIFICATE-----
MIIDQTCCAimgAwIBAgITBmyfz5m/jAo54vB4ikPmljZbyjANBgkqhkiG9w0BAQsF
ADA5MQswCQYDVQQGEwJVUzEPMA0GA1UEChMGQW1hem9uMRkwFwYDVQQDExBBbWF6
b24gUm9vdCBDQSAxMB4XDTE1MDUyNjAwMDAwMFoXDTM4MDExNzAwMDAwMFowOTEL
MAkGA1UEBhMCVVMxDzANBgNVBAoTBkFtYXpvbjEZMBcGA1UEAxMQQW1hem9uIFJv
b3QgQ0EgMTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALJ4gHHKeNXj
ca9HgFB0fW7Y14h29Jlo91ghYPl0hAEvrAIthtOgQ3pOsqTQNroBvo3bSMgHFzZM
9O6II8c+6zf1tRn4SWiw3te5djgdYZ6k/oI2peVKVuRF4fn9tBb6dNqcmzU5L/qw
IFAGbHrQgLKm+a/sRxmPUDgH3KKHOVj4utWp+UhnMJbulHheb4mjUcAwhmahRWa6
VOujw5H5SNz/0egwLX0tdHA114gk957EWW67c4cX8jJGKLhD+rcdqsq08p8kDi1L
93FcXmn/6pUCyziKrlA4b9v7LWIbxcceVOF34GfID5yHI9Y/QCB/IIDEgEw+OyQm
jgSubJrIqg0CAwEAAaNCMEAwDwYDVR0TAQH/BAUwAwEB/zAOBgNVHQ8BAf8EBAMC
AYYwHQYDVR0OBBYEFIQYzIU07LwMlJQuCFmcx7IQTgoIMA0GCSqGSIb3DQEBCwUA
A4IBAQCY8jdaQZChGsV2USggNiMOruYou6r4lK5IpDB/G/wkjUu0yKGX9rbxenDI
U5PMCCjjmCXPI6T53iHTfIUJrU6adTrCC2qJeHZERxhlbI1Bjjt/msv0tadQ1wUs
N+gDS63pYaACbvXy8MWy7Vu33PqUXHeeE6V/Uq2V8viTO96LXFvKWlJbYK8U90vv
o/ufQJVtMVT8QtPHRh8jrdkPSHCa2XV4cdFyQzR1bldZwgJcJmApzyMZFo6IQ6XU
5MsI+yMRQ+hDKXJioaldXgjUkK642M4UwtBV8ob2xJNDd2ZhwLnoQdeXeGADbkpy
rqXRfboQnoZsG4q5WTP468SQvvG5
-----END CERTIFICATE-----
```

### Timestamp Key

<img src="images/app/app-system-settings-3.png" width="40%" alt="AES key of the timestamp"/>

If you are using %T meta word in the message configured in the button settings, this is the AES key to encrypt the timestamp. The encrypted timestamp is for the ESP32 client to verify to avoid the middle-man attack. Please refer to [[Where is AES key used and how to prevent a middle-man attack?]] for more information.

The AES key is the 128-bit long AES-128 key in hex format (32 hexadecimal characters). It looks like this:
(Definitely don't use mine.)

```text
23557A788EDFA8AA88328CC7D87DDB11
```

***

### APP Features

<img src="images/app/app-system-settings-feature.png" width="40%" alt="The app features"/>

#### Touch ID/Face ID

You can enable the touch ID or Face ID features. Once it is enabled, you need to pass the Touch ID/Face ID authentication before you can reach the main screen of the app. Please be aware, unlike other apps, there is no backup method to bypass Touch ID/Face ID if it is enabled and you are unable to pass the authentication.

<img src="images/app/app-faceid.png" width="40%" alt="faceid"/>

#### Hide Unused Buttons

You may not have used all 4 buttons on the main screen. If you enable this feature, the main screen will not show button(s) that have an empty configuration.

***

### What if Face ID/Touch ID authentication fails?

The current implementation does not have the app-side PIN to be the alternative unlocking method. Phone master PIN easily gets peeked since it is frequently used. To make a better security with this app, once Face ID/Touch ID fails, there is no alternative way to unlock it.

***

## More information

For more information, please check [the wiki page of this project](https://github.com/tracmo/open-tls-iot-client/wiki).
