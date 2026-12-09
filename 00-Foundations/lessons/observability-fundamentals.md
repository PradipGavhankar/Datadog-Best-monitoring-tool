# Observability fundamentals

## Objectives and prerequisites

After this lesson, explain the role of telemetry signals and outline a useful investigation. No Datadog account is required.

## Concepts

- **Metrics** are numeric measurements aggregated over time: request rate, CPU, queue depth, or error ratio. They are efficient for trends and alert conditions.
- **Logs** are timestamped records of individual events. They provide detail, but can be high-volume and require careful handling.
- **Traces** connect operations that participate in a request across services. Spans carry timing and attributes; a trace helps locate latency or errors along a dependency path.
- **Events** describe changes such as deployments or configuration changes and add timeline context.
- **Profiles** sample where application code spends CPU or memory, when profiling is configured and available.

Observability is the ability to infer system behavior from its outputs. It does not mean collecting everything indiscriminately. A useful system combines coverage, context, clear ownership, and a way to ask follow-up questions.

```mermaid
flowchart LR
  User[User symptom] --> Metric[Metrics: when and how much?]
  Metric --> Trace[Trace: which operation or dependency?]
  Trace --> Log[Logs: what happened in detail?]
  Event[Deploy/config event] --> Metric
  Event --> Trace
```

The diagram is a generic investigation pattern, not a guaranteed Datadog UI workflow. Signal correlation depends on consistent service identity, timestamps, tags, instrumentation, and product configuration.

## Worked example: elevated checkout latency

1. Confirm scope and time range: one region, one service, or all customers?
2. Use a latency metric to determine when the change began and whether traffic changed too.
3. Compare error rate and saturation (for example, worker or connection pool pressure).
4. Open representative slow traces to see where time accumulated.
5. Pivot to related logs and deployment events for evidence.
6. State the conclusion with evidence. A coincident deployment is a lead, not proof of causation.

## Generic investigation algorithm

```text
define symptom, affected scope, and time window
check signal freshness and coverage
compare baseline with affected period
for each plausible cause:
    gather an independent signal that could support or refute it
    narrow by service, version, region, and dependency
record evidence, confidence, and next action
```

Edge cases: clock skew, missing instrumentation, sampling, aggregation, late-arriving logs, deployment overlap, and mismatched tags can make signals disagree. Verify telemetry quality before treating an empty graph as proof of health.

## Exercise and expected result

For a queue-backed service, list one metric, one log event, one trace attribute, and one event useful for a backlog incident. For each, say what decision it supports. Expected: the learner can distinguish detection (metric/monitor) from diagnosis (trace/log/context) and identify a coverage gap.

## Knowledge check

1. Which signal is usually best for a long-term request-rate trend? **A metric.**
2. Does one matching deployment prove it caused an incident? **No; test causality with independent evidence.**
3. What can an empty chart mean besides “healthy”? **No data, wrong query/scope, missing collection, delay, or a time mismatch.**

## Further reading

- [Datadog documentation](https://docs.datadoghq.com/)
- [Getting started with Datadog](https://docs.datadoghq.com/getting_started/)
