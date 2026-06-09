# Incident Response Runbook

Use this runbook for cloud or application security incidents where scope, impact, and remediation need to be established quickly.

## 1. Initial Classification

Record the initial report:

- Time detected:
- Reporter/source:
- Affected service:
- Environment:
- Alert/log source:
- Initial severity:
- Current user impact:

Classify the incident:

- Security alert
- Availability incident
- Data exposure risk
- Unauthorized access suspicion
- Vulnerability exploitation
- Misconfiguration
- False positive or monitoring noise

## 2. Evidence Collection

Collect evidence before changing state where possible:

- Cloud audit logs
- Application logs
- Load balancer logs
- Authentication events
- Deployment history
- Recent infrastructure changes
- Alert timeline
- Impacted identities, hosts, containers, or services

Do not paste secrets, tokens, or private data into incident channels.

## 3. Impact Assessment

Answer:

- Which systems are affected?
- Which users or customers are affected?
- Is data confidentiality, integrity, or availability impacted?
- Is the issue active, contained, or historical?
- Is there evidence of unauthorized access?
- Is there a regulatory or contractual notification concern?

## 4. Containment

Choose the smallest containment action that reduces risk:

- Disable or rotate exposed credentials
- Revoke suspicious sessions or access keys
- Restrict network access
- Roll back a risky deployment
- Isolate a workload
- Disable vulnerable functionality
- Add temporary WAF or security group controls

Record every containment action with timestamp, owner, and rollback path.

## 5. Remediation

Define the durable fix:

- Configuration correction
- Patch or dependency update
- IAM policy change
- Secret rotation
- CI/CD control improvement
- Logging or alerting improvement
- Code fix
- Runbook or process update

## 6. Verification

Verify with evidence:

- Logs confirm malicious or erroneous behavior stopped
- Alerts cleared or reduced
- Service health restored
- Access paths validated
- Vulnerability scanner confirms remediation
- Deployment rollback or fix is stable

## 7. Communication

Use short, factual updates:

- Current status
- Confirmed impact
- Root cause or current hypothesis
- Action taken
- Remaining risk
- Next update time

## 8. Post-Incident Follow-Up

Document:

- Timeline
- Impact
- Root cause
- Detection gaps
- Response gaps
- Preventive actions
- Owners and due dates
