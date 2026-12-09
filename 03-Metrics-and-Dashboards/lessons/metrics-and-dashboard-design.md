# Metric queries and dashboard design

## Objectives and prerequisites

Create a metric question, choose a useful grouping, and design an explanatory dashboard. Review [tags and cardinality](../../01-Data-Model/lessons/tags-and-cardinality.md).

## Metric reasoning

Metrics are time series with names, timestamps, values, and dimensions. Datadog supports metric types and query functions with specific semantics; read the metric type documentation before aggregating. A distribution, count, rate, and gauge are not interchangeable. Avoid relying on a visualization that hides a bad aggregation.

A practical query design sequence:

1. State the decision: “Is request error ratio rising?” not “show all metrics.”
2. Select a metric whose unit and type match the question.
3. Scope by stable tags and an explicit time range.
4. Choose aggregation/grouping that preserves the comparison needed.
5. Compare against traffic, latency, or a baseline where appropriate.
6. Check missing data, resets, unit conversions, and low-volume effects.

For a service error ratio, conceptually compare failed request count to total request count over the same scope/window. Exact query syntax and supported functions depend on the source metric and product; use the [querying documentation](https://docs.datadoghq.com/metrics/advanced-filtering/).

## Dashboard design pattern

- Put service name, environment, owner, and time context up front.
- Order widgets from user impact (traffic, errors, latency) to diagnosis (dependency, saturation, logs/traces).
- Use consistent units and meaningful titles; label formulas and thresholds.
- Provide template variables for common bounded dimensions.
- Avoid duplicating monitors as dashboard-only alerting; link to monitors/runbooks.
- Share access deliberately and review shared/public exposure.

One chart can mislead due to aggregation, rollups, time range, gaps, or axis scale. Annotate deployments only where event data is available; correlation is not causation.

## Exercise and expected result

Sketch a service dashboard with four questions: Is traffic normal? Are users seeing errors? Is latency degrading? Which dependency or version changed? Expected: at least one widget supports each question, with a stated unit and useful scope.

## Knowledge check

1. Why does metric type matter? **It changes how values are interpreted and aggregated.**
2. What is wrong with grouping every request by unique ID? **It creates unbounded dimensions without a useful aggregate view.**
3. What should a widget title say? **The metric/question and scope, not a generic “Graph.”**

## Further reading

- [Metrics types](https://docs.datadoghq.com/metrics/types/)
- [Metrics querying](https://docs.datadoghq.com/metrics/advanced-filtering/)
- [Dashboard widgets](https://docs.datadoghq.com/dashboards/widgets/)
- [Dashboard template variables](https://docs.datadoghq.com/dashboards/template_variables/)
