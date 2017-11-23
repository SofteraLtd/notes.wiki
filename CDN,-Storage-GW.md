* CDNs use DNS **geo-location** to determine the geographic location of each request for a web page o other content, then they serve that content from edge caching servers closest to that location instead of the original web server host.
* In most cases using a CDN is completely transparent - end users simply experience better performance while the load on your original website is reduced.
* **How it works** - When a user requests your content that you are serving with Cloudfront, the user is routed to the edge location with lowest latency (time delay), so content is delivered with the best possible performance. If the content is not currently in that edge location, CloudFront retrieves it from the origin server (S3/Webserver) with the definitive versions of your files.
* It optimizes downloads by using geolocation to identify the geographical location of users, then serving and caching content at the edge location closes to each user to maximize performance.
* Cloudfront works as an origin server for multiple other AWS services such as S3 buckets, S3 static sites, EC2, ELB, Route53 and can also front the non-AWS on-prem sites.
* Support all content that can be served over HTTP and HTTPS. Can host **static assets** such as HTML files, images, JS, CSS files, audio and video files, software binaries etc. It can also serve **dynamic content**, hence it can actually be used to deliver your entire website!
* Supports **media streaming** using both HTTP and RTMP
* **Three core concepts** in CloudFront
1. Distributions - you start by creating a distribution, you specify an origin and the type of distribution, and CF creates a new unique domain name for the distribution (based on '<random-no>'.cloudfront.net TLD). To serve files from Cloudfront you need to use this DNS instead of your site's domain name. You can use this domain name as is or create a CNAME alias record in Route53 to use a more user-friendly DNS name in your own domain. The CNAME is auto redirected to your CloudFront distribution domain name.
2. **Origins** - DNS domain name of the origin from where CloudFront can get the definitive version of your objects. **Origins supported include S3 buckets or static S3 websites and HTTP servers located in E2 or in your own data center!**
3. Cache Control - Once requested and served from an edge location, objects stay in the cache until they expire or are evicted to make room for more frequently requested content. By default, **objects expire after 24 hrs**. You can control / set the expiration either using **Cache-Control headers** set on the original server or you configure the min, max and default TTL for objects directly on CloudFront distribution you have created.
* You can remove copies of an object from ALL CloudFront edge locations by calling the **invalidation** API call. This removed regardless of the expiration period set for that object.
* A better practice to invalidation is to use **versioning**. When using versioning the users always see the latest version and CloudFront expire old versions automatically.
* CF can be used for **dynamic content** and also to front **more than one origin servers**! You can configure it to control which requests are served by which origin server.
* **Cache behavior** lets you configure a variety of CloudFront functionalities based on URL path behaviours e.g. apply different behavior for dynamic content based on *.php path pattern. This way the dynamic content can be served from ELB/EC2 instances while the static is served from S3. 
* **how to use CF to serve private content** - In many cases you may want to restrict access to content in CloudFront to only selected requesters, such as paid subscribers or to users in company network. You can do this using 
- **CloudFront Origin Access Identifiers** is a special identity that can be used to restrict access to an S3 bucket only to an Amazon CloudFront distribution. There are other ways also like, Signed URLs, Signed Cookies, and IAM bucket policy, but the **simplest most way** to ensure that only CloudFront has access to a bucket is this!
- **Signed URLS** that are only valid between certain times and optionally from certain IP addresses
- **Signed Cookies** - Require authentication via public 
## When to use and when not!
* Use for popular **static and dynamic content with geographically distributed user base**
* Don't use when all users are at a single location or connecting through a corporate VPN

# Storage Gateway
* On prem virtual appliance to bring Cloud Storage to on-prem applications using familiar standard storage interfaces such as NFS (file), iSCSI (block).
* Transparently store data on Cloud storage such as S3, Glacier an EBS in Cloud-native format - once the data is in Cloud it can be used 
* Has three modes: File Gateway, Volume Gateway and Tape Gateway
* **File GW** (NFS): On prem file storage that is backed by Amazon S3 objects.
* **Volume GW** (iSCSI): On-prem block storage backed by S3 and EBC snapshots
* **Tape GW** (iSCSI): Virtual tape storage in S3 and Glacier with VTL management
* All storage gateways do:
    * use standard storage protocols to seamlessly integrate with on-prem applications (NFS, iSCSI etc)
    * local caching to provide low latency access to your data locally while buffering and storing efficiently to the Cloud
    * native storage on the Cloud - Object, EBS
    * stateless virtual appliances using VMware Hypervisors
* **File GW** - think of it like an NFS mount on top of an S3 bucket. Map data from file to objects. Bucket access through IAM role/policy. Once data is in S3 bucket you can access is directly using S3 native protocol or via the File GW using file protocol.
* **GW-Stored Volume** - primary data stored on-prem, kept local all the times but also async replicated to Cloud as a backup; point-in-time backups stored as EBS snapshots; up to 32 volumes, 16 TB each, 512 TB per GW capacity. Durable offsite backups! **Can't access this data via S3 API or console, has to  be accessed via Storage GW**.
* **Volume GW Cached** - expand on-prem storage into S3. Primary data stored in AWS; frequently accessed data cached on prem; point-in-time backups stored as EBS snapshots; up to 32 volumes, 32 TB each, 1 PB per GW capacity. Large data, but only subset is required by the app, hence cached and kept locally rest is all stored to AWS. **Can't access this data via S3 API or console, has to  be accessed via Storage GW**
* Can create new EBS volumes (and attach to EC2 instances) from Gateway-Stored volume because the backups are stored as EBS snapshots
* AWS is used as a Secondary Data Center in both cases due to async backups of data on Cloud. If your on-prem appliance or entire DC is offline you can launch a new appliance and attach it to the Storage Gateway. You can also fallback to an EC2 instance on the Cloud.
*  **Tape GW** enable you to keep your on-prem current tape software and process while eliminating physical tapes by storing your data in the Cloud more efficiently, and cost effectively. Store them on S3 as virtual tapes, from where they are archived into Glacier. Data is compressed in-transit and at-rest. The VTL (virtual tape libraries) interface lets you leverage your existing tape based backup application infrastructure to store data on virtual tape cartridges that you can create on your Tape GW on the Cloud. A GW can contain 1500 tapes (1PB) data. Virtual tapes appear in your gateway's VTL, a virtualized version of a physical tape library.
