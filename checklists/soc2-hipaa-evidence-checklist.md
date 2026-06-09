# SOC 2 / HIPAA Cloud Evidence Checklist

This checklist helps cloud infrastructure teams prepare generic evidence for SOC 2, HIPAA, or similar security reviews.

Do not store real audit evidence in a public repository.

## Identity And Access

- [ ] User access review export
- [ ] Privileged access list
- [ ] Joiner/mover/leaver evidence
- [ ] MFA status
- [ ] Access exception register
- [ ] Break-glass access procedure

## Logging And Monitoring

- [ ] CloudTrail or audit logging status
- [ ] Log retention policy
- [ ] Security alert routing
- [ ] Incident dashboard or alert list
- [ ] Monitoring owner matrix
- [ ] Alert review evidence

## Change Management

- [ ] Production change tickets
- [ ] Pull request review evidence
- [ ] Deployment approval evidence
- [ ] Rollback plan examples
- [ ] Release history
- [ ] Emergency change process

## Vulnerability Management

- [ ] Vulnerability scanner summary
- [ ] Critical/high remediation tracker
- [ ] False-positive or risk-acceptance records
- [ ] Patch process
- [ ] Container/dependency scan evidence
- [ ] External exposure review

## Backup And Recovery

- [ ] Backup policy
- [ ] Backup job status
- [ ] Restore test evidence
- [ ] RTO/RPO mapping
- [ ] Data store inventory
- [ ] Disaster recovery runbook

## Encryption And Secrets

- [ ] Encryption at rest status
- [ ] Encryption in transit status
- [ ] KMS key inventory
- [ ] Secrets storage process
- [ ] Secret rotation evidence
- [ ] Access to secrets review

## Vendor And Endpoint Controls

- [ ] Vendor access review
- [ ] Endpoint security status
- [ ] Device inventory
- [ ] MDM enrollment status
- [ ] Offboarding evidence

## Evidence Hygiene

- [ ] Redact personal data.
- [ ] Redact secrets and tokens.
- [ ] Redact private hostnames and IPs.
- [ ] Store evidence in approved private locations only.
- [ ] Keep ownership and review dates visible.
