# Security telemetry and safe handling

## Objectives and prerequisites

Understand where security signals may come from, how to route findings, and what must not be exposed. Product entitlement and feature scope vary.

## Operational principles

Datadog's security portfolio includes distinct products and capabilities; availability depends on subscription and configuration. Security signals may include logs, cloud configuration, runtime activity, code findings, or detections. Confirm the source, rule meaning, affected asset, and current product documentation before treating a signal as a confirmed incident.

Use least privilege for cloud integrations and Datadog roles/API keys. Restrict sensitive log access, minimize personal data, and define retention/archiving according to approved policy. Do not use this course's examples to scan or access systems without authorization.

## Triage workflow

1. Confirm alert authenticity, timestamp, source, and detection context.
2. Identify affected service/asset and accountable owner.
3. Correlate with deployment, infrastructure, logs, or traces as approved.
4. Preserve relevant evidence using organizational procedures.
5. Escalate via the authorized incident process; do not perform destructive remediation from a tutorial.
6. Record outcome and tune rules only through review.

## Exercise and expected result

Tabletop: a fictitious detection shows unusual outbound traffic from a test workload. Identify evidence to validate, owner to contact, sensitive fields to avoid sharing, and escalation path. Expected: a cautious triage plan, not an unverified claim or live action.

## Knowledge check

1. Does an alert equal a confirmed breach? **No; validate evidence and follow incident procedures.**
2. Can tags contain credentials? **Never.**
3. Are all security features available on every plan? **No; confirm account entitlements and documentation.**

## Further reading

- [Datadog Security documentation](https://docs.datadoghq.com/security/)
- [Cloud SIEM](https://docs.datadoghq.com/security/cloud_siem/)
- [Cloud Security Management](https://docs.datadoghq.com/security/cloud_security_management/)
- [Sensitive Data Scanner](https://docs.datadoghq.com/sensitive_data_scanner/)
