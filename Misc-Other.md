# AWS Directory Service
* Managed service designed to reduce identity management tasks. 
* AWS Dir service comes in 3 flavours:
1. Dir Service for Microsoft Active Directory (EE) is a **managed Microsoft Active Directory hosted on AWS cloud**. This is **recommended to use for 5000+ users accounts**. Comes with additional Active Directory functionality that makes integration with AWS services easy.
2. Simple AD is a **Microsoft Active Directory compatible** directory service from AWS, built on Samba 4. This is ideal to start with specially if the org size is smaller (<5k) and don't require the MS AD advance features. Great for running a mix of Linux and Windows instances running on AWS Cloud and managing their identity via simple AD. **Note**: you **can't setup trust relationships** between Simple AD and other Active Directory domains.
3. AD Connector is a proxy service for connecting your on-prem Microsoft AD to the AWS Cloud without requiring complex directory syncing and complex federation etc. Use this if you have an existing on-prem MS AD.

# AWS KMS and CloudHSM
* Key management is the management cryptographic keys within a cryptosystem. This includes dealing with the **generation, exchange, storage, use and replacement** of keys
* KMS uses **envelope encryption** to protect data. KMS creates a **data key**, encrypt it under a **Customer Master Key**, and returns **plaintext and encrypted versions of the data key** to you. You use the plaintext key to encrypt data and store the encrypted key alongside the encrypted data. You can retrieve the plaintext data key only if you have the encrypted data key and you have permission to use the corresponding master key.
* To decrypt data in your application, pass the **encrypted data key** to the _Decrypt_ function. KMS manages which CMK was used to encrypt the data, it uses the same key to decrypt the data key and retrieve your plaintext data key. You use the plaintext key to decrypt your data and then remove the plaintext key from memory.
* **Encryption context** is an optional set of key/value pairs that you can pass to KMS when you call the _Encrypt_, _Decrypt_, _ReEncrypt_, _GenerateDataKey _and _GenerateDataKeyWithoutPlaintext _APIs. Although the encryption context is not included in the ciphertext, it is cryptographically bound to the ciphertext during encryption and must be passed again when you call the _Decrypt_ (or _ReEncrypt_) API.
* **When to use KMS** - KMS is a managed service that makes it easy to create and control **symmetric encryption** keys used to encrypt your data. The keys can never be exported out of the KMS service and used to generate **Data keys** that are used to encrypt and decrypt your data.
* **When to use CloudHMS** - Helps you meet corporate, contractual and regulatory compliance requirements for data security using **dedicated hardware security module appliances** within AWS Cloud.

# CloudTrail
* CloudTrail provides visibility into user activity by recording **API calls made on your account**. This helps you track changes made to your AWS resources and to troubleshoot operational issues.
* Makes it easier to ensure compliance with internal and regulatory standards

# Kinesis
* Amazon Kinesis makes it easy to collect, process, and analyze real-time, streaming data so you can get timely insights and react quickly to new information. 
* With Amazon Kinesis, you can ingest real-time data such as application **logs, website clickstreams, IoT telemetry data**, and more into your databases, data lakes and data warehouses, or build your own real-time applications using this data.
* Has three services/ parts
    * **Firehose** for loading massive volumes of **streaming data** into AWS. It can capture, transform, and load **streaming data into Amazon Kinesis Analytics, Amazon S3, Amazon Redshift, and Amazon Elasticsearch Service**, enabling near real-time analytics with existing business intelligence tools and dashboards you’re already using today. It is a **fully managed service** that **automatically scales to match the throughput of your data and requires no ongoing administration**. It can also batch, compress, and encrypt the data before loading it, minimizing the amount of storage used at the destination and increasing security.
    * **Kinesis Analytics** for realtime analysis on steaming data using **standard SQL**
    * **Kinesis Streams** enables you to build **custom applications** that process or analyze streaming data realtime for specialized needs
* **where not to use** - while Kinesis is ideally suited for ingesting and processing streams of data, it is **less appropriate for batch jobs such as regularly scheduled ETL** processes. Consider using the AWS Data Pipeline for those type of use cases.

# Elastic Map Reduce
* EMR provides a managed **Hadoop service** on AWS that allows you to spin up large Hadoop clusters in minutes and even pick and choose which tools to install and use with it e.g. Pig, Hive, Spark etc
* **Persistent vs Transient clusters**:
    * Persistent clusters run continuously so they do not lose data stored on instance-based HDFS. The instances (nodes) typically use EC2 instance store, so if /when a cluster is shutdown, instance storage is lost and the data does not persist. HDFS can also make use of EBS storage, trading in the cost effectiveness of instance storage fo the ability to shutdown a cluster w/o loosing data. 
    * Transient clusters are launched for a specific task, then terminate. They typically use EMRFS - an extension of HDFS that allows clusters to store data on S3, hence making data durable even for transient workloads (running cluster only when required is super cost efficient).
* EMR is useful for big data analytics on a variety of use cases e.g. log processing, clickstream analysis, and genomics and life sciences.

# Data Pipeline
* For ETL batch processing, using pipeline flows. Can spin up EC2 instances, EMR clusters on the fly to boot and do processing and then shutdown.

# Import/Export
* **Snowball** is 0-cost Amazon Shippable storage appliance shipped to customers to transfer large amount so data 50-80TB to Amazon. Xfer to and from your on-prem storage and to/from S3.
* AWS Import/Export disk is another alternative where customers can send their own disks for copying data and AWS will transfer and return the disks. Xfer data into S and EBS, and export out from S3 only.

# OpsWorks
* Is a configuration management service
