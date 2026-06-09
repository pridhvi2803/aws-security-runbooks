# Public Redaction Policy

Use this policy before publishing cloud, security, DevOps, SRE, or compliance material to a public repository.

## Never Publish

- Employer code
- Customer or vendor names
- Internal service names
- Real domains or private hostnames
- AWS account IDs
- ARNs
- IP addresses
- VPC or subnet CIDRs
- Load balancer names
- Database names
- Queue names
- Bucket names
- Secret names or parameter names
- IAM usernames or production role names
- Screenshots from internal tools
- Slack messages
- Incident logs
- Audit reports
- VPN, bastion, SSH, or access paths
- Real cost numbers tied to company scale

## Safe Placeholder Patterns

Use:

- `company.example`
- `service-a`
- `api-service`
- `worker-service`
- `prod-vpc`
- `private-subnet-a`
- `aws-account-123456789012`
- `example-alb`
- `example-bucket`
- `security-admin-role`
- `203.0.113.10`

## Public-Safe Content Types

Generally safe when sanitized:

- Templates
- Checklists
- Generic runbooks
- Fake diagrams with placeholders
- Risk assessment frameworks
- Example severity models
- Example RCA structures
- Generic AWS CLI read-only command patterns without real output

## Review Before Publishing

Before every public commit:

- [ ] Search for employer name.
- [ ] Search for domains.
- [ ] Search for account IDs and ARNs.
- [ ] Search for IP addresses.
- [ ] Search for secrets and tokens.
- [ ] Search for customer/vendor names.
- [ ] Confirm all examples use placeholders.
- [ ] Confirm content is educational, not copied internal documentation.
