# SwiftSupport IAM Permission Matrix

## Overview

This document records the role-based access control design and implemented IAM permissions for the SwiftSupport AWS training project. The fictional business has 12 employees; the lab configured five training identities, one per group. No production data or employee credentials are involved.

## IAM Group Structure

| Group | Proposed users | Configured users | Responsibility |
|---|---:|---:|---|
| Developers | 5 | 1 | Application development |
| DevOps | 2 | 1 | Development deployments |
| SecurityTeam | 1 | 1 | Security auditing |
| DataScientists | 2 | 1 | AI processing and data analysis |
| ProductManagers | 2 | 1 | Monitoring and cost visibility |
| **Total** | **12** | **5** | **Five groups** |

## Implemented IAM Users and Policies

| Username | Group | Customer-managed policy |
|---|---|---|
| developer-01 | Developers | SwiftSupport-Developers-Policy |
| devops-01 | DevOps | SwiftSupport-DevOps-Policy |
| security-01 | SecurityTeam | SwiftSupport-SecurityTeam-Policy |
| datascientist-01 | DataScientists | SwiftSupport-DataScientists-Policy |
| productmanager-01 | ProductManagers | SwiftSupport-ProductManagers-Policy |

Each training user inherits one customer-managed policy through its group. No directly attached policies or permissions boundaries were observed for these users during the final review.

## Implemented AWS Service Permission Matrix

The matrix summarizes grants in the reviewed group policies, not verified effective authorization. A dash means no grant identified in that group policy (implicit deny absent another applicable grant). Read and audit labels represent selected actions, not unrestricted service access.

| AWS service | Developers | DevOps | SecurityTeam | DataScientists | ProductManagers |
|---|---|---|---|---|---|
| IAM | — | — | Audit and reports | — | — |
| Lambda | Code/configuration read | Code update, publish, read | — | AI function read/invoke | List functions |
| API Gateway | — | — | — | — | Management GET |
| DynamoDB | — | — | — | Scoped data read | List/describe |
| Bedrock | — | — | — | Model discovery/invoke | — |
| S3 | Development list/read/write | Development list/read/write | — | — | Bucket metadata |
| CloudFront | — | — | — | — | List/get distributions |
| WAF V2 | — | — | — | — | List web ACLs |
| CloudWatch | — | Metrics/alarms read | Audit/read | — | Dashboards/metrics/alarms read |
| CloudWatch Logs | Development log read | Development log read | Audit/read | — | — |
| CloudTrail | — | — | Audit/read | — | — |
| IAM Access Analyzer | — | — | Audit/read | — | — |
| GuardDuty | — | — | Audit/read | — | — |
| Security Hub | — | — | Audit/read | — | — |
| Cost Explorer | — | — | — | — | Selected read actions |
| AWS Budgets | — | — | — | — | Selected read actions |

## Group Policy Details

### Developers

- Lambda: GetFunction and GetFunctionConfiguration on swiftsupport-dev-* functions in Ohio.
- S3: ListBucket, GetObject and PutObject on swiftsupport-dev-* buckets/objects, restricted by resource account.
- CloudWatch Logs: GetLogEvents and FilterLogEvents for development Lambda logs.
- No Lambda code deployment grant. PutObject can overwrite existing objects; restrict prefixes and protect artifacts where needed.

### DevOps

- Lambda: GetFunction, GetFunctionConfiguration, UpdateFunctionCode, PublishVersion and ListVersionsByFunction on development functions in Ohio.
- S3: ListBucket, GetBucketLocation, GetObject and PutObject on development buckets/objects with resource-account restrictions.
- CloudWatch: GetMetricData, ListMetrics and DescribeAlarms in Ohio.
- CloudWatch Logs: DescribeLogStreams, FilterLogEvents and GetLogEvents on development log resources in Ohio.
- Deployment permissions are not unrestricted infrastructure administration. Updated code can exercise the existing execution role; require deployment approvals.

### SecurityTeam

