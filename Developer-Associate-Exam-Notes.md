* Overlaps with Solution Architect Associate 
* DynamoDB is covered in-depth
* Application Integration, Analytics and S3 sections
* Region vs Zone:
    * **Zone**: A distinct location within a geographic area designed to provide high availability to a specific geography.
    * **Region**: An independent collection of AWS computing resources in a defined geography.

# EBS
* EBS and EC2 are in the same AZ
* Can modify the EBS volume on the fly w/o outage. (Can't modify the Magnetic volume!). You can change the size and storage type on the fly!
* To move an EBS volume from one AZ to another you need to create a snapshot first. You can create a new volume from the snapshot in a new AZ.
* To move an EC2 instance from one region to another, you take an AMI with snapshot, then copy the AMI/snapshot to the other region. In the new region then create an instance from that AMI.
* Snapshots are saved on S3 (point in time copy of vol). Snapshots are incremental. First snapshot takes time. Subsequent ones have incremental changes stored only.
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
* Check **FAQs for Classic LB and EC2** prior to going into exam

## SDKs
* https://aws.amazon.com/tools
* Need to know the SDKs supported/available

## EC2 Exam Tips
* Need to know the different pricing models for
    * OnDemand
    * Reserved
    * Spot
    * Dedicated Hosts
* A scenario will be given where you have to pick the right model that's most cost efficient
* Spot instances terminated by you you still be paid for the full hour, however if Amazon terminates it then that hour is free
* EC2 Instance Types DrMcGiftPX
* EBS:
    * SSD General Purpose up to 10k IOPS
    * SSD Provisioned IOPS for more than 10k IOPS (up to 20k IOPS per volume)
    * HDD throughput optimised ST1 for sequential writes, for data warehousing, transaction logging
    * HDD Cold SC1 less frequently accessed data (file servers). ST1 and SC1 can't be boot vols
    * HDD Magnetic standard, cheap infrequently accessed storage (can be boot volume)
* Can't mount EBS on multiple VMs - use EFS!
* Termination protection is off by default you have to turn it on
* On EBS the default action is that Root vol is terminated with the instance
* Root vols can not be encrypted, you need a 3rd party tool to encrypt them, however additional vols can be encrypted
* Snapshots exist on S3 - they are point in time copies and are incremental.
* Can't share encrypted snapshots!
* To create a snapshot of an EC2 instance using it as a root volume, you should **stop the instance first**
* Instance store volumes are called Ephemeral storage. You loose data after instance Stop, Termination or Crash. Reboot is OK
* You can avoid EBS root volume not terminating by a checkbox option. Not possible with the instance stores
* How to take a snapshot of a RAID array - problem: Take a snapshot, the snapshot excludes data help in the cache by applications and the OS. This tends not to matter on a single volume, but using multiple volumes in a RAID array, this can be a problem due to interdependencies of the array.
* Solution is to take Application Consistent Snapshot. How to do this:
    * Stop the app from writing to disk
    * Flush all caches to the disk
    * The easiest way to do this is to shutdown the associated EC2 instance and take a snapshot after that.
* AMIs are regional. You can only launch an AMI from the region it is stored in, however you can copy them to other regions using Console, command line or API.
* Standard Monitoring is 5 mins
* Detailed monitoring is 1 min
* Cloud watch is for performance monitoring - not to be confused with cloud trail which is for auditing.
* With CloudWatch you can create Dashboards (awesome dashboards to monitor AWS env), Alarms (notify on thresholds), Events (respond to state changes), and Logs (aggregate and monitor logs)
* Roles are much more secure and easy to manage than managing keys
* Can be assigned to instances after they are provisioned
* Roles are universal
* EFS has read-after-write consistency like S3

## S3
* understand the format of the bucket names, e.g. https://s3-eu-west-1.amazonaws.com/premierhousewares.com
* When you upload a file to s3, you get a HTTP 200 status code if the upload was successful
* Data consistency model for s3
    * Read after Write consistency for PUTS of new objects. You can immediately read an object after it's being written 
    * Eventual consistency for overwrite PUTS and DELETES (can take some time to propagate)
    * Updates to S3 are atomic that means you either get the new object or old (eventually consistent), but not partial or corrupted data
* S3 is object store. Objects are made of:
    * Key (the name of the object). Names are lexigraphical i.e. stored in alphabetical order in S3 facilities, so some random salt added as a suffix to names would give better performance otherwise all similar/alike file names will end up in the same place in S3 causing performance bottlenecks.
    * Value (the actual data, which is a sequence of bytes)
    * Version ID
    * Metadata (Content type, Last updated, Date uploaded etc)
    * Subresources (ACL Object or Bucket level, Torrent)
* 11 9s durability, and 99.99% availability. Design duo sustain a loos of 2 facilities concurrently
* S3-IA - Lower fee than S3 standard but you are charged a retrieval fee. Stuff you need once a month, a year etc
* S3-RR - 99.99 durability and availability, for generated data like thumbnails
* Glacier independent archival, extremely low cost. Tight;y integrates with S3. 3-5 hrs retrieval time
* Charges for S3:
    * for Storage
    * for # of Requests
    * Storage Management Pricing (add tags on objects, the # of tags are charged)
    * Data Transfer Pricing (moving data within S3 replicating from a region to another)
    * Transfer Acceleration - Leveraging the AWS CDN to upload to S3 buckets. CDN use fast network connections. Users upload to the nearest CDN endpoint and from there it leverages the CDN network to route data to the S3 bucket in a particular region. Can enhanced significantly for long distanced uploads.
* Has a universal namespace that means the bucket names must be unique globally. The S3 console also shows Global in the region. The actual Buckets are in regions where you've create them but you see them all in one place in the console!
* Unlimited storage with object size ranges from 0 bytes to 5TB
* Amazon S3 objects can range in size from a minimum of 0 bytes to a maximum of 5 terabytes. The **largest object that can be uploaded in a single PUT is 5 gigabytes**. For objects larger than 100 megabytes, customers should consider using the Multipart Upload capability.
* **Read S3 FAQ before exam**
* Can have bucket level and or object level tags. Objects don't inherit bucket tags.
* 3 types of server side encryption and client side enc supported

## S3 Static Web Hosting
* For Route53 managed domains like softer.io the bucket name should just be softera
* S3 website URL is different from S3 (resource) URL. It is a common test q. Example: http://softera.s3-website-eu-west-1.amazonaws.com - bucketname.s3-website-region.amazonaws.com
* CORS for javascript in one S3 site to access another resource in S3 site or elsewhere. CORS config is configurable on the bucket that is being called to.

## S3 Lifecycle Management Exam Tips
* Lifecycles can be used in conjunction with Versioning
* Can be applied to current versions and previous versions
* Following actions can be done:
    * Transition to the Standard IA storage class (**128KB min size and 30 days after the creation date**)
    * Archive to the Glacier storage class (**30 days after IA**, if relevant - Standard to Glacier has no min days restriction, only from std to ia and ia to glacier has 30 days min in each class prior to transitioning)
    * can also use lifecycle mgt to permanently delete objects

## S3 Versioning Tips
* Stores all versions of an object including all writes and even deletes are backed-up
* Great backup tool
* Once enabled can't be disabled only can suspend
* Integrates with lifecycle rules
* MFA can be used to additionally protect deletes

## S3 Cross Region Replication
* Versioning must be enabled on both source and detonation buckets to to CRR
* Regions must be unique
* Existing files are not replicated automatically when you switch CRR. All new files and updated files will be replicated.
* Can't replicate to multiple buckets or daisy chaining at the moment i.e. CRR to one bucket which then CRR to another
* Delete is replicated as the delete markers are replicated, however, deleting a delete marker isn't
* Deleting individual versions aren't replicated so you have to repeat the step on other region

## S3 Security
* **Bucket Policy** is for bucket wide permissions 
* **ACL** is for fine grained permissions on objects e.g. you can make public an object in a private bucket
* by default everything is private
* **S3 access logs** can be enabled on a bucket which log all requests to an s3 bucket.

* Expected to know the **4 different types** of Encryption for S3
* In transit with SSL/TLS
* At rest, using Server-side Encryption or Client-side encryption
* Server side - 3 different types:
    * S3 Managed Keys - **SSE-S3**. Where each object is encrypted using a unique key employing strong multi-factored encryption and as an additional safeguard Amazon actually encrypt the key itself using a master key and they regularly rotate that master key. Amazon handles all the keys for you and its AES 256 bit. It's the most common one and this is what's used when you hit the encryption checkbox on S3 console under a bucket.
    * The next one is Server Side Encryption using KMS - **SSE-KMS**. Basically KMS is Key Management service. Very similar to the above but comes with some additional benefits and also additional charges as well. There are separate permissions for the use of an envelope key. The envelope key is simply the key that protects your data's encryption key. That provides added protection to unauthorised access to your objects in S3. The other main advantage is that it provides you an audit trail of when keys are used and who is using it. Also has the option to create and manage the encryption keys yourself or use the default key unique to you for your region.
    * Customer provided keys **SSE-C**. You manage the enc keys and Amazon manages the encryption and decryption using your keys that you manage.
* Client side encryption where you encrypt the data at your end, and then you upload that on S3


## CDN
* Edge Location is where the content is cached - over 54 of them all over the world!
* Origin - this is the origin of all the files that CDN will distribute. This I can be ithet an S3 bucket, EC2 instance, ELB or R53
* Distribution - the name given to the CDN which consists of a collection of Edge Locations.
* **Two different types of distributions**:
    * Web Distribution typically used for Websites (.html, php, css and graphics files)
    * RTMP - used for Media Streaming (adobe flash media server's protocol for streaming videos)

* Edge locations are not just READ only, you can write to them too, i.e. you can put an object to them
* Objects are cached for the life of the TTL ( you set TTL on objects)
* You can clear cached objects, although you are charged for this
* You can invalidate objects, e.g. you have put a sensitive object out there that you want to remove from the CDN, before TTL expires, use invalidate. It will also cost you to do this.
* CDN can also be PUT / POST and Delete not just the GET. So people can upload content to the edge locations!
* You can whitelist or blacklist countries for CDN

## Storage Gateway
* Can be deployed on-prem or as an EC2 instance to backup your EC2 based infra
* Can schedule snapshots
* Can use it with Direct Connect
* For multiple offices you need to put a Storage Gateway in each site
* Can implement bandwidth throttling like during peak hours to avoid taking down too much network bandwidth at peak office times etc
* All traffic is encrypted in transit and at rest using AES-256
* **File GW** provided a virtual file server that seemlessly store files in the Cloud while providing a traditional NFS protocol based interface to the on-prem applications hence the apps can work without any modification. Most recently used data is cached locally for low latency access. The GW optimises and securely transfer the data between your DC and Amazon.
* **Gateway Cached Volume** is where you store your primary data in S3 and retain frequently used locally as cache. The data is stored using blocks. In the cached volume mode, your data is stored in Amazon S3 and a cache of the frequently accessed data is maintained locally by the gateway. With this mode, you can achieve cost savings on primary storage, and minimize the need to scale your storage on-premises, while retaining low-latency access to your most used data.
* **Gateway Stored Volume** is where entire data is on-prem as low latency access is required on the entire dataset however an async backup to Cloud is also desirable. **Data is stored in S3 as EBS snapshots**
* **GW VTL** allows you to get rid of your entire tape libs infrastructure. You can have a limitless collection of virtual tapes. Each virtual tape can be stored in a **Virtual Tape Library backed by Amazon S3** or stored in a **Virtual Tape Shelf backed by Amazon Glacier**. (**depending upon your retrieval times RTO, VTL is instant access whereas VTS takes about 24 hrs to access data. Note this is longer than usual time to access Glacier data!!**)

### Sizes
* File GW - unlimited size due to S3 however the max file size is 5TB
* GW Cached Vols - Each Vol can store up to 32TB and 32 Vols are supported this giving you up to 1PB (32 x 32) of data
* GW Stored Vols - Each volume can store up to 16TB, 32 Vols supported thus a total data storage size is 500TB
* GW VTL - VTL on S3 can have 1500 tapes which is about 1PB in storage size. Virtual Tape Glacier has **unlimited** tapes.

## Snowball
* Legacy used to be Import/Export disks which caused a whole sorts of issues as people would send their own which were difficult to manage for AWS. Import/Export still available although legacy and no refs exist on the Console.
* Snowball is a petabyte scale data transport solution. It's a tamper resistant brief-case size appliance for moving large amounts of data and sending to AWS.
* Snowball can Import to S3 and Export from S3
* Snowball Edge is similar but also comes with the Compute capability such as Lambdas to execute and collect data at source, store it in Snowball.
* Snowmobile is a massive exabytes level of data. 100PB of data, order a few of them to do exabytes, complete data centre migration

## DynamoDB - biggest topic in Developer Associate Exam!
* Read FAQ
* Consistent low latency access at any scale (runs solely on SSDs)
* Keep 3 copies of data in physically isolated data centres
* Table names are case sensitive
* A single response (query or scan) has a size limit of 1 MB.
* The read units required is the number of bytes fetched by the scan operation, rounded to the nearest 4KB, divided by 4KB. Scanning a table with consistent reads consumes twice the read capacity as a scan with eventually consistent reads.
* There is no explicit limitation on the number of attributes associated with an individual item, but the aggregate size of an item, including all the attribute names and attribute values, **cannot exceed 400KB**.
* 2 Consistency models:
    * Eventual is default, all data will be in sync within one second time, ideal for most use cases where absolute strong consistency is not a must.
    * Strong consistency also supported although comes at a cost of Read performance
* When reading data from Amazon DynamoDB, users can specify whether they want the read to be eventually consistent or strongly consistent. Default is eventual
* 2 types of primary keys
    * **single attribute key** (think unique ID). This is a partition key (aka Hash Key) composed of one attribute
    * **composite** (think unique ID and a date range). Partition Key & Sort Key (Hash and Range) composed of two attributes.
* Partition Key: DynamoDB uses partition key's value as an input to an internal hash function. The output of the hash function determines the partition ( this is simply the physical location in which the data is stored).
* No two items in a table can have same partition key!
* For Composite, the Partition Key is same as above but additionally you also have a Sort Key. Example is when you post to a particular thread in a forum, your post will have a partition key based on user id and your multiple posts will share the same partition key but within that your comments are stored in a sorted order based on time (sort key).
* 2 types of indexes - Global and Local
    * **Local Secondary index** has the SAME partition key, different sort key
    * Can ONLY be created at Table creation time. They cannot be modified or removed later
    * https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html
    * **Global Secondary index**  has DIFFERENT partition key and different sort key
    * Can be created at table creation or added LATER.
* Can have 5 local AND 5 global secondary indexes per Table
* Local secondary indexes are updated automatically when the primary index is updated. Similar to reads from a primary index, LSI supports both strong and eventually consistent read options.
* GSIs support eventual consistency. When items are inserted or updated in a table, the GSIs are not updated synchronously. Under normal operating conditions, a write to a global secondary index will propagate in a fraction of a second
* What happens if my application performs more reads or writes than my provisioned capacity?
If your application performs more reads/second or writes/second than your table’s provisioned throughput capacity allows, requests above your provisioned capacity will be throttled and you will receive 400 error codes. For instance, if you had asked for 1,000 write capacity units and try to do 1,500 writes/second of 1 KB items, DynamoDB will only allow 1,000 writes/second to go through and you will receive error code 400 on your extra requests. You should use CloudWatch to monitor your request rate to ensure that you always have enough provisioned throughput to achieve the request rate that you need.
* Read/Write Capacity units can be changed on the fly and DB can scale on the fly, they can also be configured to auto scale
* Triggers are what makes the integration with DynamoDB Streams where all changes to Items such a Create, Update and Delete Items are stored in Streams for 24 hours. From there Lambdas can be triggered to do Audit or set Replication in another region. With Create the entire new Item with all attributes is passed. With Update only the updated attributes with both new and old values are passed and with Delete the entire Item will all attributes are  sent.
* Q: Does DynamoDB have a JSON data type?
No, but you can use the [document SDK](https://github.com/awslabs/dynamodb-document-js-sdk) to pass JSON data directly to DynamoDB. DynamoDB’s data types are a superset of the data types supported by JSON. The document SDK will automatically map JSON documents onto native DynamoDB data types.
* Unlimited scalability but If you wish to exceed throughput rates of 10,000 writes/second or 10,000 reads/second, you must first contact Amazon through this online form.
* Q: What data types can be indexed?
All scalar data types (Number, String, Binary, and Boolean) can be used for the sort key element of the local secondary index key. Set, list, and map types cannot be indexed.

## APIs
* **CreateTable** – Creates a table and specifies the primary index used for data access.
* **UpdateTable** – Updates the provisioned throughput values for the given table.
* **DeleteTable** – Deletes a table.
* **DescribeTable** – Returns table size, status, and index information.
* **ListTables** – Returns a list of all tables associated with the current account and endpoint.
* **PutItem** – Creates a new item, or replaces an old item with a new item (including all the attributes). If an item already exists in the specified table with the same primary key, the new item completely replaces the existing item. You can also use conditional operators to replace an item only if its attribute values match certain conditions, or to insert a new item only if that item doesn’t already exist.
* **BatchWriteItem** – Inserts, replaces, and deletes multiple items across multiple tables in a single request, but not as a single transaction. Supports batches of up to 25 items to Put or Delete, with a maximum total request size of 16 MB.
* **UpdateItem** – Edits an existing item's attributes. You can also use conditional operators to perform an update only if the item’s attribute values match certain conditions.
* **DeleteItem** – Deletes a single item in a table by primary key. You can also use conditional operators to perform a delete an item only if the item’s attribute values match certain conditions.
* **GetItem** – The GetItem operation returns a set of Attributes for an item that matches the primary key. The GetItem operation provides an eventually consistent read by default. If eventually consistent reads are not acceptable for your application, use ConsistentRead.
* **BatchGetItem** – The BatchGetItem operation returns the attributes for multiple items from multiple tables using their primary keys. A single response has a size limit of 16 MB and returns a maximum of 100 items. Supports both strong and eventual consistency.
* **Query** –  Gets one or more items using the table primary key, or from a secondary index using the index key. You can narrow the scope of the query on a table by using comparison operators or expressions. You can also filter the query results using filters on non-key attributes. Supports both strong and eventual consistency. A single response has a size limit of 1 MB.
* **Scan** – Gets all items and attributes by performing a full scan across the table or a secondary index. You can limit the return set by specifying filters against one or more attributes.

### Query vs Scan (EXAM critical)
* A query operation find items in a table using primary key attribute values only. You must supply a partition key name and a distinct value to search for.
* You can optionally provide a Sort key name and value with the comparison operator to refine your search 
* By default the query will return all attributes however to do a subset you use a **ProjectExpression** parameter
* Query results are always sorted by the Sort key if you have one. If the data type of the sort key is a number, the results are sorted in the numeric order; otherwise they are sorted in ASCI character code values.
* By default it's in **ascending order**, to reverse this set **ScanIndexForward** parameter to false.
* By default Queries are going to be Eventually Consistent but you can change that to be Strongly Consistent
* A Scan operation examines every item in the table. By default;t a scan returns all data attributes but you can limi this by using the **ProjectionExpression**
* Generally Query is more efficient than Scan. Avoid using a Scan on large tables.

### Provisioned Throughput
* We set Read and Write provisioned throughputs but how do we calculate them>
* Formula: **(Size of Read rounded to nearest 4KB chunk / 4 KB) x no of Items = read throughput**
* **Divide by 2 if eventual consistency**
* **Exam scenario**: you have an app that requires to read 10 items of 1 KB per second using eventual consistency. What should you set the **read throughput** to?
    * first find how many reads units per item we need e.g. 1KB rounded to the nearest 4KB increment = 4; 4KB/4KB = **1 read unit per item**
    * 1 x 10 items = 10 
    * using eventual consistency we get 10 / 2 = **5 units of read throughput** is the answer!
* If answer is in a fraction like 7.5 then round it up to 8!
* For **strong consistency** you divide by 1 instead
* Scenario for **write throughput**: you have an app that requires to write 5 items, with each item being 10KB in size per second. What should be the write throughput for the app?
    * Each write unit consists to 1KB of data. You need to write 5 items per second, with each item using 10KB of data. 5 x 10 = **50 write units**
* What happens if you exceed your provisioned throughput? You get a **400 HTTP status code with ProvisionedThroughputExceededException**

### Web Identity Providers
* DynamoDB allows authenticating via the Web Identity Providers like Google, Facebook, Amazon etc.
* This is done using **AssumeRoleWithWebIdentity** API - create a role with this first
* Points for exam:
    1. User always authenticate with ID provider (such as Facebook)
    2. They are passed a token by their ID provider
    3. Your code calls AssumeRoleWithWebIdentity API and providers the provider's token and specifies the ARN for the IAM role
    4. App now can access DynamoDB from between 15 minutes to 1 hour (default is 1 hr)

### Conditional Writes
* If item = $10 then update to $12
* Conditional writes are idempotent. This means that you can send the same conditional write request multiple times but it will have no further effect on the item after the first time DynamoDB performs the specified update. This is great for distributed systems as you can replay and send events again in case of a failure/network issue that has impacted requests earlier.

### Atomic Counters
* DynamoDB supports atomic counters, where you use the **UpdateItem** operation to increment or decrement the value of an existing attribute without interfering with other write requests. All write requests are applied in the order they were received. 
* Atomic Counter updates are not idempotent

* Single **BatchGetItem** can retrieve up to 1MB data in one shot which can have as many as 100 items. In addition it can get items from multiple tables.

## SQS
* Messages can contain up to **256 KB of text in any format**. Used to be 64KB. Billing is still in 64KB chunks.
* SQS ensure **at-least once** delivery and allows multiple readers and writers interacting simulataneiusly
* Engineered to be highly available service with a tradeoff that it **does not guarantee FIFO**. For many distributed apps each message stands on its own, and as long as all messages are delivered, order does not matter
* If order is important, you need to out sequencing info in each. message and re-order them at endpoints. 
* SQS always PULL messages
* Visibility timeout starts ticking once the consumer has picked up the message. The default timesout is after 30 seconds. Max is 12 hrs.
* Support Autoscaling where you can have a threshold on queue size and after that is reached you can start spinning more EC2 instances with Consumer apps.
* First 1 Million SQS requests per month are free
* $0.50 per million requests thereafter
* A single request can have from 1 to 10 messages, up to a max total payload of 256KB.
* Each 64KB 'chunk' of payload is billed as 1 request, so although you may be making a single API  call for 256KB payload, it will be billed as 4 requests

### SQS Exam Tips
* SQS messages can be delivered multiple times and in any order
* Max retention period for an SQS message is 14 days
* **ChangeMessageVisibility** action to specify a different than default timeout
* Use **LongPolling** to avoid continuously polling an SQS queue. With long poling SQS does not return a response till a message arrives, or the long poll times out. The **max timeout can be 20 seconds**
* Exam scenario: Polling in a tight loop is burning CPU cycles and costing the company money. How would you fix this? Use long polling..
* SQS Fanning out. Create an SNS topic and then use multiple SQS queues to subscribe from that topic.
* There are no message priorities, so to do workflow priorities, configure multiple queues and distribute the content based on priority, then configure consumers to poll the high priority queues first and when they are empty then poll the low priory stuff.

## SNS
* Consists of a Topic, inside there can be different Subscribers
* Pub-sub 'push' mechanism
* Can push notifications direct to Mobile devices such as Apple, Google, Fire OS, and Windows devices, as well as Android devices in China with Baidu Cloud Push
* Besides pushing notifications directly to mobile devices, the SNS can also deliver notifications by SMS Text Messages or email, to Amazon SQS queues or to any HTTP endpoint.
* SNS delivers appropriately formatted copies of your message to each subscriber (to multiple variant subscribers)
*  Protocols HTTP, HTTPS, Email, Email-JSON, SQS, Application
* Messages can be customised for each protocol

## SWF
* Amazon SWF is useful for automating workflows that include long-running human tasks (e.g. approvals, reviews, investigations, etc.) Amazon SWF reliably tracks the status of processing steps that run up to several days or months.
* Maintaining your application's execution state (e.g. which steps have completed, which ones are running, etc.) is a perfect use case for SWF.
* It has workers, domains, and deciders
* The decider is a program that controls the coordination of tasks, i.e. their ordering, concurrency, and scheduling according to the application logic.
* SWF Domains isolate a set of activity types, workflow executions and task lists from others within a same account.
* The maximum retention time for workflow can be 1 year and value is specified in seconds.
### SWF vs SQS
* Amazon SWF presents a task-oriented API where SQS offers a message-oriented API
* SWF ensures that a task is assigned only once and is never duplicated. With SQS you need to handle duplicated messages and may also need to ensure that a message is processed only once
* SWF keeps track of all the tasks and events in an application. With SQS you need to implement your own application level tracking, especially if your app uses multiple queues.

## Elastic Beanstalk
* Platforms supported are: 
    * Apache HTTP Server with PHP
    * Passenger or Puma with Ruby
    * Apache HTTP Server with Python
    * Tomcat for Java apps
    * IIS 7.5, 8 or 8.5 with .Net
    * Nginx or Apache HTTP Server for Node.js apps
    * Java SE
    * Go and
    * Docker
* EB creates everything for you e.g. EC2, LB, Autoscaling, Rolling Deployments, Monitoring, VPC and even DB. Amazon recommends that you create own RDS and connect that to EB instead otherwise when you delete EB, everything including DB will be removed.
* EB is free but the resources underneath are charged
* You can have multiple versions of your app
* App can be split your app into tiers. You can update the app directly and can also update the EB configuration i.e. EC2 instance types, Tags, AutoScaling config etc
* Updates (deployments) can be 1 instance at a time, a %age of instances, or immutable update (like blue green stand up a parallel env)


## Cloud Formation
* AWS CloudFormation introduces two concepts: The template, a JSON or YAML-format, text-based file that describes all the AWS resources you need to deploy to run your application and the stack, the set of AWS resources that are created and managed as a single unit when AWS CloudFormation instantiates a template.
* AWS CloudFormation templates are JSON or YAML-formatted text files that are comprised of five types of elements:
1. An optional list of template parameters (input values supplied at stack creation time)
2. An optional list of output values (e.g. the complete URL to a web application)
3. An optional list of data tables used to lookup static configuration values (e.g., AMI names)
4. The list of AWS resources and their configuration values
5. A template file format version number
See: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html#w2ab2c17c15b9
* A Cloudformation Template is essentially an architectural diagram and a CloudFormation Stack is the end result of that diagram i.e. what os actually provisioned.
* Template Input **Parameters** are supplied at stack creation time, such as DB name, passwords etc. Maxed at 60
* Template **Output** values are used with **Fn:GetAtt** method. This is like IP address of a provisioned resource. Used to output / log or pass this to other stacks. Maxed at 60
* By default **automatic rollback on error** feature is enabled.
* You are charged for errors i.e. resources that existed prior to the rollback
* CF itself is free
* Stacks can wait for applications to be provisioned using the **WaitCondition**
* Route53 is completely supported, this includes creating new hosted zones or updating existing
* You can create A Records, Aliases etc
* IAM Role Creation and Assignment is supported
* Much more powerful and customisable when creating stacks compared to EB

## AWS Shared Responsibility
* See https://d1.awsstatic.com/whitepapers/Security/AWS_Security_Best_Practices.pdf
* There are three levels
    * IaaS level - this is for EC2 and other bare bone infra services. Most things are Client's responsibility including patching the OS etc, see above doc
    * Container services, where OS, Network Config and Platform becomes AWS responsibility 
    * For Abstracted services such as RDS and DynamoDB Amazon does it all except the customer data and client side encryption etc

## Route53
* A Record is to route to EC2 with an EIP, as Address Record points to a static IP
* Since ELB can't have IPs, you must use an Alias Record to point to their DNS Name
* TTL is the length of time a DNS record is cached on your PC or on a resolving server. It's in seconds. The caching avoids looking up or thrashing resolving servers.
* Often TTL is defaulted to 2 days. To do a DNS migration say from Azure to AWS, you lower it to something like 300 (5 mins) and then wait 2 days, then switch DNS. This way the impact due to cache is only down to 5 mins window.
* CName or canonical name is used to resolve one domain name to another e.g. if your mobile website's domain name is m.softera.io, you may also want the name mobile.softera.io to point to the same address.
* Alias record is something created by Amazon Route53. It is very similar to CNAME as you map one DNS Name to another. It is used to point to ELBs, CDN and S3 buckets hosting websites.
* Key difference: a CName can not be used as a zone apex record i.e. softer.io, that must either be an A Record or an Alias.
*  Making requests to Alias records are free but requests to CName are charged
* Therefore always prefer to use an Alias record over CName

### Routing Policies
* Simple - round robin
* Weighted - 80% to production site (ELB1) and 20% to new version in beta on ELB2
* Latency - route your traffic based on the lowest network latency for your end user
* Failover - for active passive setups where R53 monitors the health of primary site using healthchecks and route to secondary based on an outage. E.g. healthcheck can be configured to monitor your ELB DNS. When all instances behind the ELB are down, the R53 can route traffic to another parallel setup in a different region
* Geolocation - based on end users where they are located e.g. European users are routed to Europe instances 

### Exam Tips
* ELBs don't have an IP v4 address, you always connect to them using their DNS name
* Understand the diff between an Alias Record and CNAME
* In a choice, always choose Alias records over CNAME on AWS

## VPC
* Logical DC in AWS
* A default VPC is created in every region of AWS when you create your account. All subnets in Default VPC (per AZ) are public. Route to internet via IGW.
* http://cidr.xyz
* Can have multiple VPCs in same region (soft limit is 5 but can be changed)
* Max IPs in a VPC can be `/16` (65,536)
* Can have a segregated VPC for production instances/infra
* VPCs can be connected using VPC Peering. This can be cross account also.
* No Transitive peering supported - hub spoke architecture, only the central VPC can talk to its connected VPCs
* Creating a new VPC creates a default Route, SG and a default NACL. No subnets or IGW is created.
* `/24` gives you 256 IPs (e.g. in a subnet). But only 251 will be available to you. **The first 4 and the last IP address in each CIDR block are reserved by AWS for internal use**
* VPC CIDR: 10.0.0.0/16 (for max IPs); Subnet1 10.0.1.0/24 (251); Subnet2 10.0.2.0/24; and so on
* The default Route created with VPC is known as Main Route. All subnets by default will use the Main route hence its a best practice to keep this route local i.e. do not attach IGW to this.
* You can **only associate a subnet with one NACL** (not multiple). A default NACL is created when you create a VPC. All subnets are assigned to it.
* VPC Flow Logs is a way of tracking all IP traffic that goes to or from your VPC. Once you enable this the logs are stored using CloudWatch Logs.
    * these can be created at VPC level; Subnets level or Network Interface Level
    * you can not enable Flow Logs for VPCs that are peered with your VPC unless the peered VPC is in your account
    * cannot tag a Flow log
    * they are immutable i.e. once created you can't modify their config i.e. associate a different IAM role
    * Not all IP traffic is monitored e.g.:
        * traffic generated by instances when they contact Amazon DNS server
        * traffic from Windows instances for license activation
        * DHCP traffic
        * Traffic to and from 169.254.169.254 for instance metadata
        * traffic to the reserved IP address for the default VPC router
* A Bastion host is to securely admin instances in private subnets. The bastion is security hardened where you have SSH and RDP ports open-end just to your IPs. You 'jump' onto the bastion and from there SSH into the private instances. 
* Make Bastions HA by having them in at least 2 availability zones or use AutoScaling to auto bring up in case one goes down.

### NACL
* Each subnet must be associated with one and only one NACL. If you don't explicitly do this by default each subnet is assigned with the default NACL
* A NACL can be associated with multiple subnets, but not vice versa. When you associate a subnet with a NACL, it's previous association is removed.
* Network ACLs can span availability zones. 
* The default NACL is created to ALLOW all inbound and outbound traffic however, if you create a custom / new NACL, when it is created, everything in/out is in DENIED state, till you add rules!
* Both SG and NACL are within a VPC, they can't span multiple VPCs
* NACL contains a numbered list of rules. Each rule is **ALLOW OR DENY only**. Amazon recommends to add new rules in NACL with increments of 100 e.g. the default rule number is 100. Adding another rule will be 200 and so on. 
* SG are stateless so when you define a rule for inbound it works for out as well whereas in NACL you have to define them explicitly for outbounds as NACLs are stateless
* Allow **ephemeral ports on outbound** rules only, see https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_ACLs.html#VPC_ACLs_Ephemeral_Ports 
* NACL rules are evaluated in their numeric order. If you have duplicate rules, the first numeric rule will be evaluated. As soon as the traffic matches the rule, the Allow/Deny is applied and evaluation ends.
* NACL can be very powerful to blacklist certain IPs, IP ranges etc. See: https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Appendix_NACLs.html
* **Block IP addresses** using NACLs not Security Groups

## AWS Practice Test
* 3 parts of SWF - `Decider` `Activity worker` `Activity starter`. See: https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-actors.html
* All API calls	across different services are recorded in CloudTrail
* 3 Valid sections of a Cloud Formation template
* RDS does not support DB2
* RDP port is 3389
* There's no SDK for C
* Scored 90%