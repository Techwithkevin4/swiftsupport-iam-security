# SwiftSupport Security Assessment

## Project Overview

SwiftSupport is a simulated technology startup that
operates an AI-powered customer support ticket system
on AWS.

This project is conducted for hands-on cloud engineering
training and does not involve production infrastructure
or actual customer data.

## Current Infrastructure

- Amazon CloudFront
- Amazon S3
- AWS WAF
- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- Amazon Bedrock
- Amazon CloudWatch
- AWS IAM

## Identified Security Vulnerabilities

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
| Missing permission boundaries | Privilege escalation | High |

## Proposed Security Improvements

- Replace shared credentials with individual identities.
- Create five IAM groups for 12 simulated employees.
- Apply least-privilege IAM policies.
- Configure multi-factor authentication.
- Establish permission boundaries.
- Secure Lambda execution roles.
- Implement CloudFront Origin Access Control.
- Restrict DynamoDB table access.
- Improve API Gateway authorization.
- Establish security monitoring and auditing.
- Validate permissions using IAM Policy Simulator.
- Automate IAM configurations using Terraform.

## Training Environment

- AWS Region: us-east-2 (Ohio)
- Environment: Personal AWS training account
- Infrastructure as Code: Terraform
- Version Control: GitHub
- Development Environment: Visual Studio Code
- Terminal: Windows PowerShell
- AWS Cost Target: $0.00

## Expected Business Outcomes

- Reduced risk of unauthorized access.
- Improved individual accountability.
- Separation of employee responsibilities.
- Reduced excessive IAM permissions.
- Improved security monitoring.
- Repeatable infrastructure configurations.

## Implementation Status

Security assessment completed based on the fictional
project brief. Security improvements are planned and
have not yet been deployed or tested.