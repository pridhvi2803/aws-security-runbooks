# Production Change Readiness Checklist

Use this checklist before production infrastructure, security, or deployment changes.

## Change Definition

- [ ] Change summary is clear.
- [ ] Owner is assigned.
- [ ] Affected services are listed.
- [ ] Environment is identified.
- [ ] User/customer impact is understood.
- [ ] Change window is agreed if required.

## Risk And Blast Radius

- [ ] Dependencies are known.
- [ ] Data impact is understood.
- [ ] Security impact is understood.
- [ ] Compliance or audit impact is understood.
- [ ] Failure modes are documented.
- [ ] Stakeholders are notified.

## Rollback

- [ ] Rollback path is documented.
- [ ] Rollback owner is assigned.
- [ ] Previous known-good configuration is available.
- [ ] DNS or traffic rollback is understood.
- [ ] Database rollback risk is assessed.
- [ ] Rollback verification steps are defined.

## Verification

- [ ] Health checks are defined.
- [ ] Logs are available.
- [ ] Metrics and alarms are available.
- [ ] Caller path validation is defined.
- [ ] Queue/DLQ checks are defined if applicable.
- [ ] Post-change monitoring window is defined.

## Closeout

- [ ] Change outcome documented.
- [ ] Follow-up issues created.
- [ ] Runbooks updated.
- [ ] Alert thresholds adjusted if needed.
- [ ] Stakeholders notified of completion.
