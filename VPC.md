* VPC is the networking layer for EC2 and allows to build own virtual network within AWS.
* Within a region you can create multiple logically isolated VPCs
* Address space cannot be changed  after the VPC is created. It can be from /16(65,536) or /28 (16) and should not overlap any other network with which they are to be connected.
* There are two networking platforms within AWS - **EC2-Classic** and **VPC**. Accounts created after Dec 2013 only support EC2-VPC, will have a default VPC created in each region with default subnets in each Availability zone.
* Mandatory parts: Subnets, Route tables, DHCP option sets, Security groups, Network ACLs
* Optional parts: Internet Gateways; Elastic IP; Elastic Network Interfaces; Endpoints; Peering; Network Address Translation instances / Gateway; and Virtual Private Gateway (VPG), Customer Gateways (CGWs), and Virtual Private Networks (VPN).

## Subnets
* Is a segment of a VPC's IP address range where you can launch EC2 instances, RDS databases, and other AWS resources.
* AWS **reserves** the **first 4** IP addresses and **the last IP address of every subnet** for internal networking use. 
* Subnets **reside within one availability zone** and cannot span zones. One subnet means one AZ, however, you can have multiple subnets within an AZ.
* Classified a **public**, **private** or **VPN-only**.
* In public subnet the associated Route table directs the subnet's traffic to the IGW. Private is where there's no IGW routing and VPN-only is where there's RT directs to the VPG and there's no IGW.

## Route Tables - RT
* Is a table with a set of rules that are applied to the subnet and used for traffic routing
* RT routes enable EC2 instances within different subnets to communicate
* Each RT has a default route called the **local route**, which enables communication within the VPC and can't be modified or removed.
* Each VPC comes with a **main route table** that you can modify. Can also create additional custom route tables
* Each subnet must be associated with a route table to control its routing. If you don't bind it explicitly, it will use the main RT.
* You can replace the main RT with your custom one, if you want all new subnets to automatically associate with yours' instead.
* Each RT is a table specifies a **destination CIDR** and a **target** pair e.g. | 172.31.0.0/16 , local | and | 0.0.0.0/0 , igw |

## IGW
 



* logically isolated network in the AWS Cloud
* can have further subnets within dedicated for Web, Public IP address/DMZ etc
* all the flexibility of doing same as on-prem - just done virtually
* vpc peering to connect 2 vpcs together i.e. merger of 2 firms with aws presence
* have public ip assigned 
* enable hybrid cloud - site-to-site vpn
* public cloud is multi-tenant. For isolation i.e. single tenant dedicated server hardware is possible with vpc
* vpc cost is zero. vpn cost is somewhat
* vpc is region wide - region has multiple 2 or more availability zones.

# Elements
* one or multiple subnets
* route tables (control how traffic is routing)
* internet gateways
* elastic IPs (public ip addresses associated with instances)
* endpoints to access other aws resources like s3 w/o going to the internet
* NAT gateways
* peering connections 
* netrwork ACLs
* security groups
* vpn

# Characteristics
* AWS reserves 5 IP addresses per subnet (first 4 and last 1) for gateways etc
* 3 types of subnets - private, public or vpn
* subnets cannot span AZs
* single region multiple AZs
* VPC span multiple AZs
* CIDR block can be anywhere between 16 - 28
* can select IP prefix

# Security
* security groups apply at resource level
* resource level traffic firewall (instance, elb, etc)
* ingress and egress
* stateful: return traffic allowed
* acl provide source and protocol filtering
* acls are subnet level traffic firewall (separate inbound and outbound rule set)
* statless: traffic is strictly filtered

## TAGS
* Every resource in AWS has a tag, helps with billing to itemize the cost of each and every resource, business unit chargebacks, automation/scripting purposes etc

## NAT Instance 
* created in DMZ (public subnet) and used purely to provide internet access to the private subnet instances (DB, App servers)
* NAT gateway is a managed service, much easier to setup and has built-in HA
* Routing tables are configured to configure who in VPC can access the NAT GW/instance, and its the binding to the subnet.


## NAT Bottlenecks
* NAT instance is a bridge between pvt and public networks. In case a bottleneck, use NAT gateway instead of an instance (recommended)
* Another strategy is to scale up the NAT instance (increase instance size) or can also use enhanced networking
* Scale out: add NATs / subnets and distribute workloads
* HA for NAT is possible i.e. failover to another NAT is supported (NAT Gateway is a platform service already has HA and scalability)