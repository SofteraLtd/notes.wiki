* IAM is **global** - anything you create will be available globally!
* Email is used only for the root account - rest of all IAM User accounts are simply names
* Root account should be MFA enabled and should NEVER be used for day to day jobs
* Password policies are account-wide - not specific to IAM users. To have different policies you need multiple Amazon root users!
* **Three types of principals**:
    * **Root User** - Permanent and access can't be restricted
    * **IAM User** - Durable, can be removed by an IAM admin and access is controlled via policy
    * **Roles/Temp Security Tokens** - Temporary, expire after specific time interval and access is controlled by policy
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
* For granting specific privileges to specific actors for a set duration of time. These actors can be authenticated by AWS or some trusted external system. When of these actors assumes a role, AWS provides the actors with a temporary security token using STS that actor can use to access the resource. The security token's lifespan is from 15 mins to 36 hours and its specified at creation time.
* **Roles and temp security tokens enable a number of use cases on AWS**:
    * **EC2 Roles** assumed by application running on EC2 to access other resources such a DynamoDB without storing credentials in the app code
    * For **Cross account access** - internal accounts from different regions or accounts from customers, suppliers and avoid distributing access keys to other accounts especially from outside firm!!
    * And **federation**, granting access to users authenticated by external systems. Orgs already have ID respoitory outside of AWS like Active Directory, LDAP, and for web-based identities like Google and Facebook. IAM Identity Providers allow to federate these users and provide them access to resources via roles.
* A role is an IAM object and is associated with a set of permissions just like User or Group
* **Roles are assumed by users, web services, or a federated user**
* Advantage is that you don't need to create permanent credentials and manage password policies, key rotations etc. The role will exist permanently and users will come and go to use it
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

# Federation
* Allows **external identities** secured access to resources in an AWS account **without having to create IAM users**
* A variety of identity providers supported - **two categories**
    * Social identities such as **Facebook, Google, Amazon and OpenID Connect-compatible** (**mostly for Mobile apps/users**). OpenID is used heavily by firms like Salesforce. 
    * Corporate identities from AD 
* Benefits
    * Single Sign On
    * Improve security by minimizing the users need to maintain
    * Simplified admin and management, password policy enforcement etc
* Protocols available include/supported are
    * SAML 2.0 (used by Social identities)
    * AWS Directory Connector (for AD)
    * Custom Federation Proxy (for LDAP and other providers that are not natively supported by AWS Directory Service)
* For this to work you need 
    * Policies - what they can and can't do
    * Roles - provide temp security credentials without defining an IAM user. Role can be assumed by another user/service. No static credentials
    * **STS** - Security Token Service is the magic glue for Federation that **links the AWS Role with a Federated Role**. Web service to provide temp and limited-privilege credentials. The STS is used for external identities as well as leveraged by EC2 to assume a role, get temp access keys via STS (no need to have service accounts (static users) defined!
    * **Sessions** - the STS create time limited keys they expire after a while. The duration of these keys define the session

## STS
* Magic behind **Roles** that
    * Provides temp access to AWS resources
    * Users come from 3 sources:
    1. Federation (typically Active Directory):
        * Uses SAML
        * Grants temp access based off users AD credentials
        * Single sign on using the AWS console w/o assigning IAM credentials
    2. Federation with Mobile Apps - using Facebook, Google, Amazon or other Open ID providers to login
    3. Cross account access between AWS accounts
* How to access (programmatically)
    * API calls
    * or via AWS SDKs
* STS Action APIs
    * **AssumeRole** this typically is used with Corporate Identity (Active Directory). Used for **cross-account** access and federation. One advantage is that **MFA** is supported. Security credentials will range from 15 mins to 1 hr. Default is 1 hr. Request new credentials after the expiry.
    * **AssumeRoleWithWebIdentity** with Amazon, Google etc. Same idea as AssumeRole but for users authenticated using Web Identity providers. Any user who passes the web identity token can make this API call. **MFA is not** supported. Like AssumeRole the credential lifetime varies from 15 mins to 1hr.
    * **GetFederationToken** for temp access to **non-AWS federated** user. Only IAM user or root account can make this API call. Not for Active Directory. Non-AWS here means non-AWS in this account. MFA is not supported. A typical use is in a proxy application that gets temporary security credentials on behalf of distributed applications inside a corporate network. [More](http://docs.aws.amazon.com/STS/latest/APIReference/API_GetFederationToken.html)

## SAML
* Open standard used by many identity providers (even AD supports it)
* Simplifies Federation
* Use cases
    * Web-based SSO to AWS Management Console
    * Federated access to user or app to make various AWS API calls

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
* You enable CT on region by region bases - **recommended to enable in all regions** even if you are not using them. The CT console has an option to enable for all regions!
* You create an S3 bucket and can consolidate all logs from all locations and store them centrally
* Cloud Trail export to S3, with life cycle policy to move / archive stuff into Glacier

## Access Advisor
* Help identify unnecessary permissions (principle of least privs)
* Simply tells you when the service is last accessed using a user
* When users move roles within a firm they could have stale groups / roles in AWS still assigned. This tool can help identify those

## Credential Report
* Helps us figure out which keys are associated with which users and when were they last rotated
* Helps with the compliance reports etc
* Lists all users in your account and the status of their various credentials, including passwords, access keys, and MFA devices
* Making sure the passwords and access keys are rotated frequently

## Trusted Advisor
* Online resource helps reduce your cost, increase your overall performance, improve security by optimizing your environment.
* Looks for cost optimizations since you don't use them
* Give you performance tips (via CloudWatch data that is already enabled at Hypervisor level)
* Help us on security
* And on Fault tolerance etc
* Notify for issues via Trusted Advisor Notifications
* Recent changes in AWS and alert you if you want to leverage them
* Provide Action Links - suggestions on how to improve things

## Inspector
* Its an **application security assessment tool**
* Select the template for compliance standard rules for your app
* On security findings it provides guidance 
* Includes scanning and activity monitoring engine
* includes a lib of common vulnerabilities, best practices, and compliance standards
* Can be automated via APIs
* Has telemetry by collecting behavioral data from runtime
* In IAM it can check the **password min/max age**, **password complexity**
* Agent-based service. Priced per agent per assessment per month

# Multiple AWS Accounts
* Use cases:
    * Reduce the size of blast radius after security breach
    * Isolation between workloads of administrators
    * Limit visibility of workloads by different administrators
    * Isolation of auditing data
* May be for different environments or due to LOBs or even Projects
* Has challenges i.e. with **centralized billing**, cost and usage, ensuring consistent security/policies between accounts etc
* Consolidated Billing in AWS is essential with multi accounts under single Org. One account is designated as **payer** account for the Org. Enable this feature on the Payer account and add all other accounts under it. The payer account use the same email as Root account
    * Get only One bill
    * Still can see the charges separately under each individual account
    * You get volume discounts that are applied across all the accounts
* Use Roles for cross account access
