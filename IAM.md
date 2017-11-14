* IAM is **global** - anything you create will be available globally!
* Email is used only for the root account - rest of all IAM User accounts are simply names
* Root account should be MFA enabled and should NEVER be used for day to day jobs
* Password policies are account-wide - not specific to IAM users. To have different policies you need multiple Amazon root users!

# Groups
* Define groups like IT Admin, Software Developer etc and then assign permissions (policies) to a group. Then just add/drop users from the group instead. 
* A User can be in multiple groups e.g. a Developer who's also an Admin!
* Groups can't be nested into each other - must stay standalone. Sharing is by having users partake in multiple groups.
* Can you override and add more restrictive permissions to a user while he stays under a group? Put him in a separate group or add him to another group with deny policies in it.

# Users and Groups Best Practices
* Lock away the root account - it can't be limited. Lock away the MFA token also. Treat them like Credit cards!
* Create individual IAM users for each individual person
* Use groups to delegate the permissions
* Follow the principal of **granting least privileges**
* Use strong password policy for IAM users
* Enable MFA for any privileged users
* Rotate credentials regularly, otherwise people will never change passwords
* Use policy conditions for extra security

# Policies
* Made up of 4 primary parts:
    * **Effect**
    * **Actions**
    * **Resources** 
    * **Conditions**
* Effect is just **ALLOW** or **DENY** - with both which one takes precedence? - the DENY - based on least privileges!
* Actions are specific privs like what can you do! They are fine-grained e.g. s3:CreateBucket
* Resource is ARN - S3 Bucket 'Sales EU'
* Conditions are to provide very granular time sensitive privileges - Date on or after Nov 24, 2017 at 8 AM
* All above is put together in one policy and assign to a group or a role
* Logical OR is applied within and across all policies 
* **Policy Simulator** is excellent to test out existing or new and find the impact of policy changes. Makes it much easier to test the policies for different users! You can see all Users policies in one place.

# Roles
* For cross account access, delegation and federation
* A role is an IAM object and is associated with a set of permissions just like User or Group
* **Roles are assumed by users, web services, or a federated user**
* Advantage is that you don't need to create permanent credentials. The role will exist permanently and users will come and go to use it
* Provide temp credentials for granting access to apps and services
* You can federate using existing active directory accounts, Facebook, Google accounts etc
* Different Amazon accounts can get access using this
* Admin creates a role and then allows different entities to assume that role (delegate)
* The delegation can be done within the same AWS account (EC2 instance is delegated via a role to access DynamoDB), between accounts owned by the same Org (multiple AWS accounts across regions), or between accounts owned by different organizations.
* Roles have two separate policies
    * **Trust Policy** with roles that define **who can assume the role** e.g. EC2 instances
    * **Permissions policy** is **what actions and resources a user can use**
* Prior to roles the old way was to store credentials inside / with the application code. **Not a security best practice**
* EC2 instance has a role attached which now allows it to do whatever on S3, DynamoDB etc it needs to do. Nothing goes inside the application code. Any or all apps on that EC2 instance will now have the role/access
* You can only assign roles to EC2 at their build time - can't add them later (under Assign IAM Role)
* The EC2 instance should be purpose built used for single responsibility, keeping with the least privileges principal
* Another common use case and best practice: Use roles to provide privileges to temp consultants working for a firm can have roles to manage the systems w/o having own accounts created / maintained
* Admins from multiple regions can assume roles in another region and provide backup when the regional admin is off, without having own accounts defined per region / AWS account

## Demo 
* Assigning a role to access S3 bucket to EC2 instances
* Define a role with appropriate policy and then create the EC2 instance with the IAM role
* Verify it works by login to the EC2 instance and check instance's meta data
> curl http://169.254.169.254/latest/meta-data/iam/security-credentials/'rolename'
* Test
> aws s3 ls s3://'bucket name'
* You can copy any image files locally and just reference them locally from your website

# Auditing
> Who, Which Resource accessed, Action Taken, When and Where, and What Result/Outcome of that action?
* Help maintain individual accountability
* Provide data security and reliability 
* and Troubleshooting and remediating issues
* Required for compliance and regulatory reasons

## Tools for Auditing
1. CloudTrail
    * Track the API access of all tools within AWS - SDK, Console, CLI.
    * **Who did what within the account**
2. Amazon Inspector
    * **Who did what within the instance**
    * Has templates associated with it
3. Trusted Advisor
    * How to optimize the account from security perspective
4. Access Advisor
    * Great tool to tell who's accessing what and great when used with **Credential Report**
5. Credential Report

## CloudTrail
* Display: **which user**, **which AWS service**, **request params** that were part of the access, **source IP**, **what time**, and finally **response (output)**
* Common **use cases** include **security analysis**, **track changes to AWS resources**, **trouble shoot operational differences**, **compliance checks**
* In security analysis it can **track changes to your IAM policies**, or someone trying to **login into (hack) your AWS account**, or when someone is trying to **access via API and fails at auth**
* You enable CT on region by region bases - **recommended to enable in all regions** even if you are not using them.
* You create an S3 bucket and can take all logs from all locations and store centrally
* 