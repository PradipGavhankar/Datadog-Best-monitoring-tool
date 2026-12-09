# Project 5 — Actionable monitor and SLO design

**Level:** Intermediate/advanced · **Time:** 60–90 minutes · **Mode:** design or sandbox

## Prerequisites

Review [Monitor design and SLO reasoning](../../06-Monitors-and-SLOs/lessons/monitor-design-and-slos.md). Use a training account if creating resources.

## Steps

1. Define a fictitious checkout availability SLI, event population, target, and measurement window.
2. Explain how success/failure events are counted and what exclusions require approval.
3. Draft one symptom monitor with scope, evaluation rationale, owner, notification, and response steps.
4. State missing-data and maintenance behavior to validate in the product.
5. Simulate healthy, degraded, low-traffic, and no-telemetry scenarios on paper.
6. Have a peer judge whether the notification is actionable.

## Expected result

An SLO definition and monitor design with documented assumptions, owner, and test cases. Do not claim a target is an organizational commitment without approval.

## Cleanup

Delete only resources created for this exercise in the sandbox; check whether monitors/SLOs are shared before removal.

## Troubleshooting

If the SLI denominator is unclear, stop and define eligible events with service owners. If alerts flap, review window, traffic, and missing-data behavior rather than adding arbitrary delays.

### 📌 Author
[](https://github.com/PradipGavhankar/Apna-DevOps-Roadmap-Terraform-se-Ansible-tak/blob/main/02-Terraform-PreRequisites-Basics-%E0%A4%9F%E0%A5%87%E0%A4%B0%E0%A4%BE%E0%A4%AB%E0%A5%89%E0%A4%B0%E0%A5%8D%E0%A4%AE-%E0%A4%AC%E0%A4%BF%E0%A4%B8%E0%A4%BF%E0%A4%95%E0%A5%8D%E0%A4%B8/README.md#-author)
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*
