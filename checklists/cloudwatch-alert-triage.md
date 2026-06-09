# CloudWatch Alert Triage Checklist

Use this checklist when a CloudWatch alarm or log-based alert fires.

## Confirm Alert Context

- [ ] Alarm name:
- [ ] Time triggered:
- [ ] Metric or log filter:
- [ ] Threshold:
- [ ] Affected service:
- [ ] Environment:

## Check Current State

- [ ] Is the alarm still in ALARM state?
- [ ] Is user impact visible?
- [ ] Are related alarms firing?
- [ ] Was there a recent deployment?
- [ ] Was there an infrastructure change?
- [ ] Are upstream or downstream services affected?

## Review Evidence

- [ ] Application logs
- [ ] Load balancer target health
- [ ] Container or instance health
- [ ] Error rate
- [ ] Latency
- [ ] CPU/memory
- [ ] Queue depth or DLQ count
- [ ] Database health

## Decide Action

- [ ] No action: false positive or self-recovered
- [ ] Monitor: issue is recovering
- [ ] Mitigate: scale, restart, roll back, or route traffic
- [ ] Escalate: needs application owner, database owner, or security owner
- [ ] Incident: user impact or security risk confirmed

## Closeout

- [ ] Root cause or best-known cause documented
- [ ] Impact documented
- [ ] Action taken documented
- [ ] Follow-up ticket created if needed
- [ ] Alarm threshold/runbook updated if needed
