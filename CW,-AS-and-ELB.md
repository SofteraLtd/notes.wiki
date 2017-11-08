# Elastic Load Balancing
* ELB service allows you to distribute traffic across a group of EC2 instances in one or more **Availability Zones**, enabling **high availability** in your app.
* Supports routing and load balancing of **HTTP**, **HTTPS**, **TCP** and **SSL** traffic to EC2 instances.
Provides a stable single Canonical Name **CNAME** entry point for DNS configuration and supports both **Internet-facing** and internal **application-facing** load balancers.
* Built-in health checks for EC2 instances to ensure traffic is not routed to unhealthy instances.
* Managed service, **scales in and out automatically** to meet the demands of increased application traffic and is **highly available within a region itself as a service**.
* **Seamless integration with the Auto Scaling service** to automatically scale the EC2 instances behind the load balancer.
* Also works with VPC to route traffic internally between application tiers.
* Supports integrated certificate management and SSL termination.
* **Elastic LB built-in health-checks are a) ping, b) connection and c) page request**
* ELB **listener** must be configured to accept incoming traffic. Configured with a protocol and a port for front-end (client to load balance) connections and a protocol and a port for back-end (LB to backend- instance) connections (Two connections per use).

## Types of LBs
* **Internet-facing load balancer** receives a public DNS name that clients can use to send requests to your application. The DNS servers resolve the DNS name to your load balancer's public IP address, which can be visible to client apps.
* AWS best practice is always reference a load balancer by its DNS name, instead of by the IP address of the load balancer, in order to provide a single stable entry point.
* Because Elastic Load Balancing service itself scales in and out, it os not recommended to bind an app to an IP address that may no longer be part of a load balancer's pool of resources.
* **Internal load balancer** is used to load balance between multiple tiers of an app. E.g. Internet-facing LB might receive and balance external traffic to the web tier whose EC2 instances then send its requests to a load balancer sitting in front of the app tier. Internal LB can be used route traffic to EC2 instances in private subnets.
* **HTTPS load balancer** for SSL/TLS encrypted connections (SSL offload) for traffic encryption between client and LB and also optionally for connections between LB and your back-end instances.
* ELB provides security policies that have predefined SSL negotiation configurations to use to negotiate connections between clients and the LB. In order to use SSL, you must install an SSL certificate on the LB that it uses to terminate the connection and then decrypt requests from clients before sending requests to the back-end EC2 instances. 
* **ELB does not support SNI Server Name Indication** on your LB. This means that if you want to host multiple websites on a fleet of EC2 instances behind ELB with a single SSL certificate, you will need to add a **SAN Subject Alternative Name** for each website to the certificate to avoid site users seeing a warning message when the site is accessed.

## LB Products
See [Product Details](https://aws.amazon.com/elasticloadbalancing/details/#details)
* Application Load Balancer operates at the request level (layer 7), routing traffic to targets - EC2 instances, containers and IP addresses based on the content of the request. Ideal for advanced load balancing of HTTP and HTTPS traffic, Application Load Balancer provides advanced request routing targeted at delivery of modern application architectures, including microservices and container-based applications.
* Network Load Balancer operates at the connection level (Layer 4), routing connections to targets - Amazon EC2 instances, containers and IP addresses based on IP protocol data. Ideal for load balancing of TCP traffic, Network Load Balancer is capable of handling millions of requests per second while maintaining ultra-low latencies. **Recommended for routing traffic within VPC.**
* Classic Load Balancer provides basic load balancing across multiple Amazon EC2 instances and operates at both the request level and connection level. Classic Load Balancer is intended for applications that were built within the EC2-Classic network. **Legacy - use Application for general purpose client-facing LB use instead**

# Cloud Watch
* Monitors Cloud resources and applications running on AWS. Collects and track metrics, **collects an monitor log files, and set alarms**
* Can be leveraged from Auto Scaling to work together to efficiently and cost-effectively deploy highly available optimized workloads on AWS.
* **Basic level of monitoring for no cost** and it send a limit number of preselected  metrics every 5 minutes. **Basic is default**
* Basic monitoring package has only **hypervisor visible metrics such as CPU utilization**. Can't see OS visible metrics like memory utilization.
* **Detailed monitoring** sends data points to CloudWatch every minute and allows data aggregation. These are at an additional charge.
* Rich set of metrics are available on each AWS Service, plus you can also define **Custom metrics **that are application specific thresholds and EC2 instance memory consumption metrics that are visible to the OS but not visible to AWS. 
* Using CW API you can **PUT** custom Metrics into CloudWatch as name-value pairs that can then be used to create events and trigger alarms same as the default CW metrics. Can retrieve metrics from CW using a **GET** request.
* CW Logs can aggregate application logs from multiple EC2 instances in one place - like LogStash etc and be used to monitor, store, and access log data centrally. 
* **Stores data for 2 weeks only**. For longer storage use DB or S3.

# Auto Scaling
## AS Plans
1. **Maintain current instance levels at all times** - AS perform periodic health check on running instances within an Auto Scaling group and when it finds unhealthy instances, it terminates that and launches a new one. This is for **steady state workloads** that need a consistent number of EC2 instances at all times.
2. **Manual scaling** is the most basic way to scale your instances. Only need to specify the change in the max, min or desired capacity of your AS group. AS manage the process of creating or terminating instances to maintain the updated capacity. This is useful to pre-warm-up the capacity before a major release/event like a launch of a new game.
3. **Scheduled scaling** This is based on predictable peaks like end of year, month spikes.
4. **Dynamic scaling** lets you define parameters that control the AS process in a **scaling policy**. E.g. a policy that adds more EC2 instances to the web tier when the network bandwidth, measured by Amazon CloudWatch, reaches a certain threshold.

## AS Components
* **Launch Configuration** is the template AS uses to create new instances, is composed of three mandatory parts i.e. **launch config name**, **AMI** and **instance type**, and two optional params **security group Id or name** and **key pair**
* The **default limit is 100** launch configurations in a region. Limits are raised typically by raising a support ticket
* **Auto scaling group** is a collection of EC2 instances managed by the AS service. Each ASG contains configuration options to control when to scale in and out. It must contain **ASG name**, **launch config name**, **min** and **max** number of instances that can be in the group. The **desired capacity** is optional param. It defaults to **min** instances. 
* **ASG** can use ondemand or spot instances. On-demand is default. Sport instances in ASG behave exactly the same as they do outside and require flexible workloads that tolerate instance termination with short notice.
* **Scaling policy** is a set of instructions that tells AS whether to scale out, launching new EC2 instances referenced in the associated launch config, or scale in and terminate instances. This is used for **dynamic scaling** in combination with the Cloud Watch alarms. A CW alarm sends a message to the ASG, Auto scaling executes the associated policy to scale the ASG. 
* In large deployments, AS is used to roll out new patches incrementally. The launch config is decoupled from ASG by design so you could modify it by replacing the new AMI, then start terminating or deregistering the old instances one by one.