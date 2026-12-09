# Tags, entities, and cardinality

## Objectives and prerequisites

Design a small tagging convention and predict how it supports filtering and comparison. Read [Observability fundamentals](../../00-Foundations/lessons/observability-fundamentals.md) first.

## Concepts

Tags attach dimensions to telemetry. Common useful dimensions include `env`, `service`, `version`, `team`, `region`, and `host`. Datadog unified service tagging uses `env`, `service`, and `version` to connect supported telemetry; exact behavior depends on the product and instrumentation.

Agree on canonical values. `env:prod`, `env:production`, and `environment:prod` fragment queries if teams use them inconsistently. Establish ownership and allowed values before adding tags widely.

**Cardinality** is the number of distinct values/dimension combinations. Stable bounded dimensions often help grouping. Per-request IDs, user IDs, full URLs, or timestamps can create unbounded or sensitive dimensions. Their cost and suitability depend on where the value is stored and queried; do not treat all tag destinations as interchangeable.

Tags are not a security boundary. Do not put secrets or personal data in tags. Use account permissions and product access controls for authorization.

## Worked example

For an API with three environments, two regions, four services, and two deployed versions, `env`, `region`, `service`, and `version` are practical comparison dimensions. A unique `request_id` belongs in an appropriately governed log/trace context when safe and useful—not as a general metric tag.

Generic review procedure:

```text
for each proposed dimension:
    ask whether it is stable, bounded, safe, and useful for a decision
    identify which telemetry types/products will carry it
    estimate distinct values and query need
    reject or redesign sensitive/unbounded dimensions
publish owner, naming, and lifecycle rules
```

This is a generic design checklist, not Datadog's internal cardinality or billing algorithm.

## Exercise and expected result

Draft tags for a fictitious `payments-api`. Include environment, team, region, service, and version; exclude email, account ID, and request UUID. Expected: teammates can filter prod vs staging and compare deployments without exposing user data.

## Knowledge check

1. Are tags authorization? **No.**
2. Why avoid unbounded values on high-volume metrics? **They make grouping and storage less manageable and may affect cost/limits.**
3. Can all telemetry use identical tag rules? **No; evaluate each signal, product, privacy policy, and query need.**

## Further reading

- [Unified service tagging](https://docs.datadoghq.com/getting_started/tagging/unified_service_tagging/)
- [Tagging best practices](https://docs.datadoghq.com/getting_started/tagging/)
- [Metrics types and cardinality](https://docs.datadoghq.com/metrics/types/)
