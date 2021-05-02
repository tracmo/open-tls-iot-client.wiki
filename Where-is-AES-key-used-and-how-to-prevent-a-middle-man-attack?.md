# AES Key and the One-Time-Password

It has been very secured that your MQTT communication is protected by the X.509 certificate-key pair in the TLS layer. Almost, there is one more thing you might forget, the MQTT broker itself. Say, you are using the MQTT communication to control your door-lock. The message sent from your phone to the lock is encrypted. If someone else captured the message, even the someone cannot decrypt the message content, this middle-man can reuse the captured message to control your lock.

<img src="images/figures/middleman.png" width="90%" alt="the middle-man"/>