# SwiftSupport – AWS IAM Security and Governance

## Project Overview

SwiftSupport is a simulated technology startup operating
an AI-powered customer support ticket management system
on AWS.

The purpose of this project is to improve cloud security
by replacing shared AWS credentials with individual
identities, implementing least-privilege permissions,
and securing service-to-service communication.

This project is conducted strictly for hands-on cloud
engineering training. No production infrastructure
or actual customer data is involved.

## Business Problem

The simulated environment has 12 employees sharing
AWS credentials, limited access controls, overly
permissive service roles, and insufficient security
monitoring.

These conditions increase the risk of unauthorized
access, data exposure, privilege escalation, and
limited individual accountability.

## Project Objectives

- Replace shared AWS credentials with individual identities.
- Implement role-based access control (RBAC).
- Create five IAM groups for 12 simulated employees.
- Apply least-privilege IAM policies.
- Configure multi-factor authentication (MFA).
- Establish IAM permission boundaries.
- Secure service-to-service authentication.
- Improve security monitoring and auditing.
- Validate authorized and unauthorized access.
- Automate IAM configurations using Terraform.
- Maintain a cost-conscious AWS training environment.

## Current Architecture

The following diagram represents the fictional
SwiftSupport environment before security improvements.

![Current Architecture](architecture/current-architecture.png)

### Identified Security Weaknesses

- Shared AWS credentials across 12 employees.
- Limited role-based access controls.
- Excessive IAM permissions.
- Overly permissive service execution roles.
- Insufficient security monitoring and auditing.
- Missing permission boundaries.
- Increased risk of unauthorized resource access.

## Proposed Secured Architecture

The following diagram represents the proposed
SwiftSupport security improvements.

![Secured Architecture](architecture/secured-architecture.png)

### Proposed Security Improvements

- Individual IAM identities for simulated employees.
- Five IAM groups based on job responsibilities.
- Multi-factor authentication for interactive access.
- Least-privilege IAM policies.
- IAM permission boundaries.
- Restricted service execution roles.
- AWS CloudTrail activity auditing.
- Amazon CloudWatch monitoring.
- IAM Access Analyzer permission analysis.
- Infrastructure automation using Terraform.

## Architecture Design Notes

These diagrams represent a simulated training environment
and are conceptual rather than deployment-ready designs.

- AWS WAF is associated with Amazon CloudFront and is
  not a separate network hop.
- Amazon S3 serves as a CloudFront origin for static assets.
- CloudFront can route API requests to Amazon API Gateway
  using a separate origin and cache behavior.
- AWS Lambda provides serverless application processing.
- Amazon DynamoDB stores customer support ticket data.
- Amazon Bedrock provides AI-powered processing.
- Amazon CloudWatch provides application monitoring.
- The current architecture diagram omits CloudWatch.
- Amazon EC2 and Amazon RDS are not required for this project.
- The application diagrams remain conceptual. The IAM controls implemented in the lab are documented below.

## AWS Services

| AWS Service | Purpose |
|---|---|
| AWS IAM | Identity and access management |
| AWS Organizations | Account governance |
| Amazon S3 | Static website and asset storage |
| Amazon CloudFront | Content delivery |
| AWS WAF | Web application protection |
| Amazon API Gateway | API request handling |
| AWS Lambda | Serverless application processing |
| Amazon DynamoDB | Customer support ticket storage |
| Amazon Bedrock | AI-powered processing |
| Amazon CloudWatch | Monitoring, logging, and alerting |
| AWS CloudTrail | AWS activity auditing |
| IAM Access Analyzer | Permission and access analysis |
| AWS Budgets | Cost monitoring |
| AWS Cost Explorer | Cost visibility and analysis |

These services represent the conceptual architecture
and planned security controls. Not all services will
be deployed during this training project.

## IAM Team Structure

