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


