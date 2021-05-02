# AES Key and the encrypted timestamp

It has been very secured that your MQTT communication is protected by the X.509 certificate-key pair in the TLS layer. Almost, there is one more thing you might forget, the MQTT broker itself. Say, you are using the MQTT communication to control your door lock. The message sent from your phone to the lock is encrypted. If someone else, the middle-man, captured the message, even the middle-man cannot decrypt the message content, this middle-man can reuse the captured message to control your door lock.

<img src="images/figures/middleman.png" width="90%" alt="the middle-man"/>

## The encrypted timestamp

To avoid the middle-man attack, you have to make the communication messages changing over time. Both the ESP32 client and the smartphone app client get synchronized with the same UTC clock. If you are using the **%T** meta word in the MQTT message, the app client will replace the %T with the AES-128-ECB encrypted timestamp based on UTC every time when the message is sent out.

For example, if the message defined in the button looks like the message below.

```JSON
{
    "ACTION": "ON",
    "OTP": "%T"
}
```

When the message is sent, the app actually sends the following message.

```JSON
{
    "ACTION": "ON",
    "OTP": "567a3b23b683d8488d5d40d2a56e31d2"
}
```

[Remember to configure the Timestamp Key in the system settings of the app.](https://github.com/tracmo/open-tls-iot-client/wiki/App-User-Instructions#timestamp-key)

Currently, the app supports only single %T. If your message contains more than one %T meta word, only the first one will be replaced.

## The timestamp

The plaintext timestamp data structure is defined below.

```C
Struct plainText {
	uint32_t random1;
	uint32_t GMT_EPOCH;
	uint32_t random3;
	uint8_t ramdom4[3];
	uint8_t checksum; 
};
```

Random1, random3, random4 are all random numbers to increase the entropy of the message. GMT_EPOCH is the UTC EPOCH time. When convert the values to a string, little-endian is used to encode the message.

<img src="images/figures/timestamp.png" width="100%" alt="timestamp"/>