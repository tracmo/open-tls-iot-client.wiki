# How to add mobile notifications

Since all the messages are going to AWS IoT, you can define the AWS IoT ACT engine rule to get the notifications when there is a new MQTT message triggered.

<img src="images/webhook/notification.png" width="25%" alt="mobile notification"/>

You can also generate logs of all the triggered events.

<img src="images/webhook/filelog.png" width="80%" alt="mobile notification"/>

## IFTTT

We are using the IFTTT service to accomplish this task. You need an account in IFTTT.

Explore the webhook service.

<img src="images/webhook/ifttt-service.png" width="80%" alt="IFTTT Service"/>

Activate the service, then go to its Documentation.

<img src="images/webhook/ifttt-doc.png" width="80%" alt="IFTTT Documentation"/>

You will see your IFTTT webhook API key.

<img src="images/webhook/ifttt-api.png" width="80%" alt="IFTTT API Key"/>

### Create IFTTT Applets

Once the webhook service is activated, you can create the IF-This-Then-That applets. You can create IF-Webhook-Then-Send_a_notification_from_IFTTT_app. You also need to install the IFTTT mobile app on your phone so you can receive the notification.

<img src="images/webhook/ifttt-applet.png" width="80%" alt="IFTTT Applet"/>

You can also create the IF-Webhook-Then-Dropbox_append_to_a_text_file to generate the event logs sent through Dropbox.

## Webhook Lambda Function

We will need to build the Lambda function to be used in AWS Lambda, a serverless cloud. The source of this project was developed by Golang, so you will need the Golang SDK.

[The Go Language](https://golang.org/)

It is a simple Go code. [The Webhook Code](https://github.com/tracmo/open-tls-iot-client/tree/main/ifttt_webhook)

Modify the code with your IFTTT API key and the event name when you created the applets.

Build the code with the target platform linux.

```text
GOOS=linux go build
```

Zip the built binary file.

## Create IAM for the Lambda function

Let's go back to AWS console. We need to create a new IAM role for the Lambda function to run.

<img src="images/webhook/iam-console.png" width="80%" alt="IAM Console"/>

Create a new role.

<img src="images/webhook/iam-create-role1.png" width="80%" alt="IAM Role"/>

Select 'AWS service' as the type of the trusted entity. Choose 'Lambda' for the use case.

<img src="images/webhook/iam-create-role2.png" width="80%" alt="IAM Role"/>

Let's make it simple to choose 'AWSLambda_FullAccess' as the permission policy. If you are familiar with the AWS IAM, you can narrow down the permission selections on this role.

<img src="images/webhook/iam-create-role3.png" width="80%" alt="IAM Role"/>

Let's call this role 'IFTTT', and create it.

<img src="images/webhook/iam-create-role4.png" width="80%" alt="IAM Role"/>

