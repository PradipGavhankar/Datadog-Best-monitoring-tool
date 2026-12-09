# Governance and cost control

## Objectives and prerequisites

Create an observability ownership checklist and investigate rising telemetry volume without indiscriminate data deletion.

## Governance baseline

- Name an owner and purpose for every production monitor, dashboard, integration, and data pipeline.
- Define service/tag conventions, access groups, key issuance/rotation, and review cadence.
- Separate read, author, and administrative responsibilities according to organization policy.
- Classify telemetry; set collection, access, retention, and archive rules accordingly.
- Keep operational changes reviewable and identify rollback.

## Cost reasoning

Cost can be influenced by product-specific usage units, ingestion, indexing/retention, custom metrics, hosts, traces, tests, and enabled features. Exact pricing and included allowances are contract- and product-dependent. Never infer a bill from a generic lesson; use account billing and current contractual terms.

When usage rises, investigate in this order:

1. Compare time range and the relevant product usage view.
2. Find which source/service/version or configuration changed.
3. Check duplicates, cardinality growth, debug logging, test frequency, and retention/indexing choices.
4. Confirm whether the extra data is useful before changing collection.
5. Propose a reversible adjustment, measure quality impact, and get owner approval.

Do not solve a cost spike by deleting the only telemetry needed for an incident or compliance requirement.

## Exercise and expected result

An imaginary team sees doubled log volume after a release. Produce a one-page review: evidence, likely sources, privacy/diagnostic trade-off, safe experiment, owner, and rollback. Expected: a measured plan instead of blind filtering.

## Knowledge check

1. Does one generic pricing table apply to all accounts/products? **No; consult account-specific contract and billing views.**
2. What is the first step in an access review? **Inventory users/roles/keys and their business purpose, then compare to policy.**
3. What must accompany a volume reduction? **Data-quality impact assessment and rollback plan.**

## Further reading

- [Account management](https://docs.datadoghq.com/account_management/)
- [Billing](https://docs.datadoghq.com/account_management/billing/)
- [Log configuration](https://docs.datadoghq.com/logs/log_configuration/)
- [Trace ingestion controls](https://docs.datadoghq.com/tracing/trace_pipeline/ingestion_controls/)
