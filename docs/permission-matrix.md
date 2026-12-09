# SwiftSupport IAM Permission Matrix

## Overview

This document defines the proposed role-based access
control structure for SwiftSupport's 12 simulated
employees across five IAM groups.

This configuration is designed for hands-on AWS
security training using the principle of least privilege.

## IAM Group Structure

| IAM Group | Number of Users | Responsibility |
|---|---:|---|
| Developers | 5 | Application development |
| DevOps | 2 | Infrastructure and deployment |
| SecurityTeam | 1 | Security and compliance |
| DataScientists | 2 | AI processing and data analysis |
| ProductManagers | 2 | Monitoring and cost visibility |
| Total | 12 | Five IAM groups |

## Simulated IAM Users

| Username | IAM Group |
|---|---|
| developer-01 | Developers |
| developer-02 | Developers |
| developer-03 | Developers |
| developer-04 | Developers |
| developer-05 | Developers |
| devops-01 | DevOps |
| devops-02 | DevOps |
| security-01 | SecurityTeam |
| data-scientist-01 | DataScientists |
| data-scientist-02 | DataScientists |
| product-manager-01 | ProductManagers |
| product-manager-02 | ProductManagers |

## AWS Service Permission Matrix

| AWS Service | Developers | DevOps | SecurityTeam | DataScientists | ProductManagers |
|---|---|---|---|---|---|
| IAM | Denied | Limited | Admin | Denied | Denied |
| Lambda | Develop/Deploy | Manage | Audit | AI Functions | Read |
| API Gateway | Configure | Manage | Audit | Denied | Read |
| DynamoDB | Limited | Manage | Audit | Read Only | Metadata Only |
| Bedrock | Denied | Manage | Audit | Full | Denied |
| S3 | Denied | Manage | Audit | Denied | Metadata Only |
| CloudFront | Denied | Manage | Audit | Denied | Read |
| WAF | Denied | Manage | Manage | Denied | Read |
| CloudWatch | Read Logs | Full | Logs/Alarms | Denied | Dashboards |
| CloudTrail | Denied | Limited | Audit | Denied | Denied |
| Cost Explorer | Denied | Denied | Denied | Denied | Read Only |
| AWS Budgets | Denied | Denied | Denied | Denied | Read Only |

## Permission Definitions

- Full: Full service access within approved boundaries.
- Manage: Infrastructure configuration and provisioning.
- Limited: Resource-specific permissions.
- Read Only: View data without modifying it.
- Metadata Only: View resource configuration, not data.
- Audit: Review security configurations and activity.
- Denied: No access granted.

## Security Controls

- Individual IAM identities.
- Multi-factor authentication for interactive access.
- Least-privilege IAM policies.
- Permission boundaries for applicable identities.
- Restricted IAM role delegation.
- Resource-specific permissions.
- No shared AWS credentials.
- No unnecessary long-term access keys.
- Security monitoring and auditing.

## Permission Testing Plan

| Test | Expected Result |
|---|---|
| Developer updates approved Lambda function | Allowed |
| Developer modifies IAM policies | Denied |
| DevOps provisions approved infrastructure | Allowed |
| Security specialist reviews CloudTrail | Allowed |
| Security specialist manages WAF | Allowed |
| Data scientist reads DynamoDB records | Allowed |
| Data scientist deletes DynamoDB records | Denied |
| Product manager views CloudWatch dashboards | Allowed |
| Product manager views cost information | Allowed |
| Product manager deletes Lambda functions | Denied |

## Training Environment

AWS Region: us-east-2 (Ohio)

All employee identities are simulated. No actual
employee credentials or customer data will be used.

Permission testing will use IAM Policy Simulator
where possible to minimize AWS costs.

## Production Recommendation

AWS IAM Identity Center and temporary credentials
are recommended for production workforce access.

IAM users and groups are used in this training
project to demonstrate IAM fundamentals.

## Implementation Status

Permission matrix designed.

IAM users, groups, roles, policies, and permission
boundaries have not yet been deployed or tested.

This matrix represents intended access rather
than verified effective permissions.