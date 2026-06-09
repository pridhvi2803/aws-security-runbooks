# AWS Security Runbooks

Practical, vendor-neutral runbooks and checklists for AWS infrastructure security, DevSecOps, incident response, and production operations.

These templates are intentionally generic. They are designed to help teams structure security reviews, alert triage, access checks, deployment safety, and vulnerability remediation without exposing organization-specific infrastructure details.

## Contents

- [Incident Response Runbook](runbooks/incident-response.md)
- [Vulnerability Triage Runbook](runbooks/vulnerability-triage.md)
- [AWS Infrastructure Maintenance Runbook](runbooks/aws-infrastructure-maintenance.md)
- [EC2 to ECS Fargate Migration Runbook](runbooks/ec2-to-ecs-fargate-migration.md)
- [AWS IAM Access Review Checklist](checklists/aws-iam-access-review.md)
- [CI/CD Security Checklist](checklists/cicd-security-checklist.md)
- [CloudWatch Alert Triage Checklist](checklists/cloudwatch-alert-triage.md)
- [Production Change Readiness Checklist](checklists/production-change-readiness.md)
- [SOC 2 / HIPAA Evidence Checklist](checklists/soc2-hipaa-evidence-checklist.md)
- [AWS Cost Optimization Checklist](checklists/aws-cost-optimization.md)
- [Incident RCA Template](templates/incident-rca-template.md)
- [Security Exception Register](templates/security-exception-register.md)
- [Public Redaction Policy](docs/public-redaction-policy.md)

## Principles

- Start with evidence, not assumptions.
- Separate detection, impact, containment, remediation, and verification.
- Keep rollback paths explicit before production changes.
- Prefer least privilege, short-lived access, and auditable changes.
- Treat security controls as developer guardrails, not delivery blockers.

## Intended Use

These documents are useful as starting points for:

- Cloud security reviews
- DevSecOps process design
- Security incident response
- AWS access reviews
- Audit evidence preparation
- Production readiness checks
- ECS/Fargate migration planning
- Infrastructure operations handoffs
- Cost and disaster recovery reviews

## Safety Note

Do not commit secrets, account IDs, private hostnames, IP addresses, VPN details, customer names, screenshots, or internal architecture diagrams to public repositories.
