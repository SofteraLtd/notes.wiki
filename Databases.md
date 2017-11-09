* Common usecase for NoSQL is managing user session state, user profiles, shopping cart data, or time series data
* RDS is used for OLTP use cases
* Redshift is a purpose built Data warehouse for OLAP use

# RDS
* Amazon RDS manages the work involved in setting up a relational database: from provisioning the infrastructure capacity you request to installing the database software. Once your database is up and running, Amazon RDS automates common administrative tasks such as performing backups and patching the software that powers your database. With optional Multi-AZ deployments, Amazon RDS also manages synchronous data replication across Availability Zones with automatic failover.
* Expose a database endpoint to connect and execute SQL. **No shell level access** and restrict certain system procedures and tables that require advanced privileges.
*  Using the Multi-AZ deployment option, you can run mission-critical workloads with high availability and built-in automated fail-over from your primary database to a synchronously replicated secondary database.
* Using Read Replicas (async replicated), you can scale out beyond the capacity of a single database deployment for read-heavy database workloads.
* Scale up or down **compute memory and storage** of your database instance on the fly. 
* For DB migration use native tools like MySQLDump, or AWS DB Migration Service with a UI and support to translate from one DB engine to another.
* RDS provides a consistent deployment and operational model across multiple different engines. This is achieved by limiting low level access to the infra - you can't SSH into hosts and install custom software!
* You can only connect using SQL admin tools or use DB option groups and DB param groups to change the behaviour or feature configuration for a DB instance.

## Database Instance
* A **DB Instance** is an isolated db environment deployed in your private network segment in the cloud. Each DB instance runs and and manage a popular commercial or open source db engine on your behalf.
* A **DB Instance can contain multiple different databases**, all of which you create and manage within the DB Instance itself by executing SQL commands with the Amazon RDS endpoint.
* These dbs can be created, accessed and managed using the same SQL client tools apps that you use today - can use your current **ETL tools** to query, analyse, modify and admin the dbs in the same way with the same drivers as usual.
* The compute and memory resources of a DB Instance are determined by its DB Instance Class. There's a huge range starting from db.t2.micro to db.r3.8xlarge. As your need change overtime you can up or downgrade the class.
* Can also modify the storage size, perf characteristics overtime
* DB features and common configuration settings are exposed and managed using **DB parameter groups** and **DB option groups**
* The parameter group act as a container for engine configuration values that can be applied to one or more DB instances. Changing them for an existing instance would require a reboot.
* Option group acts as a container for engine features, which is blank by default. This is where you can specify installing optional packs like Oracle Statspack, SQL Server Mirroring extension.
* By default, customers are allowed to have up to a total of 40 Amazon RDS DB instances. 

## Storage options
* RDS is built using EBS, hence allows you to select the right storage option based on your perf and cost requirements. 
* Based on DB engine and workload you can scale up to 4 to 6TB provisioned storage and up to 30k IOPS. Supports Magnetic, GP-SSD and Provisioned IOPS SSD.
* Magnetic is for light IO workloads, GP-SSD is excellent for small to medium sized DBs (general purpose use, best fit!), PIO-SSD for I/O intensive workloads, particularly DB workloads that are sensitive to storage performance.

## Aurora a hardened MySQL rebadge from AWS
* AWS Aurora is MySQL++ - a commercially hardened version of MySQL community edition from AWS. Commercial grade, enterprise ready DB at a fraction of a cost.
* Aurora is a fully managed service, MySQL compatible, 5 times the performance, and provide a transparent switch to existing MySQL users.
* Aurora has master slave architecture - MultiAZ deployment. Can have up to 15 slaves distributed across different zones. Slaves are read-only.


## Licensing
* Two types of licensing exist for MS SQL Server and Oracle: **Lic Included** and **Bring Your Own**
* Lic included model, the lic is held by AWS and included in the RDS Instance price.
* BYOL is where customer brings own and manage, track themselves.

## Backup and Recovery
* Consistent approach across different DB engines.
* Two approaches: **Automated backups** and **manual snapshots**. Most use a combination of both!
*  Each Org has a RPO **Recovery Point Objective** and RTO **Recovery Time Objective** for important applications based on the criticality of the application and the expectatiosn of the users.
* It's typical to have **RPO measured in minutes** and **RTO measured in hours or even days**
* RPO is defined as the **maximum period of data loss that is acceptable** in the event of a failure or incident. For example, many systems backup transaction logs every 15 mins to allow them to minimise data loss in the event of an accidental deletion or hardware failure.
* RTO is defined as the **maximum amount of downtime that is permitted to recover from backup and to resume processing**. For large DBs this can take hours to restore from a full backup. In an event of a hardware failure, you can reduce this to minutes by failing over to another node. You should have a recovery plan that at a minimum, lets you recover from a recent backup.

## Automated Backups
* 
