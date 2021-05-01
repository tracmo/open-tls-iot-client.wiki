# Use AWS IoT to make your own MQTT Broker

AWS IoT is a component of the AWS cloud.  You can create a free account to start using the service. Since the traffic of this application is quite low, the cost should be covered by its free-tier pricing.

[AWS Console](https://aws.amazon.com/)

A lot of other cloud service providers have the similar MQTT service component. We will use AWS IoT as an example.

# Create AWS IoT policy

After you log in the AWS cloud, go to AWS IoT. 

<img src="images/aws/iotcore.png" width="90%" alt="AWS IoT"/>

Go to Policies -> Create a policy.

<img src="images/aws/policy-1.png" width="90%" alt="create a policy"/>

Let's give the policy a name, mycontrol. This policy needs to grant 4 different permissions.

## Actions to allow

| Action        | Descriptions |
|---------------|--------------|
| iot:Connect   | Determine the client IDs that are allowed to connect. Let's make a simple one by allowing all client IDs by using *. Replace replaceWithAClientId with a asterisk.|
| iot:Subscribe | Determine the topic that this client is allowed to subscribe. Since we already know the topic is mycontrol, replace replace replaceWithATopicFilter with topicfilter/mycontrol/*|
| iot:Publish   | Determine the topic that the client is allowed to publish messages to. Replace replaceWithATopic with topic/mycontrol/*|
| iot:Receive   | Determine the topic that the client can receive the messages from. Replace replaceWithATopic with topic/mycontrol/*|

<img src="images/aws/policy-2.png" width="90%" alt="policy actions"/>

Now you have a policy named **mycontrol**

<img src="images/aws/policy-3.png" width="90%" alt="policy created"/>

## Create certificate-key pair

Go to Certificates -> Create a certificate.

<img src="images/aws/certificate-1.png" width="90%" alt="create a certificate"/>

Let's use the simple step by letting AWS IoT create the certificate for us.

<img src="images/aws/certificate-2.png" width="90%" alt="one-click certificate"/>

Make sure the certificate, the private key, and the public key are all downloaded. Once you leave this page, there is no way you can download them again. The public key is not actually used for this application.

<img src="images/aws/certificate-3.png" width="90%" alt="certificate download"/>

### Attach a policy

Click **Attach a policy**. You can see the policy, mycontrol, we just created is listed there. Check the policy, mycontrol, then click Done.

<img src="images/aws/certificate-4.png" width="90%" alt="certificate policy"/>

### Activate the certificate

You need to activate the certificate before you can use it.

<img src="images/aws/certificate-5.png" width="90%" alt="certificate activation"/>

Congratulations, your X.509 certificate-key pair is ready to go.

<img src="images/aws/certificate-6.png" width="90%" alt="certificate activated"/>

## Build with the ESP32 client

The downloaded X.509 certificate-pair shall be placed in the esp32/main/certs. Rename the certificate to my-tls-certificate.pem.crt and the private key to my-tls-private.pem.key. Build the ESP32 client with it.

<img src="images/aws/esp32-cert.png" width="60%" alt="ESP32 certificate"/>

## X.509 certificate-key pair for the app

The same downloaded X.509 certificate-pair is also used in the app. Paste the content of the certificate to the system settings -> Certificate and the private key to the system settings -> Private Key. You are good to go.
