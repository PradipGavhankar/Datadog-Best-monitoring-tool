# Project 1 — Service observability blueprint

**Level:** Beginner · **Time:** 45–60 minutes · **Mode:** tabletop; no account required

## Prerequisites

Read Modules 00–01. Use only this fictional service: `shop-api`, team `checkout`, environments `dev` and `prod`.

## Steps

1. Draw the user request path: browser → `shop-api` → `inventory-api` → database.
2. Define service tags: `service`, `env`, `version`, `team`, `region`.
3. List two user-facing SLIs (availability and latency) and the telemetry needed for each.
4. Add one useful log event and one deployment event.
5. Identify privacy risks and excluded fields; never include email, credentials, or payment values.
6. Write a rollout/ownership checklist and one unresolved instrumentation question.

## Expected result

A one-page architecture sketch and telemetry inventory with signal, purpose, owner, safe dimensions, and known gaps.

## Cleanup

No Datadog resources are created. Delete or retain the local notes under your team's normal documentation policy.

## Troubleshooting

If a requirement cannot be measured, record the missing source/instrumentation instead of inventing a metric. If teams disagree on tag names, agree a canonical schema before collecting data.

### 📌 Author
[](https://github.com/PradipGavhankar/Apna-DevOps-Roadmap-Terraform-se-Ansible-tak/blob/main/02-Terraform-PreRequisites-Basics-%E0%A4%9F%E0%A5%87%E0%A4%B0%E0%A4%BE%E0%A4%AB%E0%A5%89%E0%A4%B0%E0%A5%8D%E0%A4%AE-%E0%A4%AC%E0%A4%BF%E0%A4%B8%E0%A4%BF%E0%A4%95%E0%A5%8D%E0%A4%B8/README.md#-author)
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*
