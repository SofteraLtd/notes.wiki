* logically isolated network in the AWS Cloud
* can have further subnets within dedicated for Web, Public IP address/DMZ etc
* all the flexibility of doing same as on-prem - just done virtually
* vpc peering to connect 2 vpcs together i.e. merger of 2 firms with aws presence
* have public ip assigned 
* enable hybrid cloud - site-to-site vpn
* public cloud is multi-tenant. For isolation i.e. single tenant dedicated server hardware is possible with vpc
* vpc cost is zero. vpn cost is somewhat
* vpc is region wide - region has multiple 2 or more availability zones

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