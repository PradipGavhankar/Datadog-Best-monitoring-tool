# Project 2 — Host and integration onboarding plan

**Level:** Beginner/intermediate · **Time:** 60 minutes · **Mode:** sandbox or tabletop

## Prerequisites

Review [Agent and integration lifecycle](../../02-Agent-and-Integrations/lessons/agent-integration-lifecycle.md). Use a disposable test host only if you have explicit authorization and approved credentials.

## Steps

1. Choose one supported test platform and one integration from current official docs.
2. Record account site, data source, owner, required network path, permissions, and expected telemetry.
3. Write down how keys will be delivered securely; do not copy credentials into notes.
4. Define pilot scope, validation queries, rollback, and data-volume review.
5. In a sandbox, follow the current vendor installation steps and check Agent/integration health.
6. Confirm the host identity, tags, timestamps, expected signals, and no duplicate collection.

## Expected result

A reviewed onboarding record plus evidence that the authorized sandbox source sends the intended signal. Tabletop alternative: the complete plan with explicit validation criteria.

## Cleanup

Remove test-only integration/configuration using the platform's documented uninstall/rollback method; revoke temporary credentials and verify the host is no longer sending test data.

## Troubleshooting

Use the platform-specific [Agent troubleshooting guide](https://docs.datadoghq.com/agent/troubleshooting/). Verify site/region and permissions before reinstalling. Never expose a key in command output or issue reports.

### 📌 Author
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*
