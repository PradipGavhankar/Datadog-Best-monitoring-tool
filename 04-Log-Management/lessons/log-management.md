# Collect, process, and investigate logs

## Objectives and prerequisites

Explain the log lifecycle and construct a focused search. Use fictitious records only; logs often contain sensitive content.

## Log lifecycle

Datadog describes Log Management as separating ingestion from indexing. Collection paths include Agent-based sources and supported cloud or platform integrations. Processing pipelines can parse and enrich; indexes and retention controls affect what is searchable and stored. Exact options, retention, and billing depend on account entitlements and current product terms.

Treat these as separate questions:

- **Collection:** Did the source send the event?
- **Processing:** Was it parsed/enriched as intended?
- **Indexing/search:** Is it searchable under the selected index/time range?
- **Archiving:** Is long-term storage configured and retrievable as intended?

## Investigation example

Search narrowly by service, environment, time, and error attribute. Then broaden only if evidence suggests missing context. Prefer structured attributes (`status`, `service`, `request_id` if permitted) over brittle text matching. Confirm whether a query sees indexed logs, live tail, or another view; they may answer different questions.

Before enabling collection, define exclusion/redaction requirements for credentials, tokens, payment data, and personal data. Do not rely on a dashboard filter to protect sensitive data already collected.

## Generic safe query procedure

```text
set incident time window and service/environment scope
search for a known event or error signature
inspect a few sanitized events and parsed attributes
verify correlation fields and timestamps
broaden one dimension at a time
record query and caveats for the incident
```

This is a generic search approach, not a statement about Datadog search internals.

## Exercise and expected result

Given a fictitious JSON event with `service`, `env`, `status`, and a fake request ID, identify searchable fields and propose one privacy filter. Expected: a query can find errors in one service/environment and the learner identifies the field that must not contain secrets.

## Knowledge check

1. Is ingestion identical to indexing? **No.**
2. Should raw authentication headers be logged? **No; exclude or redact sensitive values at source/approved processing stages.**
3. Why include service and environment? **They make investigations scoped and correlated.**

## Further reading

- [Log Management overview](https://docs.datadoghq.com/logs/)
- [Log collection](https://docs.datadoghq.com/logs/log_collection/)
- [Pipelines and processors](https://docs.datadoghq.com/logs/log_configuration/pipelines/)
- [Log search syntax](https://docs.datadoghq.com/logs/explorer/search_syntax/)
- [Connect logs and traces](https://docs.datadoghq.com/tracing/other_telemetry/connect_logs_and_traces/)
