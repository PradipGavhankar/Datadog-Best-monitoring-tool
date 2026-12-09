# Datadog Observability Learning Roadmap

> A practical, team-shareable path from first telemetry to operating Datadog as an observability practitioner.

This repository is a self-paced course for engineers, SREs, platform teams, administrators, and technical leaders. It teaches how to reason about observability and how to use Datadog to collect, correlate, explore, alert on, and govern telemetry. It is a learning guide, not a substitute for your organization's production runbooks or Datadog account-specific documentation.

## Learning outcomes

By the end, you should be able to:

- Explain metrics, logs, traces, events, tags, service identity, and telemetry correlation.
- Plan a safe Agent/integration rollout and validate what is actually being collected.
- Build useful metric queries, dashboards, log searches, and traces investigations.
- Design actionable monitors and SLOs while controlling alert noise.
- Use synthetic tests, RUM, cloud/container telemetry, and security products where enabled.
- Automate repeatable configuration using APIs or Terraform with least privilege.
- Troubleshoot missing, misleading, delayed, or unexpectedly costly telemetry.

## Course map

| Order | Module | Focus |
|---|---|---|
| 00 | [Foundations](./00-Foundations/README.md) | Observability, signals, and investigation habits |
| 01 | [Data model](./01-Data-Model/README.md) | Tags, entities, cardinality, and useful context |
| 02 | [Agent and integrations](./02-Agent-and-Integrations/README.md) | Collection architecture, setup, and validation |
| 03 | [Metrics and dashboards](./03-Metrics-and-Dashboards/README.md) | Metric types, queries, visualization, and dashboard design |
| 04 | [Log management](./04-Log-Management/README.md) | Collection, parsing, search, pipelines, and retention |
| 05 | [APM and tracing](./05-APM-and-Tracing/README.md) | Instrumentation, distributed traces, and correlation |
| 06 | [Monitors and SLOs](./06-Monitors-and-SLOs/README.md) | Alert design, notification quality, and reliability objectives |
| 07 | [Digital experience](./07-Digital-Experience/README.md) | Synthetic monitoring and RUM |
| 08 | [Cloud and containers](./08-Cloud-and-Containers/README.md) | Infrastructure, Kubernetes, and cloud integrations |
| 09 | [Security monitoring](./09-Security-Monitoring/README.md) | Security telemetry, detection, and safe operations |
| 10 | [API and automation](./10-API-and-Automation/README.md) | REST API, Terraform, and configuration as code |
| 11 | [Governance and cost](./11-Governance-and-Cost/README.md) | Ownership, access, retention, and spend control |
| 12 | [Troubleshooting](./12-Troubleshooting/README.md) | A repeatable investigation method |
| 13 | [Hands-on projects](./13-Projects/README.md) | Six guided, fictitious-data labs |
| 14 | [Interview preparation](./14-Interview-Preparation/README.md) | Questions, sample answers, practical assessment |
| — | [Glossary](./Glossary/README.md) · [Snaps](./Snaps/README.md) · [Resources](./Resources/README.md) | Reference material and visual capture plan |

Each module README gives the lesson order. Lesson files include objectives, prerequisites, worked examples, practice, expected results, troubleshooting, knowledge checks, and official further reading. The six labs have their own prerequisites, steps, result criteria, cleanup, and troubleshooting.

## Suggested study plans

- **Team foundations (2 hours):** Modules 00–03, then Project 1.
- **Operations/SRE (1–2 weeks):** Modules 00–08 and 11–13; complete Projects 1–5.
- **Platform/administrator (2–3 weeks):** All modules; complete all projects and the interview rubric.
- **Daily practice:** Pick one service and follow a request through a dashboard, monitor, trace, and related logs. Document what you can prove and what remains a hypothesis.

Use the course with a Datadog sandbox or a training account if available. A Datadog subscription, feature entitlement, account permissions, region, Agent version, and cloud provider can change which screens, products, limits, and steps are available. Confirm these in your own account and current official docs before applying anything to production.

## Safe-use rules

1. Use synthetic data, a sandbox, or an explicitly approved non-production target for labs.
2. Never paste API/application keys, customer data, private URLs, or sensitive logs into this repository.
3. Treat monitor, retention, sampling, and Agent changes as operational changes: review, test, communicate, and roll back deliberately.
4. Examples use placeholders such as `https://api.<DD_SITE>` and `YOUR_API_KEY`; they are not executable credentials.
5. No live Datadog account has been accessed or changed to create this course.

## Accuracy and scope

Datadog documentation is the authority for product behavior. Links point to official Datadog documentation and may be updated by Datadog. Product availability, pricing, retention, limits, UI labels, and configuration capabilities can vary by plan, account, region, integration, or release. The security module is an operations learning overview, not a security audit or legal/compliance advice. Algorithms in the lessons are generic decision procedures, not claims about Datadog's internal implementation.

## Contributing / team use

Fork or copy the course for internal learning; add your team's approved service examples without secrets or personal data. When editing product details, link the exact official documentation page and label anything that is plan-, region-, or version-dependent. Do not add screenshots unless captured from an authorized account and reviewed for sensitive information.

### 📌 Author
[](https://github.com/PradipGavhankar/Apna-DevOps-Roadmap-Terraform-se-Ansible-tak/blob/main/02-Terraform-PreRequisites-Basics-%E0%A4%9F%E0%A5%87%E0%A4%B0%E0%A4%BE%E0%A4%AB%E0%A5%89%E0%A4%B0%E0%A5%8D%E0%A4%AE-%E0%A4%AC%E0%A4%BF%E0%A4%B8%E0%A4%BF%E0%A4%95%E0%A5%8D%E0%A4%B8/README.md#-author)
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*
