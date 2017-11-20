# AWS Directory Service
* Managed service comes in 3 flavours:
1. Dir Service for Microsoft Active Directory (EE) is a **managed Microsoft Active Directory hosted on AWS cloud**. This is **recommended to use for 5000+ users accounts**` 
2. Simple AD is a **Microsoft Active Directory compatible** directory service from AWS, built on Samba 4. This is ideal to start with specially if the org size is smaller (<5k) and don't require the MS AD advance features. Great for running a mix of Linux and Windows instances running on AWS Cloud and managing their identity via simple AD
3. AD Connector is a proxy service for connecting your on-prem Microsoft AD to the AWS Cloud without requiring complex directory syncing and complex federation etc. Use this if you have an existing on-prem MS AD.

# AWS KMS and CloudHSM
* 
