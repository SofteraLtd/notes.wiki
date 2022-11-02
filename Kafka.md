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
* Apache **Zookeeper** to manage worker nodes (brokers) in a kafka cluster. It manages config info, health status, etc
* **Zookeeper** manages the cluster and it's the Zookeeper who's responsible for assigning a Broker to be responsible for a Topic
* Worker nodes can have roles: Controllers, Leaders and Followers
* A Controller node is selected via Controller Election, and manages work distribution, knowledge of workers active state and activity status etc
* Controller assigns work to a Leader who forms a quorum with Follower nodes (based on Replication factor)
* Both Producer and Consumer app puts a load on the Cluster however, the load from Consumption is lot more than Producers on the Cluster

# Installation
* Linux, Java 8 and Scala runtime dependencies
* Grab binary distro from one of official kafka mirrors
* config/**server.properties** is the Broker configuration file
* config/**producer.properties** and config/**consumer.properties**
* bin/zookeeper-server-start.sh config/zookeeper.properties
* bin/kafka-server-start.sh config/server.properties
* bin/zookeeper-server-start.sh config/zookeeper.properties
* bin/kafka-topics.sh to create a topic
* bin/kafka-console-producer.sh to start producing
* bin/kafka-console-consumer.sh to start consuming

# Topic
* Named feed or category for messages!
* Logical entity spans across entire cluster of brokers
* Physically represented as a Log file
* New Messages are appended to a time ordered sequential stream
* Each Message / event is immutable (can't be changed once received)
* Each Message has a **timestamp**, **unique identifier**, and binary **payload** of data. 
  * Timestamp represents when a message is received by the Kafka broker
  * Combination of Timestamp and MessageID determines where the message is placed within a Kafka Topic
* The **Message Offset** is a critical concept - it's a placeholder (cursor or bookmark) for the last read message position for a consumer!
* The offset is entirely established and maintained by the Consumer. offset: 0 means start consuming from the beginning
* **Message Retention Policy** determines the time/duration for how long a Kafka topic can retain messages. It's configurable in hours, the default is 168 i.e. 7 days. Passed that they will start truncating like a circular log!
* All messages are retained whether they are consumed or not!
* The Retention policy is defined on a per topic basis

# Transaction Commit Log
* Pub Sub messaging rethought as a distributed commit log!

# Partition
* A Topic is represented as one or more **physical log files** called **partitions**. Partition == Log
* Number of partitions in a topic is based on the intended use-case. It's configurable on per topic!
* Partitions provide Scalability, Fault-tolerance, and higher throughput
* Each partition is maintained on one or more brokers
* Each partition must fit on one machine, it can't split across machines!
* Each topic has at-least 1 partition. A single partition topic is therefore limited to a single broker's capacity/ IO constraints
* Hence the scalability formula in Kafka is multiple partitions and ideally managed / residing on a different broker node
* Each Partition is mutually exclusive and they receive unique messages in Kafka topic. This allows a topics load distributed! This also allows parallelism during consumption as a Consumer can simultaneously consume from all partitions!
* How Kafka producer can split messages amongst the partitions is based on a partitioning scheme. If none is specified then default is round-robin









