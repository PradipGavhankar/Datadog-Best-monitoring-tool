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
[](https://github.com/PradipGavhankar/Apna-DevOps-Roadmap-Terraform-se-Ansible-tak/blob/main/02-Terraform-PreRequisites-Basics-%E0%A4%9F%E0%A5%87%E0%A4%B0%E0%A4%BE%E0%A4%AB%E0%A5%89%E0%A4%B0%E0%A5%8D%E0%A4%AE-%E0%A4%AC%E0%A4%BF%E0%A4%B8%E0%A4%BF%E0%A4%95%E0%A5%8D%E0%A4%B8/README.md#-author)
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*
