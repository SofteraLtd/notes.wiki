# Overview
* Horizontally scalable
* High throughput
* Reliable and durable messages
* Loosely coupled Producers and Consumers
* Tool of choice for 'data movement at scale' in the enterprises

# Architecture
* **Pub-Sub** domain
* **Producer**s and **Consumer**s exchange messages via Topics in Kafka
* Topics can be on-demand or up-front named / created
* Kafka **Broker** is the daemon service that is managing topics
* Broker's design is what makes Kafka distinct from traditional messaging brokers. 
* Kafka **cluster** is a grouping of multiple Brokers. Over 1400+ brokers in Linkedin cluster!
* Netflix has over 4k Brokers, across 36 clusters, processing over 700 billion messages per day
* Apache Zookeeper to manage worker nodes (brokers) in a kafka cluster. It manages config info, health status, etc
* Worker nodes can have roles: Controllers, Leaders and Followers
* A Controller node is selected via Controller Election, and manages work distribution, knowledge of workers active state and activity status etc
* Controller assigns work to a Leader who forms a quorum with Follower nodes (based on Replication factor)
* Both Producer and Consumer app puts a load on the Cluster however, the load from Consumption is lot more than Producers on the Cluster