| IAM Group | Number of Users | Responsibility |
|---|---:|---|
| Developers | 5 | Application development |
| DevOps | 2 | Infrastructure and deployment |
| SecurityTeam | 1 | Security administration and compliance |
| DataScientists | 2 | AI processing and data analysis |
| ProductManagers | 2 | Monitoring and cost visibility |
| **Total** | **12** | **Five IAM groups** |

## Security Principles

This project is designed around the following AWS security principles:

- Principle of least privilege.
- Separation of duties.
- Individual accountability.
- Role-based access control.
- Defense in depth.
- Restricted service-to-service permissions.
- Secure authentication.
- Continuous monitoring and auditing.
- Infrastructure as Code.

## Permission Testing Strategy

IAM permissions will be validated using AWS IAM Policy
Simulator where possible to minimize AWS costs.

Testing will include both authorized and unauthorized
actions.

| Test Scenario | Expected Result |
|---|---|
| Developer updates an approved Lambda function | Implicitly denied by reviewed group policy |
| DevOps updates an approved development Lambda function | Allowed by reviewed group policy |
| Developer modifies IAM policies | Denied |
| DevOps publishes a development Lambda version | Allowed by reviewed group policy |
| SecurityTeam reviews CloudTrail activity | Allowed |
| SecurityTeam manages AWS WAF | Implicitly denied by reviewed group policy |
| Data scientist reads approved DynamoDB records | Allowed |
| Data scientist deletes DynamoDB records | Denied |
| Product manager views CloudWatch dashboards | Allowed |
| Product manager views cost information | Allowed |
| Product manager deletes Lambda functions | Denied |

These are expected results based on the reviewed group policies, not verified runtime test outcomes. Effective authorization may also depend on other applicable policies and controls.

## Tools and Technologies

- AWS Management Console
- AWS Command Line Interface (CLI)
- Terraform
- AWS CloudFormation
- AWS Cloud Development Kit (CDK)
- Visual Studio Code
- Windows PowerShell
- Git
- GitHub
- JSON
- Markdown

Terraform is the planned primary Infrastructure as Code
tool. CloudFormation and CDK are reserved for optional
training exercises.

## Project Structure

```text
swiftsupport-iam-security/
│
├── architecture/
│   ├── current-architecture.png
│   └── secured-architecture.png
│
├── cdk/
├── cloudformation/
│
├── docs/
│   ├── permission-matrix.md
│   └── security-assessment.md
│
├── policies/
├── screenshots/
├── scripts/
├── terraform/
├── tests/
│
├── .gitignore
└── README.md
```

Directories support implementation and testing activities; their presence does not establish that automation or tests were completed.

Empty directories are maintained locally and will
appear in GitHub when tracked files are added.

## Project Documentation

- [Security Assessment](docs/security-assessment.md)
- [IAM Permission Matrix](docs/permission-matrix.md)
- [Current Architecture](architecture/current-architecture.png)
- [Proposed Secured Architecture](architecture/secured-architecture.png)

## Implementation Progress

### Phase 1 – Project Setup and Documentation

**Status: Complete**

- [x] Create GitHub repository
- [x] Clone repository to local computer
- [x] Configure Visual Studio Code
- [x] Create project folder structure
- [x] Verify AWS CLI, Terraform, and Git
- [x] Verify AWS authentication
- [x] Create security assessment
- [x] Create IAM permission matrix
- [x] Create current architecture diagram
- [x] Create proposed secured architecture diagram
- [x] Review architecture diagrams and document limitations
- [x] Update README.md
- [x] Commit and push project documentation to GitHub

### Phase 1 – Implementation Results

| Deliverable | Result |
|---|---|
| GitHub repository | Created |
| Local development environment | Configured |
| Project directories | 9 created locally |
| AWS authentication | Verified |
| Architecture diagrams | 2 completed |
| Security documentation | 2 documents completed |
| Simulated employees | 12 documented |
| Planned IAM groups | 5 documented |
| Files committed | 5 |
| Lines added in Phase 1 commit | 541 |
| GitHub commit | 15391b6 |
| GitHub synchronization | Successful |
| AWS infrastructure deployed during Phase 1 | 0 |
| Expected AWS cost for Phase 1 activities | $0.00 |

