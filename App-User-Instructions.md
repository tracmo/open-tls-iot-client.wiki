# TLS IoT Tool App User Instructions

This app can use X.509 certificate to communicate with the MQTT broker. Face ID/Touch ID is supported to provide a better on-device security. If you have all the required information for this app to communicate with the MQTT broker, it should be quite straight forward to use.

## The Main Screen

<img src="images/app/app-main-screen.png" width="30%" alt="The main screen"/>

This app supports maximum 4 buttons. Each button can be defined with its own MQTT message and the topic for the message to be sent to. The main screen is the first screen to open when the app is opened. If Face ID/Touch ID is enabled, the main screen will be opened after the Face ID/Touch ID authentication is passed.