>[!DEFINITION] AWS
>An AWS account is a container for identities (users) and resources

- When creating an AWS Account you provide an account name, a unique email address and a credit card (**ACCOUNT ROOT USER**)
- The account root user has full control of the AWS Account and any resources.
- Identity and Access Management (IAM) Users, Groups and Roles can also be created and given FULL or LIMITED permissions


>[!DEFINITION] IAM
>

**IAM** is made up of three (3) Identities

- User -> Identities which represents humans or applications that need access to your account
- Group -> Collection of related users
- Role -> Can be used by AWS services, or for granting external access to your account

IAM policy Allow or Deny access to AWS services

IAM performs the 3 basic functions
- Manages Identities
- Authenticate
- Authorize

IAM has no cost and it is global service that is globally resilient. It allows for Identity Federation and MFA but has no direct control on external accounts or users.


```shell

# Setting up aws access keys

Access Key ID xxxxxxxxx
Secret Access Key xxxxxxxx

aws configure --profile <name_of_profile>
aws s3 ls --profile <name_of_profile>

```




>[!DEFINITION] Cloud Computing
>
>Criteria of Cloud Computing
>
>1. On-Demand Self Service
>2. Broad Network Access
>3. Resource Pooling
>4. Rapid Elasticity
>5. Measured Service







