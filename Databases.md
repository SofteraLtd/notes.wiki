* Common usecase for NoSQL is managing user session state, user profiles, shopping cart data, or time series data
* RDS is used for OLTP use cases
* Redshift is a purpose built Data warehouse for OLAP use

# RDS
* Simplifies the setup, operations and scaling of a RDBMS on AWS. Support all mainstream RDBMS providers.
* Amazon Relational Database Service (Amazon RDS) makes it easy to set up, operate, and scale relational databases in the cloud. It provides cost-efficient and resizable capacity while managing time-consuming database administration tasks, freeing you up to focus on your applications and business.
* Expose a database endpoint to connect and execute SQL. **No shell level access** and restrict certain system procedures and tables that require advanced privileges.
* Can use your current **ETL tools** to query, analyse, modify and admin the db in the same way with the same drivers as usual.
* A **DB Instance** is an isolated db environment deployed in your private network segment in the cloud. Each DB instance runs and and manage a popular commercial or open source db engine on your behalf.
* The compute and memory resources of a DB Instance are determined by its DB Instance Class. There's a huge range starting from db.t2.micro to db.r3.8xlarge. As your need change overtime you can up or downgrade the class.
* Can also modify the storage size, perf characteristics overtime
* DB features and common configuration settings are exposed and managed using **DB parameter groups** and **DB option groups**
* The parameter group act as a container for engine configuration values that can be applied to one or more DB instances. Changing them for an existing instance would require a reboot.
* Option group acts as a container for engine features, which is blank by default. This is where you can specify installing optional packs like Oracle Statspack, SQL Server Mirroring extension.
* For DB migration use native tools like MySQLDump, or AWS DB Migration Service with a UI and support to translate from one DB engine to another.
* RDS provides a consistent deployment and operational model across multiple different engines. This is achieved by limiting low level access to the infra - you can't SSH into hosts and install custom software!
* You can only connect using SQL admin tools or use DB option groups and DB param groups to change the behaviour or feature configuration for a DB instance.

## Aurora a hardened MySQL rebadge from AWS
* AWS Aurora is MySQL++ - a commercially hardened version of MySQL community edition from AWS. Commercial grade, enterprise ready DB at a fraction of a cost.
* Aurora is a fully managed service, MySQL compatible, 5 times the performance, and provide a transparent switch to existing MySQL users.
* Aurora has master slave architecture - MultiAZ deployment. Can have up to 15 slaves distributed across different zones.


## Licensing
* Two types of licensing exist for MS SQL Server and Oracle: **Lic Included** and **Bring Your Own**
* Lic included model, the lic is held by AWS and included in the RDS Instance price.
* BYOL is where customer brings own and manage, track themselves.


