# CI/CD Security Checklist

Use this checklist for pipeline reviews before production deployment.

## Source Control

- [ ] Branch protection is enabled for production branches.
- [ ] Pull request review is required.
- [ ] Required checks must pass before merge.
- [ ] Code owners are configured for sensitive paths.
- [ ] Secrets are not committed to the repository.

## Build Security

- [ ] Build jobs use least-privilege credentials.
- [ ] CI secrets are scoped to required repositories/environments.
- [ ] Build logs do not expose secrets.
- [ ] Dependencies are pinned or reviewed.
- [ ] Container images are rebuilt from trusted sources.

## Deployment Safety

- [ ] Production deployments require approval where appropriate.
- [ ] Rollback steps are documented.
- [ ] Deployment artifacts are traceable to commit SHA.
- [ ] Environment separation is enforced.
- [ ] Blue/green or canary deployment is used where risk justifies it.

## Security Scanning

- [ ] Dependency scanning is enabled.
- [ ] Container scanning is enabled where containers are used.
- [ ] Static analysis is enabled where useful.
- [ ] Infrastructure-as-code changes are reviewed.
- [ ] Critical findings block or escalate deployment.

## Post-Deployment Verification

- [ ] Health checks pass.
- [ ] Error rates remain normal.
- [ ] Security alerts remain normal.
- [ ] Logs show expected behavior.
- [ ] Rollback window is monitored.
