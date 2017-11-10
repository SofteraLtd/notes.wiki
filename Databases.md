* Common usecase for NoSQL is managing user session state, user profiles, shopping cart data, or time series data
* RDS is used for OLTP use cases
* Redshift is a purpose built Data warehouse for OLAP use

# RDS
* Amazon RDS manages the work involved in setting up a relational database: from provisioning the infrastructure capacity you request to installing the database software. Once your database is up and running, Amazon RDS automates common administrative tasks such as performing backups and patching the software that powers your database. With optional Multi-AZ deployments, Amazon RDS also manages synchronous data replication across Availability Zones with automatic failover.
* Expose a database endpoint to connect and execute SQL. **No shell level access** and restrict certain system procedures and tables that require advanced privileges.
*  Using the Multi-AZ deployment option, you can run mission-critical workloads with high availability and built-in automated fail-over from your primary database to a synchronously replicated secondary database. This **adds resiliency but not performance** as all read and writes only happen with the **primary instance**.
* Using Read Replicas (async replicated), you can scale out beyond the capacity of a single database deployment for read-heavy database workloads. This is a **performance** measure. Note each read replica is a standalone DB instance that's billed separately as a standard DB instance. They are read-only by default but for some reporting use you may tweak and add add additional indexes. You can also read-replica off another read-replica making tiers of them to avoid replication load on primary.
* Another perf measure is to stand-up ElastiCache in front which can intercept and provide both **read and write** operations in front of going direct to the DB.
* In MultiAz setup, in the event of planned database maintenance, DB instance failure, or an Availability Zone failure, Amazon RDS will automatically failover to the standby so that database operations can resume quickly without administrative intervention.
* The fault tolerance offered by Multi-AZ deployments make them a natural fit for production environments.
* To help you to scale beyond the capacity constraints of a single DB Instance for read-heavy database workloads, Amazon RDS offers **Read Replica**s. You can create a Read Replica of a given source DB Instance using the AWS Management Console, the RDS API, or the AWS Command Line Interface. Once the Read Replica is created, database updates on the source DB instance will be propagated to the Read Replica. You can create multiple Read Replicas for a given source DB Instance and distribute your application’s read traffic amongst them.
* **Read Replicas** are supported by Amazon Aurora, Amazon RDS for MySQL, MariaDB and PostgreSQL. Unlike Multi-AZ deployments, Read Replicas for these engines use each's built-in replication technology and are subject to its strengths and limitations. 
* Scale up or down **compute memory and storage** of your database instance on the fly. 
* For DB migration use native tools like MySQLDump, or AWS DB Migration Service with a UI and support to translate from one DB engine to another.
* RDS provides a consistent deployment and operational model across multiple different engines. This is achieved by limiting low level access to the infra - you can't SSH into hosts and install custom software!
* You can only connect using SQL admin tools or use DB option groups and DB param groups to change the behavior or feature configuration for a DB instance.
* Maintenance windows are weekly times that you choose/configure - default is 30 mins. Patching and capacity scaling tasks can take the DB offline, hence having Multi-AZ setup can help minimize the impact. 
* Amazon RDS supports encryption at rest for all database engines, using keys you manage using AWS Key Management Service (KMS). On a database instance running with Amazon RDS encryption, data stored at rest in the underlying storage is encrypted, as are its automated backups, read replicas, and snapshots. Encryption and decryption are handled transparently.
* Amazon RDS for Oracle and SQL Server support those engines' **TDE** - Transparent Data Encryption technologies. Transparent Data Encryption in Oracle is integrated with AWS CloudHSM, which allows you to securely generate, store, and manage your cryptographic keys in single-tenant Hardware Security Module (HSM) appliances within the AWS cloud. For more information, see the Amazon RDS User's Guide sections on Oracle and SQL Server.
* You can control the actions that your AWS IAM users and groups can take on RDS resources. You do this by referencing the RDS resources in the AWS IAM policies that you apply to your users and groups. RDS resources that can be referenced in an AWS IAM policy includes DB Instances, DB Snapshots, Read Replicas, DB Security Groups, DB Option Groups, DB Parameter Groups, Event Subscriptions and DB Subnet Groups. In addition, you can tag these resources to add additional metadata to your resources. By using tagging, you can categorize your resources (e.g. "Development" DB Instances, "Production" DB Instances, "Test" DB Instances etc), and write AWS IAM policies that list the permissions (i.e. actions) that can taken on resources with the same tags.

## Database Instance
* A **DB Instance** is an isolated db environment deployed in your private network segment in the cloud. Each DB instance runs and and manage a popular commercial or open source db engine on your behalf.
* A **DB Instance can contain multiple different databases**, all of which you create and manage within the DB Instance itself by executing SQL commands with the Amazon RDS endpoint.
* These dbs can be created, accessed and managed using the same SQL client tools apps that you use today - can use your current **ETL tools** to query, analyse, modify and admin the dbs in the same way with the same drivers as usual.
* The compute and memory resources of a DB Instance are determined by its DB Instance Class. There's a huge range starting from db.t2.micro to db.r3.8xlarge. As your need change overtime you can up or downgrade the class.
* Can also modify the storage size, perf characteristics overtime
* DB features and common configuration settings are exposed and managed using **DB parameter groups** and **DB option groups**
* The parameter group act as a **container for engine configuration values** that can be applied to one or more DB instances. Changing them for an existing instance would require a reboot.
* Option group acts as a container for engine features, which is blank by default. This is where you can specify installing optional packs like Oracle Statspack, SQL Server Mirroring extension.
* By default, customers are allowed to have up to a total of 40 Amazon RDS DB instances. 
* Yu can **monitor your DB config** by using **AWS Config** to continuously record configurations changes to Amazon RDS DB Instances, DB Subnet Groups, DB Snapshots, DB Security Groups, and Event Subscriptions and receive notification of changes through Amazon Simple Notification Service (SNS). You can also create AWS Config Rules to evaluate whether these RDS resources have the desired configurations.  

