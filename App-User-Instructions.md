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

The MQTT Endpoint is from the setting of your AWS IoT account. (If you are using non-AWS, this is the address of your broker.) The TCP port number is 8883. The current app cannot use another port number, so please set your broker on 8883 only.

<img src="images/aws/endpoint.png" width="90%" alt="The system settings"/>

For the AWS IoT, it something like

```text
axxxxxxxxxxxxx-ats.iot.us-xxxx-x.amazonaws.com
```
