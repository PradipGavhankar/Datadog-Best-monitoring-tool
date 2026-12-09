# Trace collection and investigation

## Objectives and prerequisites

Read a trace as a request journey, identify a slow span, and explain sampling limitations. Know the [observability signal model](../../00-Foundations/lessons/observability-fundamentals.md).

## Concepts

A trace groups spans for a distributed operation. A span represents timed work and can include service/resource names, status, and attributes. Instrumentation may be automatic, manual, or agent-assisted depending on language/runtime and deployment. Use current language-specific setup instructions; enabling APM can affect resource use and data volume.

Trace context propagation is required to connect service boundaries. Consistent service/env/version tags and log-trace correlation improve pivots. Sampling and retention controls mean the traces available for search may not represent every request. Validate instrumentation and sampling before drawing population-wide conclusions.

## Worked example

For a slow checkout trace:

1. Confirm the trace timestamp and service/version.
2. Compare total duration with span durations and parent-child structure.
3. Find where time accumulates: application code, database, network, or downstream service.
4. Compare successful and failed traces in the same scope.
5. Pivot to related logs/metrics, then validate with a second signal.

Do not add secrets or personal data to span attributes. Avoid high-cardinality attributes unless their storage/query behavior is explicitly understood.

## Exercise and expected result

Draw a fictitious `web → checkout → inventory → database` trace with one slow downstream call. Expected: learners identify the service boundary to investigate and name a metric/log to corroborate it.

## Knowledge check

1. Does a trace prove all requests had the same latency? **No; sampling and selection matter.**
2. What is needed to connect cross-service spans? **Correct instrumentation and trace-context propagation.**
3. Should every user identifier be a span tag? **No; minimize sensitive/high-cardinality data.**

## Further reading

- [APM documentation](https://docs.datadoghq.com/tracing/)
- [Application instrumentation](https://docs.datadoghq.com/tracing/trace_collection/)
- [Trace Explorer](https://docs.datadoghq.com/tracing/trace_explorer/)
- [Log and trace correlation](https://docs.datadoghq.com/tracing/other_telemetry/connect_logs_and_traces/)
- [Ingestion controls](https://docs.datadoghq.com/tracing/trace_pipeline/ingestion_controls/)
