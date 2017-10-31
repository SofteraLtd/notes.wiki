#  High Availability, Fault Tolerance and Scalability
* Accounts for 60% of the exam!
* **High Availability** - the system will continue to function despite the complete failure of any component of the architecture.
* **Fault Tolerant** - the system will continue to function **without degradation in performance** despite the complete failure of any component of the architecture.

## Achieving HA on AWS
* Use multiple AZs and other regions
* Use Auto Scaling
* Take advantage of HA services such as
    * Multi-AZ on Amazon RDS
    * S3
    * DynamoDB
    * Elastic Load Balancer
    * SQS

## Achieving Fault Tolerance on AWS
* Use the HA services to provision enough capacity to ensure that there is still sufficient compute to meet SLAs, even if a component fails.
* Guaranteeing fault tolerance often involves additional compute capacity.

## Is Every Fault-Tolerant Service Highly Available? 
### HA services 
* Multi-AZ Amazon RDS – Multi-AZ 
* Amazon S3 – multiple copies stored in different AZs 
* Elastic Load Balancing – provides a highly available LB cluster 
* Amazon SQS – a scaling and highly available messaging cluster 
* Amazon DynamoDB – see below 
* Amazon Route 53 – see below 

### FT services 
* Amazon DynamoDB – “built-in fault tolerance, automatically and synchronously replicating your data across multiple Availability Zones in a region for high availability and to help protect your data against individual machine, or even facility, failures.” 
* Amazon Route 53 – “‘100% Available’ means that Amazon Route 53 did not fail to respond to your DNS queries during a monthly billing cycle.” 