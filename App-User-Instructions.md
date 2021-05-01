# TLS IoT Tool App User Instructions

This app can use X.509 certificate to communicate with the MQTT broker. Face ID/Touch ID is supported to provide a better on-device security. If you have all the required information for this app to communicate with the MQTT broker, it should be quite straight forward to use.

## The Main Screen

<img src="images/app/app-main-screen.png" width="40%" alt="The main screen"/>

This app supports maximum 4 buttons. Each button can be defined with its own MQTT message and the topic for the message to be sent to. The main screen is the first screen to open when the app is opened. If Face ID/Touch ID is enabled, the main screen will be opened after the Face ID/Touch ID authentication is passed. With the 4 buttons, you can send 4 different MQTT messages to the same broker. To configure the buttons and their message/topic, go to button editing. To setup the broker, go to the system settings.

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

## System Settings

System setting is the place to configure the MQTT broker information and some app features. Currently, this app supports single MQTT broker only. If you are interested in making it support multiple brokers, please contact us.

<img src="images/app/app-system-settings-1.png" width="40%" alt="The system settings"/>

### MQTT Endpoint

The MQTT Endpoint is from the setting of your AWS IoT account. (If you are using non-AWS, this is the address of your broker.) The TCP port number is 8883. The current app cannot use another port number, so please set your broker on 8883 only.

<img src="images/aws/endpoint.png" width="90%" alt="The system settings"/>

For the AWS IoT, it something like

```text
axxxxxxxxxxxxx-ats.iot.xx-xxxx-x.amazonaws.com
```

### Client ID

Client ID is for the broker to identify the MQTT client. It can be any string value. The most important rule is each client requires a unique client ID. If you are going to use multiple phones with this app and/or multiple ESP32 clients to communicate with the same MQTT broker, make sure each client has its own client ID. Just like the message topics, the client ID also requires the permissions from the policy attached to the certificate you are using with this app.

A client ID can be something like this, but you can invent your own:

```text
Client-c65b5995-cac7-4f73-846e-ccf40c357729
```

(The above is actually an 128-bit UUID.)

### Certificate

This is the X.509 certificate downloaded from the AWS IoT. There is a security policy attached to this certificate. The policy shall grant the permissions to the client ID and the topics of the messages you are going to use.

Please refer to [[How to create the AWS IoT device certificate?]] for more information.

The certificate should look like this:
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