- Selected IAM Get/List and audit report generation actions, including GenerateCredentialReport and GenerateServiceLastAccessedDetails.
- Selected read actions for CloudTrail, CloudWatch, CloudWatch Logs, GuardDuty, Security Hub and IAM Access Analyzer, with regional restrictions on regional services.
- No IAM administrator or WAF management grant identified. Review broad audit visibility and sensitive log access.

### DataScientists

- Bedrock: ListFoundationModels, GetFoundationModel, InvokeModel and InvokeModelWithResponseStream in Ohio; invocation scoped to foundation-model resources.
- DynamoDB: GetItem, BatchGetItem, Query, Scan and DescribeTable on swiftsupport-* tables/indexes in Ohio, subject to action/resource compatibility.
- Lambda: GetFunction, GetFunctionConfiguration and InvokeFunction on swiftsupport-ai-* functions in Ohio.
- No DynamoDB write/delete grant. Invocation may have indirect side effects; restrict approved model IDs and remove unnecessary Scan access.

### ProductManagers

- Selected CloudWatch dashboard, metric and alarm read actions in Ohio.
- Selected Cost Explorer and Budgets read actions.
- Lambda ListFunctions, DynamoDB ListTables/DescribeTable, API Gateway GET and WAF V2 ListWebACLs in Ohio.
- S3 ListAllMyBuckets/GetBucketLocation and CloudFront ListDistributions/GetDistribution.
- No explicit infrastructure modification grant identified. Review account-wide metadata visibility and scope API Gateway GET where supported.

## Service Role Permission Matrix

| Role | Trusted principal | Inline policy | Permission scope |
|---|---|---|---|
| SwiftSupport-EC2-Role | ec2.amazonaws.com | SwiftSupport-EC2-RolePolicy | Development S3 list/read |
| SwiftSupport-Lambda-Role | lambda.amazonaws.com | SwiftSupport-Lambda-RolePolicy | SwiftSupport log writes and DynamoDB item operations |
| SwiftSupport-Bedrock-Role | bedrock.amazonaws.com | SwiftSupport-Bedrock-RolePolicy | Ohio foundation model invocation |

### EC2 role

- S3 ListBucket, GetBucketLocation and GetObject on swiftsupport-dev-* resources with resource-account restrictions.
- No S3 write/delete grant. S3 access is not explicitly region-restricted.
- Instance profile configured; no EC2 workload deployment established by role creation.

### Lambda role

- CloudWatch Logs CreateLogGroup, CreateLogStream and PutLogEvents on SwiftSupport Lambda log resources in Ohio.
- DynamoDB GetItem, PutItem, UpdateItem, Query and DescribeTable on swiftsupport-* tables in Ohio; Query on matching indexes.
- No DeleteItem grant; PutItem and UpdateItem can still modify existing data.

### Bedrock role

