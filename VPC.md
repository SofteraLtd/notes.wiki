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

