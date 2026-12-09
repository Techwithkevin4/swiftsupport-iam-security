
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
- Security improvements are proposed and have not yet
  been deployed or tested.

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

This project applies the following AWS security principles:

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
| Developer updates an approved Lambda function | Allowed |
| Developer modifies IAM policies | Denied |
| DevOps manages approved infrastructure | Allowed |
| SecurityTeam reviews CloudTrail activity | Allowed |
| SecurityTeam manages AWS WAF | Allowed |
| Data scientist reads approved DynamoDB records | Allowed |
| Data scientist deletes DynamoDB records | Denied |
| Product manager views CloudWatch dashboards | Allowed |
| Product manager views cost information | Allowed |
| Product manager deletes Lambda functions | Denied |

These are expected results. Actual testing results
will be documented during implementation.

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

The remaining directories are reserved for future
implementation and testing activities.

## Project Documentation

- [Security Assessment](docs/security-assessment.md)
- [IAM Permission Matrix](docs/permission-matrix.md)
- [Current Architecture](architecture/current-architecture.png)
- [Proposed Secured Architecture](architecture/secured-architecture.png)

## Implementation Progress

### Phase 1 – Project Setup and Documentation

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
- [ ] Commit and push project documentation to GitHub

### Remaining Implementation

- [ ] Root account security verification
- [ ] AWS Organizations and governance review
- [ ] IAM groups and custom policies
- [ ] IAM users and authentication
- [ ] IAM permission boundaries
- [ ] IAM roles and trust policies
- [ ] Service-specific security configurations
- [ ] Security monitoring and auditing
- [ ] IAM permission testing
- [ ] Terraform automation
- [ ] Final security validation
- [ ] Resource cleanup and cost verification

## Training Environment

| Configuration | Details |
|---|---|
| Project Type | Hands-on cloud engineering training |
| Environment | Personal AWS training account |
| AWS Region | us-east-2 (Ohio) |
| Infrastructure as Code | Terraform |
| Development Environment | Visual Studio Code |
| Operating System | Windows |
| Terminal | PowerShell |
| Version Control | GitHub |
| Simulated Employees | 12 |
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

## Project Status

**In Progress – Phase 1: Project Setup and Documentation**

The initial project documentation and architecture
design have been prepared.

IAM configurations, security controls, infrastructure
automation, and permission testing will be completed
during subsequent implementation phases.

## Disclaimer

SwiftSupport is a fictional business scenario created
for educational and professional development purposes.

This repository does not represent a production AWS
environment or an actual customer implementation.

## Author

Elmer Hernandez

Cloud Engineering Portfolio

GitHub: https://github.com/Techwithkevin4