- bedrock:InvokeModel on arn:aws:bedrock:us-east-2::foundation-model/*.
- aws:RequestedRegion must equal us-east-2.
- Trust policy restricts aws:SourceAccount to the training account and aws:SourceArn to matching Bedrock agent ARNs in Ohio.
- No streaming invocation grant in this role policy. Restrict model IDs and agent IDs further for production.

All three trust policies allow sts:AssumeRole for their respective service principal. Runtime assumption and account-wide iam:PassRole restrictions were not verified.

## Security Controls and Review Results

| Control | Observed status |
|---|---|
| Individual training identities | 5 configured |
| Job-based groups | 5 configured |
| Customer-managed group policies | 5 configured and statically reviewed |
| Service roles and inline policies | 3 configured and statically reviewed |
| Enabled console passwords | 0 of 5 |
| Active access keys | 0 of 5 |
| MFA | 0 of 5; not implemented |
| Permissions boundaries | 0 of 5; not implemented |
| External access analyzer | 0 active public and 0 active cross-account findings at review |
| CloudTrail | Management event history reviewed in Ohio and Northern Virginia |

Analyzer findings are point-in-time results for supported resources, not a guarantee of account security.

## Access Advisor Results

| Group | Services reported |
|---|---:|
| Developers | 3 |
| DevOps | 4 |
| SecurityTeam | 7 |
| DataScientists | 3 |
| ProductManagers | 9 |

No access was reported during the displayed tracking period. Service counts do not establish unrestricted access or successful runtime authorization.

## Permission Testing Matrix

Expected results below are based on static review of the identified policies. Allowed assumes matching resources, regions, conditions and no overriding denial. Implicit deny means no grant identified in the reviewed policy. All runtime results remain unverified.

| Test scenario | Expected policy result | Runtime result |
|---|---|---|
| Developer reads approved development Lambda configuration | Allowed | Not verified |
| Developer updates development Lambda code | Implicit deny | Not verified |
| Developer modifies IAM policies | Implicit deny | Not verified |
| Developer writes approved development S3 object | Allowed | Not verified |
| DevOps updates approved development Lambda code | Allowed | Not verified |
| DevOps publishes approved development Lambda version | Allowed | Not verified |
| DevOps updates nonmatching production Lambda function | Implicit deny | Not verified |
| SecurityTeam reviews CloudTrail in Ohio | Allowed | Not verified |
| SecurityTeam manages WAF | Implicit deny | Not verified |
| SecurityTeam attaches IAM policies | Implicit deny | Not verified |
| DataScientists reads approved DynamoDB records | Allowed | Not verified |
| DataScientists deletes DynamoDB records | Implicit deny | Not verified |
| DataScientists invokes matching Ohio foundation model | Allowed | Not verified |
| DataScientists invokes foundation model outside Ohio | Implicit deny | Not verified |
| ProductManagers reads CloudWatch dashboards in Ohio | Allowed | Not verified |
| ProductManagers views approved cost information | Allowed | Not verified |
| ProductManagers deletes Lambda functions | Implicit deny | Not verified |
| EC2 role reads matching development S3 object | Allowed | Not verified |
| EC2 role writes S3 object | Implicit deny | Not verified |
| Lambda role updates matching DynamoDB item | Allowed | Not verified |
| Lambda role deletes DynamoDB item | Implicit deny | Not verified |
| Bedrock role invokes matching Ohio foundation model | Allowed | Not verified |
| Bedrock role invokes foundation model outside Ohio | Implicit deny | Not verified |

IAM Policy Simulator was attempted, but a complete successful allow/deny test matrix was not established. Effective authorization may depend on resource policies, SCPs, session policies, permissions boundaries and other applicable controls. Service availability and resource existence are separate from IAM authorization.

## Production Recommendations

- Use IAM Identity Center or federation with temporary credentials and MFA for workforce access.
- Apply permissions boundaries where delegated administration requires them.
- Restrict wildcard resources to approved resources where supported.
- Review iam:PassRole, deployment approvals and execution-role privilege exposure.
- Restrict S3 object prefixes, DynamoDB tables and Bedrock model/agent IDs.
- Validate allowed and denied actions before production deployment.
- Establish centralized audit retention and monitoring.
- Implement repeatable IAM configurations using Infrastructure as Code.

## Training Environment

- AWS region: us-east-2 (Ohio); IAM is global.
- Environment: Personal AWS training account.
- Terraform: Planned; deployment not verified.
- AWS cost target: $0.00; final charges not verified.

## Implementation Status

**IAM configuration and final static security review complete within the training scope; documentation and closeout in progress.**

- [x] Configure five training users and groups.
- [x] Configure and review five group policies.
- [x] Configure and review three service roles and inline policies.
- [x] Review credential status, Access Advisor, external access findings and CloudTrail history.
- [ ] Save and synchronize final documentation with GitHub.
- [ ] Remove SwiftSupport training resources and verify billing.

MFA, permissions boundaries, full runtime authorization testing and Terraform automation remain deferred controls. This matrix is not a production security certification or an exhaustive action-level policy export.

## Related Documentation

- [Project README](../README.md)
- [Security Assessment](security-assessment.md)

## Author

Elmer Hernandez — Cloud Engineering Portfolio
