# Cloud and container observability

## Objectives and prerequisites

Plan telemetry for a dynamic workload and identify identity, permissions, and cost risks.

## Collection choices

Cloud integrations commonly use provider APIs and require appropriately scoped cloud permissions. Host/container collection may use the Datadog Agent and platform-specific deployment patterns. These paths can complement each other; avoid duplicate collection and confirm what each path contributes.

For Kubernetes, reason about cluster, node, pod, container, workload, and service identity. Short-lived pods make stable tags and ownership particularly important. Check the current Datadog deployment method and compatibility matrix for your Kubernetes, container runtime, and Agent version.

## Generic rollout algorithm

```text
inventory clusters, accounts, regions, workloads, and owners
select documented collection method for each signal/source
grant only the required cloud/cluster permissions
deploy to a test cluster/account and verify metadata + signal coverage
compare duplicate sources and volume
roll out gradually; monitor Agent health and telemetry spend
```

This is a planning checklist, not a Datadog internal discovery algorithm.

## Exercise and expected result

For a fictitious cluster with web and worker workloads, propose tags `env`, `service`, `team`, `version`, and region; identify one cloud API signal and one Agent-collected signal. Expected: collection paths and permissions are separated, with an explicit overlap check.

## Knowledge check

1. Why do ephemeral workloads need stable service identity? **Otherwise telemetry is fragmented across changing instance names.**
2. Should a cloud integration receive broad administrator privileges by default? **No; follow documented least-privilege requirements.**
3. How detect duplicate metrics? **Compare source paths, tags, counts, and naming before expanding rollout.**

## Further reading

- [Integrations catalog](https://docs.datadoghq.com/integrations/)
- [Kubernetes monitoring](https://docs.datadoghq.com/containers/kubernetes/)
- [Container Agent](https://docs.datadoghq.com/containers/)
- [Agent configuration](https://docs.datadoghq.com/agent/configuration/)
