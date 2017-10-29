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
* Horizontally scalable, redundant, highly available VPC component.
* Within VPC the EC2 instances are only aware of their private IP addresses. When traffic is sent to the internet, the IGW translates the reply address to instance's public IP address (or EIP) and maintains a 1-2-1 mapping of the instance private and public IP address. The IGW receive response/incoming Internet Traffic, translates the destination address (public IP) to the private IP address via a lookup on its map and forwards the traffic to the VPC.
* Must do the three steps to create a public subnet:
a) Attach IGW to your VPC
b) Create a subnet route table rule to send all **non-local traffic** (0.0.0.0/0) to the IGW. 0.0.. CIDR means anything else that has no route to be routed to the IGW.
c) Configure your network ACLs and security group rules to allow relevant traffic to flow to and from your instance.
* For EC2 instance to send and receive traffic from the internet **assign a public IP or EIP** address

## DHCP
* Dynamic host config protocol is an industry standard way of passing configuration info to hosts on a TCP/IP network.  E.g. **domain-name** = softera.io - default is domain name for your region e.g. eu-west-1.compute.internal and **domain-name-servers** = The IP addresses of up to four domain name servers, or default is AmazonProvidedDNS.
* EC2 instances you launch into a non-default VPC are private by default; they're not assigned a public IPv4 address unless you specifically assign one during launch, or you modify the subnet's public IPv4 address attribute. By default, all instances in a non-default VPC receive an unresolvable host name that AWS assigns (for example, ip-10-0-0-202). You can assign your own domain name to your instances, and use up to four of your own DNS servers. To do that, you must specify a special set of DHCP options to use with the VPC.
* To assign your own hostname to EC2 instances in VPC, create a custom DHCP option set and assign to your VPC. 
* DHCP options sets are associated with your AWS account so that you can use them across all of your virtual private clouds (VPC).
* You can create multiple sets of DHCP options, but you can associate only one set of DHCP options with your VPC at a time.

## EIP
* is a static public IP address in the pool for the region that you can allocate to your account (pull fom the pool) ad release (return to the pool). 
* allows you to maintain a set of IP addresses that remain fixed while the underlying infra may change over time.
* **Important points for the exam**:
* You must first allocate an EIP for use within a VPC and then assign it to an instance.
* EIPs are specific to a region - not cross reusable across regions
* one to one relationship exist between network interfaces and EIP
* can move EIP from one instance to another either within a same VPC or a different VPC in the same region
* they remain associated with your AWS account until you explicitly release them
* there's a nominal charge for EIP allocated to account even when they are not associated with a resource

## ENIs
* is a virtual network interface that you can attach to an instance in a VPC
* Only available in VPCs only, have one public IP and multiple private IP addresses. One primary private IP (from multiple).
* You can create a network interface, attach it to an instance, detach it from an instance, and attach it to another instance. A network interface's attributes follow it as it is attached or detached from an instance and reattached to another instance. When you move a network interface from one instance to another, network traffic is redirected to the new instance.
* Each instance in your VPC has a default network interface (the primary network interface) that is assigned a private IPv4 address from the IPv4 address range of your VPC. You cannot detach a primary network interface from an instance. You can create and attach an additional network interface to any instance in your VPC. The number of network interfaces you can attach varies by instance type.
* Assigning a second network interface to an instance via an ENI alows it to be dual-homes (have network presence in different subnets).

## Endpoint
* Enables a **private connection** between VPC and another AWS service such as S3, Dynamo DB w/o requiring access over the internet or through a NAT instance, VPN or Direct Connect.
* An endpoint enables instances in your VPC to use their **private IP addresses to communicate with resources in other services**. Your instances do not require public IPv4 addresses, and you do not need an Internet gateway, a NAT device, or a virtual private gateway in your VPC
* You use endpoint policies to control access to resources in other services. Traffic between your VPC and the AWS service does not leave the Amazon network.
* Endpoints are virtual devices. They are horizontally scaled, redundant, and highly available VPC components that allow communication between instances in your VPC and AWS services without imposing availability risks or bandwidth constraints on your network traffic.
* Can create multiple endpoints for a single service so you can use different route tables to enforce different access policies from different subnets to the same service.
* To create a VPC: 
a) Specify the VPC in which to create the endpoint
b) the service to which you're connecting. A service is identified by a prefix list of the form com.amazonaws.<region>.<service>. 
c) Attach an endpoint policy to your endpoint that allows access to some or all of the service to which you're connecting. 
d) Specify one or more route tables to control the routing of traffic between your VPC and the other service. Subnets that use these route tables have access to the endpoint, and traffic from instances in these subnets to the service is then routed through the endpoint. The routing rule (Destination : Target) is made of: Service as destination and the Endpoint ID as the target.

