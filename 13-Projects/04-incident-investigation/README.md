# Project 4 — Log-to-trace incident investigation

**Level:** Intermediate · **Time:** 60 minutes · **Mode:** synthetic records or sandbox

## Prerequisites

Read Modules 04–05. Use only fictitious log records and trace sketches; avoid customer data.

## Steps

1. Create a fictional incident timeline with a latency increase and a deployment.
2. Define a query scope by service, environment, and time.
3. Add three sanitized log records (one error, one retry, one successful request).
4. Sketch a trace with a slow dependency span and include service/version context.
5. Identify evidence that supports and contradicts the deployment hypothesis.
6. Write a brief incident finding with confidence, telemetry gaps, and next validation.

## Expected result

A reproducible investigation narrative showing how logs and traces add context to a metric symptom without claiming correlation proves causation.

## Cleanup

No resources are created in tabletop mode. Delete any sandbox test logs/traces according to your organization's data policy.

## Troubleshooting

If fields cannot be correlated, check timestamp, service naming, trace context, and tag consistency. If trace samples are absent, do not assume there were no requests.

### 📌 Author
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*
