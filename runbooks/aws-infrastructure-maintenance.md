# AWS Infrastructure Maintenance Runbook

This runbook describes a generic operating model for maintaining AWS infrastructure across production and non-production environments. It is designed for small platform/security teams where one owner may be responsible for infrastructure reliability, security controls, observability, access, cost, and audit readiness.

## Scope

Use this runbook for AWS environments running common services such as:

- Compute: EC2, ECS Fargate, Lambda
- Networking: VPC, subnets, security groups, ALB/NLB, Route 53
- Data: RDS, S3, Kinesis, SQS
- Security: IAM, Secrets Manager, KMS, WAF, GuardDuty
- Operations: CloudWatch, SNS, log aggregation, dashboards, alert routing
- Delivery: GitHub Actions, CodeBuild, CodeDeploy, container registry

All names in this runbook are placeholders.

## Ownership Model

Every production AWS environment should have clear owners for:

- Infrastructure changes
- Security reviews
- IAM and access lifecycle
- Incident response
- Backup and recovery validation
- CI/CD deployment safety
- Cost review
- Audit evidence

Recommended owner fields:

- Primary owner:
- Backup owner:
- Escalation channel:
- Business/service owner:
- Review cadence:

## Daily Operational Checks

Review high-signal operational indicators:

- Critical alarms in ALARM state
- Load balancer 5xx and target health
- ECS service desired/running count
- Container restart or exit patterns
- RDS CPU, connections, storage, replication, and backups
- Queue depth and dead-letter queue count
- Failed deployments
- Security findings requiring immediate triage
- Cost anomalies or unexpected spend spikes

Record only exceptions. Avoid creating noisy daily reports when nothing changed.

## Weekly Infrastructure Review

Review:

- Recent production changes
- Open security findings
- IAM changes and access exceptions
- Backup completion and restore-test status
- Certificate and domain expiry
- WAF or ingress anomalies
- Deployment failures and rollback events
- Log ingestion gaps
- Cost movement by service
- Open runbook/documentation gaps

## Monthly Security Review

Review:

- IAM credential report
- Privileged roles and policies
- Access keys older than policy threshold
- Stale users, roles, and service accounts
- Public S3 exposure
- Public security group ingress
- Unused load balancers, volumes, snapshots, and IPs
- Secrets rotation status
- Vulnerability scan status
- Audit evidence completeness

## Change Management

Before production infrastructure changes:

- Define the exact change.
- Identify affected services.
- Confirm blast radius.
- Confirm rollback path.
- Capture pre-change state.
- Confirm monitoring and alerts.
- Schedule the change window if needed.
- Notify owners.

After the change:

- Validate service health.
- Validate logs and alarms.
- Validate external or internal caller paths.
- Confirm no queue or DLQ buildup.
- Record outcome and follow-ups.

## Backup And Recovery

Maintain:

- Backup coverage by data store
- Retention policy
- Restore-test cadence
- RTO/RPO targets
- Cross-region or cross-account strategy where needed
- Secrets and configuration recovery process
- DNS or traffic failover notes

Backups are not reliable until restore has been tested.

## Observability Standards

Each production service should have:

- Health check
- Error-rate metric
- Latency signal
- Resource utilization signal
- Deployment marker or release reference
- Log search path
- Alert owner
- Runbook link
- Escalation path

## Cost Review

Review cost with operational context:

- Unattached EBS volumes
- Old snapshots and AMIs
- Idle Elastic IPs
- NAT Gateway spend
- Overprovisioned RDS
- S3 storage class and lifecycle
- ECR image retention
- CloudWatch log retention
- Data transfer patterns

Do not delete resources only because they look old. Confirm owner, dependency, and rollback impact first.
