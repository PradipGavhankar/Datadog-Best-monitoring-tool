# Observability troubleshooting playbook

## Objectives and prerequisites

Use an evidence-first diagnostic tree and state when to escalate. This is a generic method; product-specific Agent commands and support procedures are linked below.

## Investigation sequence

1. **Define:** symptom, start time, affected scope, severity, and expected behavior.
2. **Check telemetry health:** correct account/site, time range, source, timestamps, tags, collection status, and query.
3. **Establish baseline:** compare before/after, healthy/unhealthy, and affected/unaffected scope.
4. **Pivot:** metrics → traces → logs → deployment/config events as supported.
5. **Test hypotheses:** seek evidence that could disprove the leading theory.
6. **Mitigate through approved incident process.**
7. **Document:** timeline, evidence, uncertainty, action, and follow-up owner.

## Diagnostic matrix

| Symptom | First checks |
|---|---|
| No host data | Agent status, egress, API key/site, hostname, time range, filters |
| No integration data | Check configuration/status, source permissions/reachability, expected metric names |
| Logs visible but not searchable | Indexing/processing configuration, query scope, time range, access |
| No connected trace/log view | Service identity, trace context, timestamp, correlation configuration |
| Alert not firing | Monitor query, evaluation window, threshold, scope, missing-data behavior, permissions |
| Unexpected volume | Recent release/config, duplicates, cardinality, debug level, test activity |

Treat “no data” as a telemetry state to diagnose, not a service health signal by itself.

## Exercise and expected result

Scenario: a monitor is green but users report errors. Check whether the query is scoped to the wrong service/version, whether the metric has gaps, and whether alert conditions match the symptom. Expected: separate product configuration failure from application failure and produce evidence for each.

## Knowledge check

1. Why begin with time and scope? **They prevent comparisons across different populations or periods.**
2. Is an empty query proof of zero errors? **No; it may indicate no collection or a bad query.**
3. What should be included in escalation? **Impact, time range, scope, evidence, recent changes, and actions already taken.**

## Further reading

- [Agent troubleshooting](https://docs.datadoghq.com/agent/troubleshooting/)
- [Send an Agent flare](https://docs.datadoghq.com/agent/troubleshooting/send_a_flare/)
- [Monitors documentation](https://docs.datadoghq.com/monitors/)
- [Datadog Support](https://docs.datadoghq.com/help/)