Phase 1 established the project foundation, documented
the simulated security risks, defined the proposed
access control structure, and prepared the architecture
for subsequent IAM implementation.

No IAM users, groups, policies, or application
infrastructure were deployed during Phase 1.

### Subsequent implementation – IAM configuration and validation

The following results reflect the training implementation rather than the proposed 12-employee rollout. Account-wide governance checklist completion has not been independently verified.

## Implemented IAM Architecture

Five training users were assigned to five job-based groups, each with a dedicated customer-managed policy. Three separate service roles were configured with inline policies and service-specific trust relationships.

| IAM user | Group | Customer-managed policy |
|---|---|---|
| developer-01 | Developers | SwiftSupport-Developers-Policy |
| devops-01 | DevOps | SwiftSupport-DevOps-Policy |
| security-01 | SecurityTeam | SwiftSupport-SecurityTeam-Policy |
| datascientist-01 | DataScientists | SwiftSupport-DataScientists-Policy |
| productmanager-01 | ProductManagers | SwiftSupport-ProductManagers-Policy |

### Service roles

| Role | Trusted service principal | Inline policy |
|---|---|---|
| SwiftSupport-EC2-Role | ec2.amazonaws.com | SwiftSupport-EC2-RolePolicy |
| SwiftSupport-Lambda-Role | lambda.amazonaws.com | SwiftSupport-Lambda-RolePolicy |
| SwiftSupport-Bedrock-Role | bedrock.amazonaws.com | SwiftSupport-Bedrock-RolePolicy |

All three trust policies allow `sts:AssumeRole` for the respective service. The Bedrock trust policy additionally restricts the source account and matches Bedrock agent ARNs in `us-east-2`. The EC2 role has an instance profile. Creating a role does not launch an EC2 instance, Lambda function, or Bedrock agent. EC2 is included only as an IAM training exercise, not as part of the proposed application.

### Access Advisor review

| Group | Allowed services reported | Services |
|---|---:|---|
| Developers | 3 | Lambda, CloudWatch Logs, S3 |
| DevOps | 4 | CloudWatch, Lambda, CloudWatch Logs, S3 |
| SecurityTeam | 7 | IAM Access Analyzer, CloudTrail, CloudWatch, GuardDuty, IAM, CloudWatch Logs, Security Hub |
| DataScientists | 3 | Bedrock, DynamoDB, Lambda |
| ProductManagers | 9 | API Gateway management, Budgets, Cost Explorer, CloudFront, CloudWatch, DynamoDB, Lambda, S3, WAF V2 |

Access Advisor reported no access during the tracking period for the reviewed services. These counts describe service-level permissions, not unrestricted access to every action. They do not establish least privilege or successful workload execution.

## Security Monitoring and Audit Results

| Control | Observed result |
|---|---|
| External access analyzer | SwiftSupport-External-Analyzer |
| Region | us-east-2 (Ohio) |
| Zone of trust | Current account |
| Active public access findings | 0 |
| Active cross-account access findings | 0 |
| Training users reviewed in credential report | 5 |
| Users with console passwords enabled | 0 |
| Users with active access keys | 0 |
| Users with active signing certificates | 0 |
| Users with MFA enabled | 0 |
| IAM groups reviewed in Access Advisor | 5 |
| Training users with permissions boundaries | 0 of 5 |
| Customer-managed group policies reviewed | 5 of 5 |
| Service role trust and inline policies reviewed | 3 of 3 |
| CloudTrail Event history regions reviewed | 2 |

The external analyzer results are a point-in-time assessment of supported resources, not proof that all permissions are secure. The credential report shows that the five training identities had no active passwords or access keys. MFA was not configured; it remains a requirement before enabling interactive access. CloudTrail built-in Event history was reviewed in Ohio and Northern Virginia. Comprehensive logging, long-term retention and CloudWatch alerting deployment are not established by these results.

