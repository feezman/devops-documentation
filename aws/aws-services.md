# AWS Services Reference

## 1. Introduction

Amazon Web Services (AWS) is a cloud computing platform that provides infrastructure and managed services for hosting applications, storing data, managing networks, and deploying workloads.

## 2. Common AWS Services

| Service | Category | Description |
|---|---|---|
| EC2 | Compute | Provides virtual servers in the cloud |
| S3 | Storage | Object storage for files, backups, and data |
| VPC | Networking | Provides an isolated virtual network |
| IAM | Security | Manages users, roles, and permissions |
| RDS | Database | Managed relational database service |
| Route 53 | Networking | Domain registration and DNS service |
| CloudWatch | Monitoring | Monitors resources, applications, and logs |
| Lambda | Serverless | Runs code without managing servers |
| EBS | Storage | Provides block storage volumes for EC2 |
| ELB | Networking | Distributes incoming traffic across targets |

## 3. AWS Networking Concepts

- **VPC:** A logically isolated network in AWS.
- **Subnet:** A segment of an IP network within a VPC.
- **Internet Gateway:** Enables communication between a VPC and the internet.
- **NAT Gateway:** Allows resources in private subnets to initiate outbound internet connections.
- **Security Group:** Acts as a stateful virtual firewall for resources.
- **Network ACL:** Provides stateless subnet-level traffic filtering.

## 4. AWS CLI Commands

| Command | Description |
|---|---|
| `aws --version` | Displays the AWS CLI version |
| `aws configure` | Configures AWS CLI credentials and settings |
| `aws sts get-caller-identity` | Displays the identity associated with the active credentials |
| `aws s3 ls` | Lists S3 buckets |
| `aws ec2 describe-instances` | Lists EC2 instance information |
| `aws iam list-users` | Lists IAM users |

## 5. AWS Security Best Practices

1. Apply least-privilege access through IAM.
2. Enable multi-factor authentication (MFA).
3. Protect access keys and never commit credentials to Git.
4. Use IAM roles where appropriate instead of long-term access keys.
5. Monitor activities and resources using AWS CloudTrail and CloudWatch.

## 6. Practical Learning

AWS services are essential for building, deploying, monitoring, securing, and managing cloud infrastructure in modern DevOps environments.

## 7. Practical AWS CLI Examples

### Check AWS CLI version
aws --version

### Verify AWS account identity
aws sts get-caller-identity

### List S3 buckets
aws s3 ls

### List EC2 instances
aws ec2 describe-instances

### List available AWS regions
aws ec2 describe-regions --output table

### List IAM users
aws iam list-users

## 8. AWS Infrastructure Management

Cloud engineers use AWS CLI commands to automate infrastructure management, inspect cloud resources, retrieve account information, and integrate AWS services into DevOps workflows.
