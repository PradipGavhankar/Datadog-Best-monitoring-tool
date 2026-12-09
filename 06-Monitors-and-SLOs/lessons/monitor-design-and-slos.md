# Monitor design and SLO reasoning

## Objectives and prerequisites

Distinguish symptom alerts from diagnostic charts; define an SLI/SLO/error-budget conceptually. No account needed.

## Alert design

A monitor should have an owner, actionable condition, meaningful evaluation window, clear notification target, and response guidance. Prefer user-impact symptoms (availability, latency, errors) before speculative causes. Tune grouping and recovery behavior to the incident workflow. Missing-data behavior, evaluation delay, and no-data notifications must be chosen deliberately.

Before enabling notifications, ask:

- What user or operational outcome does this represent?
- Can someone act on it at 2 a.m.?
- Does it include affected scope, dashboard/runbook, and owner?
- How will expected maintenance and flapping be handled?
- How will we review false positives and missed incidents?

Thresholds need context: traffic volume, seasonality, evaluation window, and the cost of delayed detection. A noisy monitor is an operational defect to tune, not a reason to ignore alerts.

## SLO reasoning

An SLI is a measured indicator of a service promise; an SLO is the target over a defined period. An error budget is the tolerated unreliability implied by that target. Define eligible events, denominator, window, and exclusions transparently. Datadog SLO types and configuration options are product-specific; consult the current documentation.

Generic decision logic:

```text
if user-impact indicator violates its objective:
    page the accountable on-call
else if a leading indicator suggests risk:
    notify the owning team with investigation context
else:
    record trend for review; do not page
```

This is an illustrative alerting policy, not Datadog monitor evaluation logic.

## Exercise and expected result

Design an alert for a fictitious checkout error-rate increase. State metric, scope, window rationale, owner, notification, missing-data behavior to investigate, and response link. Expected: the alert has a clear action and no unowned destination.

## Knowledge check

1. What distinguishes an SLO from a monitor threshold? **An SLO is a reliability target over a defined window; a monitor is an alerting mechanism.**
2. Should every metric alert page on-call? **No; route by urgency and actionability.**
3. What should an alert notification contain? **The symptom, affected scope, owner, and next step.**

## Further reading

- [Monitor types](https://docs.datadoghq.com/monitors/types/)
- [Monitor notifications](https://docs.datadoghq.com/monitors/notify/)
- [Monitor downtimes](https://docs.datadoghq.com/monitors/downtimes/)
- [Service Level Objectives](https://docs.datadoghq.com/service_management/service_level_objectives/)