## Storage options
* Amazon RDS uses EBS volumes for database and log storage, hence allows you to select the right storage option based on your performance and cost requirements. 
* Based on DB engine and workload you can scale up to 4 to 6TB provisioned storage and up to 30k IOPS. Supports Magnetic, GP-SSD and Provisioned IOPS SSD.
* Magnetic is for light IO workloads, GP-SSD is excellent for small to medium sized DBs (general purpose use, best fit!), Provisioned IOPS-SSD for I/O intensive workloads, particularly DB workloads that are sensitive to storage performance.
* The storage capacity allocated to your DB Instance can be increased while maintaining DB Instance availability. This contrary to any compute change as when the instance class is changed there is a small temp downtime for couple of minutes during the maint window/ 

## Aurora a hardened MySQL rebadge from AWS
* AWS Aurora is MySQL++ - a commercially hardened version of MySQL community edition from AWS. Commercial grade, enterprise ready DB at a fraction of a cost.
* Aurora is a fully managed service, MySQL compatible, 5 times the performance, and provide a transparent switch to existing MySQL users.
* Aurora has master slave architecture - MultiAZ deployment. Can have up to 15 slaves distributed across different zones. Slaves are read-only.

## Licensing
* Two types of licensing exist for MS SQL Server and Oracle: **Lic Included** and **Bring Your Own**
* Lic included model, the lic is held by AWS and included in the RDS Instance price.
* BYOL is where customer brings own and manage, track themselves.
* Oracle and SQL server are commercial products - their **enterprise licenses only work with BYOL model**. Their included lic only allows to use the Standard/Express editions of two products.

## Backup and Recovery
* Each Org has a RPO **Recovery Point Objective** and RTO **Recovery Time Objective** for important applications based on the criticality of the application and the expectatiosn of the users.
* It's typical to have **RPO measured in minutes** and **RTO measured in hours or even days**
* RPO is defined as the **maximum period of data loss that is acceptable** in the event of a failure or incident. For example, many systems backup transaction logs every 15 mins to allow them to minimise data loss in the event of an accidental deletion or hardware failure.
* RTO is defined as the **maximum amount of downtime that is permitted to recover from backup and to resume processing**. For large DBs this can take hours to restore from a full backup. In an event of a hardware failure, you can reduce this to minutes by failing over to another node. You should have a recovery plan that at a minimum, lets you recover from a recent backup.
* RDS provides a consistent approach across different DB engines.
* Two approaches: **Automated backups** and **manual snapshots**. Most use a combination of both!
1. Automated Backups (enabled by default)
* The automated backup feature of Amazon RDS enables point-in-time recovery of your DB instance.
* When automated backups are turned on for your DB Instance, Amazon RDS automatically performs a full daily snapshot of your data (during your preferred backup window) and captures transaction logs (as updates to your DB Instance are made)
* When you initiate a point-in-time recovery, transaction logs are applied to the most appropriate daily backup in order to restore your DB instance to the specific time you requested.
* Amazon RDS retains backups of a DB Instance for a limited, user-specified period of time called the retention period, which by default is 7 days but can be set to up to 35 days.
2. Manual DB Snapshots
* DB Snapshots are user-initiated and enable you to back up your DB instance in a known state as frequently as you wish, and then restore to that specific state at any time. 
* **Note: When you perform a restore operation to a point in time or from a DB Snapshot, a new DB Instance is created** with a new endpoint (the old DB Instance can be deleted if so desired). This is done to enable you to create multiple DB Instances from a specific DB Snapshot or point in time.
* **Backup windows** are user defined. During the backup window, storage I/O may be briefly suspended while the backup process initializes (typically under a few seconds) and you may experience a brief period of elevated latency. There is no I/O suspension for Multi-AZ DB deployments, since the backup is taken from the standby.
* Amazon RDS DB snapshots and automated backups are stored in S3.
* Automated backups are deleted when the DB Instance is deleted. Only manually created DB Snapshots are retained after the DB Instance is deleted.
* When you delete a DB Instance, you can create a final DB Snapshot upon deletion; if you do, you can use this DB Snapshot to restore the deleted DB Instance at a later date. Amazon RDS retains this final user-created DB Snapshot.

## Version upgrades
* DB version upgrades are manual (in maintenance window or immediate) and auto is **Auto Minor Version Upgrade** setting is Yes. **Test the upgrade first** by creating a DB snapshot of your existing DB instance, restoring from the DB snapshot to create a new DB instance, and then initiating a version upgrade for the new DB instance.
* People on deprecated versions are given 3 months grace period for minor version upgrades and 6 months for major version upgrade, after which an auto upgrade is made by AWS in the maintenance window. 

## Debugging
* Debug low query perf a) For production databases we encourage you to enable Enhanced Monitoring b) High levels of CPU utilization can reduce query performance and in this case you may want to consider scaling your DB instance class. For more information on monitoring your DB instance. c) Use DB engine specific techniques like for MySQL/MariaDB you can set the "slow_query_log" DB Parameter and query the mysql.slow_log table to review the slow-running SQL queries.
 