## Peering
* A Peering connection is a networking connection between two VPCs that enables instances in either VPC to communicate with each other as if they are within the same network.
* Peering can be between own VPCs or with a VPC in another AWS account **within a single region**.
* A peering is neither a gateway nor a VPN connection and does not introduce a single point of failure for communication.
* They are created through **request/accept protocol**. The owner of the requesting VPC sends a request to peer to the owner of the peer VPC. The request needs to be accepted or rejected and **expires in one week**.
### Exam focus:
* You cannot create a peering connection between VPCs that have **matching or overlapping CIDR blocks**
* Cannot creating peering between VPCs in **different regions**
* Transitive routing is not supported among the peered entities i.e. A-B peering and A-C peering does not mean B-C exist!
* A VPC may have multiple peering connections, the peering **relationship is one-to-one** i.e. two VPCs can only have a single peering connection between them at the same time. 

## Security Groups
* A virtual **stateful** firewall at **instance level** that controls inbound and outbound network traffic to AWS resources and EC2 instances.
* All EC2 instances must be launched into a SG. If a security group is not specified at launch time then the **default SG for the VPC** is used.
* VPC has a default SG and Network ACL (subnet level firewall)
* The VPC default SG **allows communication between all resources within the SG**, allows all outbound traffic, and denies all other traffic.
* You may change the rules for the default SG but you **may not delete* the default SG.
### Exam focus:
* You can create up to 500 SG for each VPC
* You can add up to 50 inbound and 50 outbound rules to each SG. If you need to apply more than 100 rules to an instance, you can associate up to five SGs with each network interface.
* You can specify **allow rules**, but no deny rules. This is an **important difference between SG and ACLs**.
* You can specify separate rules for inbound and outbound traffic.
* By default no inbound traffic is allowed until you allow inbound rules to the SG. (Default SG has an explicit rule that allows instances to communicate within the SG). 
* By default new SGs have an outbound rule that allows all outbound traffic. You can remove the rule and add outbound rules that allow specific outbound traffic only.
* SGs are stateful. This means that responses to allowed inbound traffic are allowed to flow outbound regardless of outbound rules and vice versa. **This is an important difference between SG and ACLs**.
* Instances associated with the same SG can't talk to each other unless you add rules allowing it (exception: the default security group has these rules by default).
* You can change the SGs with which an instance is associated after launch and the changes will take effect immediately.

## Network ACLs
* A network ACL is another layer of security that acts as a **stateless firewall** on a **subnet level**.
* A network ACL is a **numbered list of rules** that are **applied in order**, starting with the lowest numbered rule, to determine whether the traffic is allowed **in or out** of any subnet associated with the network ACL.
* VPCs have a **default ACL** that is associated with every subnet and it **allows all inbound and outbound traffic**.
* When you create a new ACL, the initial config is to deny all in and out traffic.
* Overall every subnet **must be associated** with network ACL.
* See use-case specific recommended ACLs: [here](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Appendix_NACLs.html)
### Key diffs between ACL and SG
* SG operates are instance level (first layer of defense) whereas ACL operates at the subnet level (second layer of defense)
* SG supports allow rules only whereas **ACL supports both allow and deny rules**
* SG is stateful, return traffic is always allowed irrespective of its in rules, whereas ACL is stateless, **return traffic must be explicitly allowed by rules**
* In SG, AWS evaluates all rules before deciding whether to allow traffic, whereas in ACL the AWS processes rules in number order when deciding to allow traffic.
* SG is applied selectively to individual instances, where ACL is automatically applied to all instances in the associated subnets; this is a backup layer of defense, so you don't have to rely on someone specifying the security group.




## Legacy 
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