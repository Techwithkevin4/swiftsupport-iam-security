# SwiftSupport Security Assessment

## Project Overview

SwiftSupport is a simulated technology startup operating an AI-powered customer support ticket system on AWS. This project demonstrates IAM security and governance through hands-on cloud engineering training. No production infrastructure or actual customer data is involved.

## Proposed Application Infrastructure

- Amazon CloudFront, Amazon S3 and AWS WAF
- Amazon API Gateway and AWS Lambda
- Amazon DynamoDB and Amazon Bedrock
- Amazon CloudWatch and AWS IAM

The application architecture is conceptual. IAM configuration and audit activities were performed in a personal AWS training account. EC2 was included as a service-role training exercise, not as an application requirement.

## Identified Security Vulnerabilities

The following risks originate from the fictional project brief. Severity ratings are qualitative, not findings from a production vulnerability scan.

| Vulnerability | Risk | Severity |
|---|---|---|
| Shared AWS credentials | Unauthorized access and limited accountability | Critical |
| Missing role-based access | Excessive employee permissions | High |
| Overly permissive Lambda roles | Unauthorized resource access | High |
| Weak API authorization | Unauthorized API requests | High |
| Limited DynamoDB access controls | Customer data exposure | High |
| Unrestricted Bedrock access | Unauthorized AI usage | High |
| Insufficient WAF configuration | Exposure to web attacks | High |
| Limited security auditing | Difficulty investigating incidents | High |
| Missing permission boundaries | Privilege escalation risk | High |

## Implemented Security Controls

Five training identities were configured to demonstrate the proposed 12-employee access model. Each training user belongs to one job-based group and inherits its dedicated customer-managed policy.

| Training user | IAM group | Customer-managed policy |
|---|---|---|
| developer-01 | Developers | SwiftSupport-Developers-Policy |
| devops-01 | DevOps | SwiftSupport-DevOps-Policy |
| security-01 | SecurityTeam | SwiftSupport-SecurityTeam-Policy |
| datascientist-01 | DataScientists | SwiftSupport-DataScientists-Policy |
| productmanager-01 | ProductManagers | SwiftSupport-ProductManagers-Policy |

## Final Security Review

All five planned review steps were completed within the training scope.

| Review | Observed result |
|---|---|
| MFA | Five users reviewed; no MFA or enabled console passwords |
| Permissions boundaries | Five users reviewed; none configured |
| Least privilege | Five customer-managed group policies statically reviewed |
| CloudTrail auditing | Management event history reviewed in two regions |
| Service role restrictions | Three trust policies and three inline permission policies reviewed |

### Group Policy Assessment

| Group | Reviewed access | Residual risk and recommendation |
|---|---|---|
| Developers | Read development Lambda code and configuration; read/write development S3 objects; read application logs | Restrict object prefixes; confirm code access requirements and protect artifacts against overwrites |
| DevOps | Update development Lambda code, publish versions, read/write deployment artifacts, read metrics and logs | Require deployment approvals; updated code can exercise existing execution-role permissions |
| SecurityTeam | IAM auditing and report generation; regional security monitoring and Access Analyzer reads | Limit sensitive log access and account-wide visibility where practical |
| DataScientists | Ohio Bedrock model discovery and invocation; SwiftSupport DynamoDB reads; AI Lambda invocation | Restrict approved models; remove unnecessary Scan access; review invocation side effects |
| ProductManagers | Monitoring, cost and infrastructure visibility | Narrow account-wide visibility and API Gateway GET access where supported |

The policies use explicit action lists and project-specific resource restrictions where practical. Some actions retain wildcard resources. This review does not establish that every permission is necessary or that all effective permissions have been validated.

### Service Role Assessment

| Role | Trusted principal | Inline policy | Reviewed access |
|---|---|---|---|
| SwiftSupport-EC2-Role | ec2.amazonaws.com | SwiftSupport-EC2-RolePolicy | List and read account-owned development S3 buckets and objects |
| SwiftSupport-Lambda-Role | lambda.amazonaws.com | SwiftSupport-Lambda-RolePolicy | Create application log groups and streams, write logs, read/write/query SwiftSupport DynamoDB items and query indexes |
| SwiftSupport-Bedrock-Role | bedrock.amazonaws.com | SwiftSupport-Bedrock-RolePolicy | Invoke foundation models in us-east-2 |

All three trust policies permit sts:AssumeRole for their respective service principal. Bedrock additionally restricts aws:SourceAccount and aws:SourceArn to agents in the training account and Ohio region. The EC2 role has an instance profile.

Production recommendations include restricting S3 prefixes, scoping Lambda roles to individual functions and tables, approving specific Bedrock model and agent IDs, and limiting iam:PassRole. Account-wide PassRole access and runtime role assumption were not verified. DynamoDB PutItem and UpdateItem can modify existing data even without DeleteItem permission.

## Security Monitoring and Auditing

### IAM Access Analyzer