## Final Security Review

All five planned review steps were completed as a configuration and audit assessment, not a production security certification.

| Review | Result |
|---|---|
| MFA | Five training users reviewed; none configured with MFA or active console passwords |
| Permissions boundaries | Five users reviewed; no boundaries configured |
| Least privilege | Five group policies statically reviewed |
| CloudTrail auditing | Management event history reviewed in two regions |
| Service roles | Three trust policies and three inline permission policies reviewed |

### Group policy review

| Group | Reviewed permissions | Remaining recommendations |
|---|---|---|
| Developers | Read development Lambda code/configuration, read/write development S3 objects, read application logs | Restrict object prefixes and confirm code access requirements |
| DevOps | Update development Lambda code, publish versions, manage S3 artifacts, read metrics and logs | Require deployment approvals; review execution-role privilege exposure |
| SecurityTeam | IAM audit/report generation, regional security monitoring and Access Analyzer reads | Scope sensitive logs and account-wide audit access where practical |
| DataScientists | Ohio Bedrock discovery/invocation, SwiftSupport DynamoDB reads and AI Lambda invocation | Restrict approved models, remove unnecessary Scan access and review invocation side effects |
| ProductManagers | Monitoring, cost and infrastructure visibility without explicit infrastructure modification permissions | Narrow account-wide visibility and API Gateway GET access where supported |

### Service role permission review

| Role | Reviewed permissions | Remaining recommendations |
|---|---|---|
| EC2 | List and read development S3 buckets and objects owned by the account | Narrow bucket names and object prefixes |
| Lambda | Write SwiftSupport CloudWatch logs; read, put, update and query SwiftSupport DynamoDB items; query indexes | Scope to individual functions and tables; protect against unintended overwrites |
| Bedrock | Invoke foundation models in Ohio only | Restrict approved model IDs and agent trust to a specific agent |

All three roles use service-specific trust principals. Bedrock also uses source account and source ARN conditions. Restricting which identities can pass these roles with `iam:PassRole` remains a production recommendation; account-wide PassRole access was not verified.

### CloudTrail audit evidence

| Region | Observed events | Date |
|---|---|---|
| Ohio (us-east-2) | CreateAnalyzer | December 11, 2026 |
| Ohio (us-east-2) | ConsoleLogin, CheckMfa | December 12 and 14, 2026 |
| Northern Virginia (us-east-1) | CreateRole and PutRolePolicy for Bedrock and Lambda; CreateInstanceProfile for EC2 | December 12, 2026 |

CloudTrail Event history provides 90 days of management events without requiring a new trail. The review confirmed event records were present, not the success of every individual API call. No new trail or CloudTrail Lake data store was required for this review. Global IAM event records in Northern Virginia do not imply regional application infrastructure was deployed there.

## Permission Validation and Limitations

Policy configurations, service trust relationships, credential reports and Access Advisor results were reviewed. IAM Policy Simulator was attempted, but a complete successful allow/deny test matrix has not been established. Temporary DynamoDB resources were used during training; their final cleanup must be verified. No production authorization or workload execution claims are made.

## Phase 6 – Documentation and Final Review

- [x] Document IAM users and groups.
- [x] Document IAM policies and permissions.
- [x] Document service roles and trust relationships.
- [x] Document monitoring and security audit results.
- [x] Save architecture diagrams.
- [x] Complete final five-step security review.
- [ ] Save, review, commit and push final documentation.
- [ ] Remove SwiftSupport training resources.
- [ ] Verify remaining resources and billing.

### Deferred production controls and outstanding verification

- [ ] Confirm account-wide governance review results.
- [ ] Implement permission boundaries if required for production.
- [ ] Configure MFA before enabling interactive access.
- [ ] Complete authorized and unauthorized runtime permission testing if pursued.
- [ ] Implement and validate Terraform automation if pursued.
- [ ] Verify temporary resource cleanup and final billing activity.

## Training Environment

