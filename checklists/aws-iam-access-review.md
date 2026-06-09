# AWS IAM Access Review Checklist

Use this checklist during periodic AWS access reviews or before audits.

## Account-Level Checks

- [ ] Root user has MFA enabled.
- [ ] Root access keys do not exist.
- [ ] IAM password policy is enforced where IAM users exist.
- [ ] CloudTrail is enabled and protected.
- [ ] GuardDuty or equivalent threat detection is enabled where required.
- [ ] Security contacts are current.

## User And Role Review

- [ ] Every IAM user has a named owner.
- [ ] Stale IAM users are disabled or removed.
- [ ] Access keys older than policy threshold are rotated or removed.
- [ ] Unused access keys are removed.
- [ ] Human access uses SSO or federated access where possible.
- [ ] Break-glass access is documented and tested.

## Least Privilege

- [ ] Administrator policies are limited to approved roles.
- [ ] Wildcard permissions are reviewed and justified.
- [ ] Cross-account trust relationships are documented.
- [ ] Service roles have only required permissions.
- [ ] Temporary elevated access has expiry and approval.

## Secrets And Credentials

- [ ] Secrets are stored in a managed secrets service.
- [ ] Secrets are not present in code, build logs, or CI variables without controls.
- [ ] Rotation ownership is documented.
- [ ] Emergency rotation process is documented.

## Evidence To Capture

- IAM credential report
- List of admin roles/users
- Access key age report
- SSO/group membership export
- CloudTrail status
- Security exception list
