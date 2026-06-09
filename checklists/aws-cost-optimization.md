# AWS Cost Optimization Checklist

Use this checklist for read-only AWS cost reviews before proposing cleanup or rightsizing work.

## Safety Rules

- [ ] Do not delete resources without owner approval.
- [ ] Confirm dependency before cleanup.
- [ ] Capture current state before changes.
- [ ] Prefer lifecycle policies over manual deletion.
- [ ] Keep rollback and restore impact visible.

## Compute

- [ ] Idle EC2 instances reviewed.
- [ ] Instance families reviewed for rightsizing.
- [ ] ECS task CPU/memory allocation reviewed.
- [ ] Autoscaling policies reviewed.
- [ ] Old launch templates or task definitions reviewed.

## Storage

- [ ] Unattached EBS volumes reviewed.
- [ ] Old snapshots reviewed.
- [ ] AMI retention reviewed.
- [ ] S3 lifecycle policies reviewed.
- [ ] S3 storage classes reviewed.
- [ ] ECR lifecycle policies reviewed.

## Database

- [ ] RDS CPU, memory, connections, and storage trends reviewed.
- [ ] RDS instance class reviewed.
- [ ] Multi-AZ and backup retention reviewed for business need.
- [ ] Read replicas reviewed.
- [ ] Old snapshots reviewed.

## Networking

- [ ] NAT Gateway spend reviewed.
- [ ] Idle Elastic IPs reviewed.
- [ ] Data transfer patterns reviewed.
- [ ] Unused load balancers reviewed.
- [ ] VPC endpoints reviewed where they reduce cost and improve control.

## Observability

- [ ] CloudWatch log retention reviewed.
- [ ] High-volume log groups reviewed.
- [ ] Custom metric volume reviewed.
- [ ] Dashboard and alarm sprawl reviewed.

## Reporting

For every recommendation, include:

- Resource category
- Current cost driver
- Proposed action
- Expected impact
- Risk
- Owner
- Rollback or restore note