| Configuration | Details |
|---|---|
| Project Type | Hands-on cloud engineering training |
| Environment | Personal AWS training account |
| AWS Region | us-east-2 (Ohio) |
| Infrastructure as Code | Terraform (planned; deployment not verified) |
| Development Environment | Visual Studio Code |
| Operating System | Windows |
| Terminal | PowerShell |
| Version Control | GitHub |
| Simulated Employees | 12 proposed; 5 training identities configured |
| Planned IAM Groups | 5 |
| AWS Cost Target | $0.00 |

AWS IAM is a global service. Regional resources, if
required, will use the Ohio region.

## Cost Management Strategy

This project is designed to minimize AWS expenses.

- Prioritize AWS IAM features without additional charges.
- Use IAM Policy Simulator for permission testing.
- Avoid unnecessary infrastructure deployments.
- Review pricing before enabling billable AWS services.
- Simulate or document billable services when appropriate.
- Monitor AWS Billing and Cost Management.
- Avoid unnecessary Amazon Bedrock model invocations.
- Avoid deploying AWS WAF solely for IAM testing.
- Remove temporary training resources after testing.
- Verify resource cleanup and review billing activity.

The target project cost is $0.00. Actual charges depend
on AWS usage and account eligibility.

## Production Security Recommendations

For a production environment, AWS IAM Identity Center,
federated identities, and temporary credentials are
recommended for workforce access.

IAM users and groups are included in this training
project to demonstrate foundational IAM concepts.

Additional production recommendations include:

- Enforce multi-factor authentication.
- Avoid long-term access keys whenever possible.
- Regularly review IAM permissions.
- Apply least-privilege access controls.
- Use dedicated service execution roles.
- Monitor and audit AWS account activity.
- Remove unused identities and permissions.
- Establish separate AWS accounts for different environments.
- Use Infrastructure as Code for repeatable configurations.

No actual employee credentials, customer information,
access keys, passwords, or other sensitive information
will be published to this repository.

## Expected Business Outcomes

- Replace one shared credential model with 12 individual
  simulated identities.
- Establish five role-based IAM groups.
- Reduce unnecessary AWS permissions.
- Improve individual accountability.
- Reduce the risk of unauthorized resource access.
- Improve security monitoring and auditing.
- Reduce the risk of privilege escalation.
- Establish repeatable IAM configurations through Terraform.
- Improve cloud security and governance practices.

These outcomes are project objectives and have not yet
been measured or validated.

## Observed Project Outcomes

- Configured five individual training identities and five job-based IAM groups.
- Configured five customer-managed group policies and three inline service-role policies.
- Established three service-specific trust relationships, including account and region restrictions for Bedrock agents.
- Reviewed credential status for five training users and service access history for five groups.
- Observed zero active public and cross-account access findings in the external analyzer.
- Documented the difference between the proposed security design and the implemented training controls.
- Completed five group policy reviews and three service-role trust and permission reviews.
- Reviewed CloudTrail management event history in two regions.
- Identified MFA, permissions boundaries, resource scoping and runtime testing as remaining security recommendations.

These are configuration and audit results, not measured reductions in production incidents, costs, or unauthorized access.

## Project Status

**Phase 6 – Final security review complete; documentation and closeout in progress**

Phase 1 was completed on December 8, 2026. IAM configuration and security audit evidence have subsequently been collected. The final security review is complete. Updated documentation must be saved and synchronized with GitHub. Final resource cleanup and billing verification remain outstanding. The cost target is $0.00; actual final charges have not been verified.

## Disclaimer

SwiftSupport is a fictional business scenario created
for educational and professional development purposes.

This repository does not represent a production AWS
environment or an actual customer implementation.

All security assessments, employee identities, and
business requirements are part of a simulated cloud
engineering training exercise.

## Author

Elmer Hernandez

Cloud Engineering Portfolio

GitHub: https://github.com/Techwithkevin4

Repository: https://github.com/Techwithkevin4/swiftsupport-iam-security