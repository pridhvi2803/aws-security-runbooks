# EC2 To ECS Fargate Migration Runbook

Use this runbook to migrate a service from EC2-hosted runtime to ECS Fargate with controlled validation, traffic cutover, and rollback.

This is a generic template. Replace placeholder names such as `api-service`, `prod-vpc`, and `service.example.com` with environment-specific values only in private documentation.

## 1. Migration Goals

Define:

- Service name:
- Current runtime:
- Target runtime:
- Current traffic path:
- Target traffic path:
- Deployment owner:
- Rollback owner:
- Change window:
- Success criteria:

## 2. Pre-Migration Inventory

Capture the current EC2 runtime:

- Instance type
- AMI or OS version
- Runtime version
- Environment variables
- Secret references
- Open ports
- Security groups
- Load balancer target group
- Health check endpoint
- Log path
- Cron/background jobs
- External dependencies
- Database and queue dependencies

## 3. Container Build Readiness

Confirm:

- Dockerfile builds reproducibly.
- Image is pushed to a trusted registry.
- Runtime user and permissions are appropriate.
- Secrets are not baked into image.
- Health check command or endpoint works.
- Logs write to stdout/stderr or configured log driver.
- Startup and shutdown behavior are understood.

## 4. ECS Service Readiness

Validate:

- ECS cluster exists.
- Task definition has correct CPU/memory.
- Task role uses least privilege.
- Execution role has registry/log permissions.
- Secrets are injected from managed secrets.
- Security group allows only required ingress/egress.
- Service desired count is defined.
- Autoscaling is configured if needed.
- Logs are visible in the central logging path.

## 5. Load Balancer And Health Checks

Validate:

- Target group protocol and port.
- Health check path and matcher.
- Deregistration delay.
- ALB listener rules.
- Security group path from ALB to ECS task.
- Expected 2xx response from health endpoint.

## 6. CI/CD Readiness

Confirm:

- Build pipeline produces container image.
- Deployment pipeline updates ECS safely.
- Approval gate exists for production if needed.
- Rollback procedure is documented.
- Deployment notifications are routed to the right channel.
- Release artifact maps to commit SHA.

## 7. Pre-Cutover Validation

Before DNS or traffic switch:

- ECS desired/running count matches.
- Target group health is healthy.
- Health endpoint returns expected response.
- Application logs show clean startup.
- Database and queue connectivity are confirmed.
- Critical background jobs are accounted for.
- Alerts are enabled.
- Rollback target remains available.

## 8. Traffic Cutover

Possible cutover methods:

- Weighted DNS
- ALB listener rule change
- Blue/green deployment
- Target group swap

During cutover, monitor:

- HTTP 5xx
- Latency
- Target health
- Container CPU/memory
- Application errors
- Queue depth and DLQ
- Database connections

## 9. Rollback

Rollback triggers:

- Sustained 5xx increase
- Failed health checks
- Critical dependency failure
- Data integrity concern
- Memory/CPU instability
- Unrecoverable deployment failure

Rollback steps:

- Restore previous traffic target.
- Confirm old runtime is healthy.
- Confirm error rate returns to baseline.
- Pause further deployments.
- Preserve logs and deployment metadata.
- Open follow-up incident or migration review.

## 10. Post-Cutover Verification

Confirm:

- Traffic is served by ECS.
- Old runtime is no longer receiving expected production traffic.
- Alarms are quiet.
- Logs are present and searchable.
- Dashboards reflect new runtime.
- Backups and operational procedures are updated.
- Cost impact is understood.

Keep the old runtime available for an agreed rollback window before final cleanup.
