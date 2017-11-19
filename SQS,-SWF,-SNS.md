

# SQS
* SQS **visibility timeout** is how the message is hidden from consumption of others when it is received, till the timeout hits. Within that period the consumer must call DeleteMessage (with receipt ID) to get it removed.
* The default time for SQS visibility timeout is 30 seconds and the max it can be is 12 hours.
* The valid properties of an SQS message are **Message ID** and **Body**. Each message receive a system assigned Message ID that SQS returns to you in the **SendMessage** response. The Message Body is composed of name/value pairs and the unstructured, uninterpreted content. (Name value pairs are Message Header Attributes that are shipped with the Body, although remain distinct part. There can be 10 attributes per message.
* The default message retention period in SQS queues is 4 days. Max is 14 days.
* Long polling is to make a looping poller periodic, with configurable wait-time between polls. While in wait the listener is active so any message will get immediately delivered. The wait-time can be between 1- 20 secs.
* SQS policy enables you to grant different AWS account permission to your SQS queues. This can also be done via IAM roles but this can be easier and quicker.

# SWF
* Think it as a fully-managed state tracker and task coordinator (orchestrator) in the Cloud.