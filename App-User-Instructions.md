# TLS IoT Tool App User Instructions

This app can use X.509 certificate to communicate with the MQTT broker. Face ID/Touch ID is supported to provide a better on-device security. If you have all the required information for this app to communicate with the MQTT broker, it should be quite straight forward to use.

## The Main Screen

<img src="images/app/app-main-screen.png" width="50%" alt="The main screen"/>

This app supports maximum 4 buttons. Each button can be defined with its own MQTT message and the topic for the message to be sent to. The main screen is the first screen to open when the app is opened. If Face ID/Touch ID is enabled, the main screen will be opened after the Face ID/Touch ID authentication is passed. With the 4 buttons, you can send 4 different MQTT messages to the same broker. To configure the buttons and their message/topic, go to button editing. To setup the broker, go to the system settings.

## Setting Buttons

<img src="images/app/app-button-settings.png" width="50%" alt="The button settings"/>

In the button setting mode, you can choose the button you want to edit.

## Editing A Button

<img src="images/app/app-button-editing.png" width="50%" alt="The button Editing"/>

### Title

The title to use displayed in the main screen for this button.

### MQTT Topic

Topic to send the message to when this button is triggered.

### Message

The message to be sent to the MQTT broker. **%T** is a meta keyword. When the message is about to be sent out, '%T' will be replaced with the encrypted OTP message. Please refer to [[Where is AES key used and how to prevent a middle-man attack?]].

### Trashcan Icon

You can reset the settings of this button by clicking the trashcan icon.
