# Agent and integration lifecycle

## Objectives and prerequisites

Describe how an Agent, integration check, and Datadog intake relate. Have an approved sandbox host or use the tabletop exercise only.

## Collection model

The Datadog Agent runs on supported hosts or as a containerized workload and collects host metrics, events, and configured telemetry. Integrations add product-specific checks, parsing, or metadata. Some cloud services can send telemetry through cloud integrations without a host Agent; choose the documented collection path for that source.

```text
host / container / cloud API
          ↓
Agent, integration, or supported forwarder
          ↓ authenticated transport
Datadog intake → processing / storage → explore / dashboards / monitors
```

This is a simplified conceptual flow. Components and available signals vary by deployment and product.

## Safe rollout checklist

1. Inventory source, platform, network egress, data classification, expected signals, owner, and rollback.
2. Confirm account site/region and the official installer for the platform and current Agent version.
3. Supply credentials through an approved secret manager or protected deployment mechanism; do not commit them in config or command history.
4. Deploy to a limited non-production cohort first. Review permissions and outbound connectivity.
5. Validate Agent status, check status, hostname/entity identity, timestamps, tags, and expected telemetry in the product.
6. Compare expected vs observed coverage; investigate duplicates and missing signals.
7. Roll out gradually and monitor Agent health, data volume, and cost.
8. Document upgrades, key rotation, ownership, and rollback.

Do not copy an installation command from a lesson and run it on a real host without checking the current official instructions and your change controls.

## Troubleshooting decision path

- Agent unavailable? Check service state, local Agent status/diagnostics, host resources, and recent configuration changes.
- Agent healthy but no integration data? Check integration configuration, check logs, source reachability, and required source-side permissions.
- Data visible under an unexpected host? Verify hostname, container metadata, tags, and duplicate collection paths.
- Data absent from the UI? Check time range, account/site, filters, ingestion delay, and whether the relevant product is enabled.

## Exercise and expected result

In a tabletop, plan onboarding one Linux test host and one managed cloud service. Expected: two distinct collection plans, credential handling, validation, owner, and rollback—not a single assumed method.

## Knowledge check

1. Does a green Agent status prove every integration is collecting? **No; validate each check and telemetry source.**
2. Where should API keys live? **In an approved secret-management path, not source control.**
3. What should precede broad rollout? **A limited pilot with measured data quality and rollback.**

## Further reading

- [Agent documentation](https://docs.datadoghq.com/agent/)
- [Agent troubleshooting](https://docs.datadoghq.com/agent/troubleshooting/)
- [Integration configuration](https://docs.datadoghq.com/integrations/)
