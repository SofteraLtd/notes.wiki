* Overlaps with Solution Architect Associate 
* DynamoDB is covered in-depth
* Application Integration, Analytics and S3 sections

# EBS
* EBS and EC2 are in the same AZ
* Can modify the EBS volume on the fly w/o outage. (Can't modify the Magnetic volume!). You can change the size and storage type on the fly!
* To move an EBS volume from one AZ to another you need to create a snapshot first. You can create a new volume from the snapshot in a new AZ.
* To move an EC2 instance from one region to another, you take an AMI with snapshot, then copy the AMI/snapshot to the other region. In the new region then create an instance from that AMI.
* Snapshots are saved on S3 (point in time copy of vol). Snapshots are incremental. First snapshot takes time. Future are only incremental changes are stored.
* Volumes will ALWAYS be in the same AZ as your EC2 instance
* To move an EC2 volume from one AZ/Region to another, take a snap or an image of it, then copy it to the new AZ / Region.
* Snapshots of encrypted volumes are encrypted automatically. Also Volumes created from enc snaps are encrypted as well
* You can not share enc snaps with others or make them public, can only do if they are unencrypted
* Can't mount an EBS vol to 2 EC2 instances at the same time.
* On an EBS backed instance the default action is for the root EBS volume to be deleted when the instance is terminated. You can disable it though. Any additional volumes attached won't be deleted by default with termination. You must go and manually delete them.
* EBS root volumes of DEFAULT AMIs provided by Amazon cannot be encrypted. However you can use third part tools like bit locker to encrypt that root volume or you can use your own AMIs and when you create them at that time you have the option to encrypt the root volume.


# EFS
* Now in exam! 
* Allows multiple EC2 instances to connect to it. Use case is that of a file server
* It's block level storage but it is concurrent, highly available like S3

# CLI
* https://docs.aws.amazon.com/cli/latest/reference/ec2/
* *commands* important for exam:
    * describe-instances
    * describe-images
    * run-instances (to create a new instance)
    * terminate-instances
    * start-instances (start a stopped instance)

# Lambda
* Know various types of AWS services that can trigger a Lambda function e.g. API Gateway
`AWS IoT`
`Alexa Skills Kit`
`Alexa Smart Home`
`CloudWatch Events`
`CloudWatch Logs`
`CodeCommit`
`Cognito Sync Trigger`
`DynamoDB`
`Kinesis`
`S3`
`SNS `
* Lambda is an event driven compute service
* Multiple concurrent triggers will result in multiple concurrent invocations of Lambda functions (scales out well)
* Million free invocations per month. 0.20 dollar per 1 million requests thereafter. Highly disruptive tech as far as cost is concerned!
* Node JS, Java, Python and C# are supported langs
* Function has a **max exec duration of 5 mins**. If your fun is taking longer then you need to break it down into multiple functions
* Provides continuous scaling (scales instantly)
* Amazon Alexa is on Lambda. Every time you speak to Alexa it responds by a Lambda function
* Lambda scales out not up automatically
* Lambda functions are independent, 1 event = 1 function
* Lambda is serverless
* Know what services are serverless - S3, DynamoDB, API GW, Lambda etc. EC2 is not server less as you are managing instances
* Lambda functions can trigger other lambdas
* X-ray helps debug them

## Instance Metadata
* curl http://169.254.169.254/latest/meta-data/
* curl http://169.254.169.254/latest/meta-data/public-ipv4
* curl http://169.254.169.254/latest/user-data/

## Load Balancer
* ALB (layer 7) are still new, exam uses only ELB (layer 4, routing decisions at TCP layer)
* Check FAQs for Classic LB for going into exam