| Control | Observed result |
|---|---|
| Analyzer | SwiftSupport-External-Analyzer |
| Analyzer type | External access |
| Region | us-east-2 (Ohio) |
| Zone of trust | Current AWS account |
| Active public access findings | 0 |
| Active cross-account findings | 0 |

These are point-in-time findings for supported resources, not proof that the entire account is secure.

### IAM Credential Report

| Metric | Observed result |
|---|---:|
| Training users reviewed | 5 |
| Users with enabled console passwords | 0 |
| Users with active access keys | 0 |
| Users with active signing certificates | 0 |
| Users with MFA configured | 0 |
| Users with permissions boundaries | 0 |

The training users had no enabled console passwords or active access keys. MFA was not implemented and should be required before enabling interactive access. Permissions boundaries were reviewed but not implemented.

### IAM Access Advisor

| Group | Allowed services reported |
|---|---:|
| Developers | 3 |
| DevOps | 4 |
| SecurityTeam | 7 |
| DataScientists | 3 |
| ProductManagers | 9 |

No access was reported for the reviewed services during the displayed tracking period. This does not establish successful runtime authorization or prove permissions are unnecessary.

### CloudTrail Event History

| Region | Observed audit evidence |
|---|---|
| Ohio (us-east-2) | CreateAnalyzer, ConsoleLogin, CheckMfa |
| Northern Virginia (us-east-1) | CreateRole and PutRolePolicy for Lambda and Bedrock; CreateInstanceProfile for EC2 |

The built-in 90-day management event history was reviewed without creating a new trail or CloudTrail Lake data store. Global IAM events in Northern Virginia do not indicate application infrastructure was deployed there. Event presence was verified; individual API success details and long-term audit retention were not verified.

## Permission Validation and Limitations

IAM Policy Simulator was attempted, but a complete successful allow/deny test matrix was not established. Temporary DynamoDB resources were used during training; cleanup remains to be verified.

- Static policy review is not a substitute for effective authorization testing.
- No Bedrock model invocation was performed as part of the final review.
- GuardDuty, Security Hub and CloudWatch permissions do not establish that those services or monitoring controls were deployed.
- API Gateway authorization, CloudFront Origin Access Control and WAF configuration remain proposed application controls.
- Terraform automation was planned but deployment through Terraform was not verified.
- Account-wide governance and production security certification are outside the verified scope.

## Production Security Recommendations

- Use IAM Identity Center or federated workforce access with temporary credentials and MFA.
- Apply permissions boundaries where delegated administration requires them.
- Restrict permissions to approved resources and necessary actions.
- Review iam:PassRole and service execution-role privilege exposure.
- Require deployment approvals and protect sensitive data in application logs.
- Configure API authorization, CloudFront Origin Access Control and WAF protections.
- Establish centralized CloudTrail retention, monitoring and alerting.
- Validate authorized and unauthorized actions before production deployment.
- Implement repeatable IAM configurations using Infrastructure as Code.
- Separate development and production AWS accounts where appropriate.

## Training Environment

| Configuration | Details |
|---|---|
| AWS region | us-east-2 (Ohio) |
| Environment | Personal AWS training account |
| Infrastructure as Code | Terraform (planned; deployment not verified) |
| Version control | GitHub |
| Development environment | Visual Studio Code |
| Terminal | Windows PowerShell |
| AWS cost target | $0.00 |

## Expected Business Outcomes

- Reduced risk of unauthorized access and excessive permissions.
- Improved individual accountability and separation of duties.
- Improved security monitoring and audit visibility.
- Repeatable infrastructure configurations.

These are expected benefits, not measured production outcomes.

## Observed Project Outcomes

| Metric | Result |
|---|---:|
| Individual training identities configured | 5 |
| Job-based IAM groups configured | 5 |
| Customer-managed policies configured and reviewed | 5 |
| Service roles and inline policies configured and reviewed | 3 |
| Final security review steps completed | 5 of 5 |
| Active public access findings | 0 |
| Active cross-account findings | 0 |
| CloudTrail regions reviewed | 2 |

## Implementation Status and Closeout

**Final security review complete; documentation and closeout in progress.**

- [x] Configure training IAM users, groups and policies.
- [x] Configure service roles and trust relationships.
- [x] Review credential report and Access Advisor.
- [x] Review external access analyzer findings.
- [x] Complete final five-step security review.
- [ ] Save and synchronize final documentation with GitHub.
- [ ] Remove SwiftSupport training resources.
- [ ] Verify remaining resources and billing activity.

The $0.00 project cost is a target, not a verified final billing result. MFA, permissions boundaries, full runtime validation and Terraform automation remain deferred controls rather than completed deliverables.

## Related Documentation

- [Project README](../README.md)
- [IAM Permission Matrix](permission-matrix.md)
- [Current Architecture](../architecture/current-architecture.png)
- [Proposed Secured Architecture](../architecture/secured-architecture.png)

## Author

Elmer Hernandez — Cloud Engineering Portfolio