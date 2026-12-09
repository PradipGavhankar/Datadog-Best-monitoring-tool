# Original Datadog practice questions

Answers should be adapted to the account, role, plan, and versions actually used. Confirm product details in official documentation.

## Beginner

**1. What is the difference between a metric, log, and trace?**

**Sample answer:** A metric is an aggregated numeric time series suited to trends and alerting; a log records an event with detail; a trace connects timed spans across a request path. They complement one another.

**Follow-up:** When can a trace be missing even when requests occurred?

**Strong response:** Sampling, incomplete instrumentation, propagation failure, or retention/search scope.

**2. What does the Datadog Agent do?**

**Sample answer:** It is host-side software that collects telemetry and runs configured checks, then sends data to Datadog. Integrations and cloud API collection can supplement or replace specific Agent paths.

**Follow-up:** Does a healthy Agent prove a database integration works?

**Answer:** No; validate the individual check and expected signals.

**3. Why use tags?**

**Sample answer:** To scope and group data consistently, for example by service, environment, version, and region. Naming must be governed; tags are not access control and should not contain secrets or personal data.

## Intermediate / SRE

**4. A dashboard has no data. How do you debug it?**

**Sample answer:** Verify account/site, time range, query, filters, metric name, tags, source collection and timestamps; compare with a known-good signal before concluding the service is healthy.

**Follow-up:** How distinguish an ingestion issue from a query issue?

**Answer:** Check source/Agent status and search a known event/metric with broader scope, then narrow dimensions.

**5. How do you reduce noisy alerts?**

**Sample answer:** Confirm user impact, ownership, thresholds/window, grouping, missing-data behavior, and whether the notification has an action. Review false positives against incident history and tune with tests; do not simply mute all alerts.

**6. How would you investigate latency after a release?**

**Sample answer:** Scope by service/version/time; compare traffic, errors, latency, saturation and deployment events; inspect representative traces and logs; validate with an independent signal. Temporal correlation alone is not causal proof.

**7. What is the purpose of service/env/version tags?**

**Sample answer:** They help associate supported telemetry to environment and deployment version and enable cross-signal filtering. Exact behavior depends on instrumentation/product support.

## Administrator / platform

**8. How do you onboard a new cloud account?**

**Sample answer:** Identify required telemetry, use current official integration guidance, grant least privilege, secure credentials/role trust, pilot, validate coverage and tags, monitor volume, then roll out gradually with owner and rollback.

**9. How do you approach a sudden increase in telemetry cost?**

**Sample answer:** Inspect account-specific usage and change timeline; attribute to sources/products, check duplicate paths, cardinality, log level, test frequency and retention/indexing; validate diagnostic impact before changing data collection. Exact billing terms are account-specific.

**10. What makes an observability dashboard useful?**

**Sample answer:** It has a named audience and decisions, consistent scope and units, service-level symptoms first, diagnostic context next, clear labels, and links to owners/runbooks.

**11. Explain least privilege for API credentials.**

**Sample answer:** Use separate credentials for distinct automation, only required scopes/permissions, protected storage, rotation and audit; never expose keys in code, logs, or state. Verify endpoint-specific requirements.

## Developer / API / advanced

**12. How would you safely paginate a Datadog API inventory?**

**Sample answer:** Follow the endpoint-specific pagination contract, validate schema, process pages idempotently, handle bounded transient retries and rate limiting, stop on permanent errors, and report partial results explicitly.

**13. How do log/trace correlation and unified service tagging help?**

**Sample answer:** Consistent service identity and trace context make it possible to move between related telemetry. Correlation must be configured and verified; it is not automatic for every source or field.

**14. How do you choose a sampling strategy?**

**Sample answer:** State the investigation and retention goals, assess traffic and representativeness, preserve critical/error cases as supported, measure impact, and review ingestion/retention controls for the product. Never assume a sample is a complete population.

**15. How do you apply Terraform changes safely?**

**Sample answer:** Pin and review provider/resource schema, protect state, inspect the plan, peer-review changes, use a test scope, apply through approved CI, verify resulting configuration, and document rollback/drift handling.

## Scenario challenges

**16. Logs arrive, but no trace is linked.** Check service naming, trace-context propagation, timestamp, instrumentation, and correlation configuration. Verify with a known request.

**17. Monitor reports healthy while customer errors increase.** Challenge query scope, metric source, aggregation, time window, no-data behavior, tags, and whether the monitored signal represents user impact. Compare with logs/RUM/synthetic evidence.

**18. A security detection appears in a production account.** Validate source and context, contact authorized security/asset owners, preserve evidence per policy, use approved incident response, and avoid unapproved changes.

## Practical assessment

Ask the learner to present a 10-minute investigation of a fictitious incident: identify impact, choose signals, write a query plan, inspect a trace/log example, design an actionable notification, identify a telemetry gap, and state what would require product documentation/account verification.

**Rubric (0–2 each):** signal reasoning; scope/tags; evidence and alternatives; alert actionability; security/privacy; explicit uncertainty; operational safety; communication; validation plan; cleanup/rollback. Maximum 20.

## Common misconceptions

- “A green Agent means all telemetry is healthy.” Agent status and each data source/check must be validated.
- “More data always means better observability.” Unbounded or sensitive collection can harm cost, privacy, and signal quality.
- “A deployment at the same time caused the incident.” Correlation is a hypothesis.
- “A tag grants or restricts access.” Authorization uses account/product permission controls.
- “Every product has identical retention and pricing.” Confirm current account- and product-specific terms.
- “An empty chart means zero.” It can mean no collection, wrong scope, delay, or query error.
