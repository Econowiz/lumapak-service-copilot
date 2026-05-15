# Use-Case Scorecard

## Purpose

This scorecard helps decide which LumaPak AI agent ideas should be built first. It prevents the engagement from chasing impressive but low-readiness ideas before the customer has the source quality, governance, and adoption base to support them.

Reference demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

## Scoring Model

Each use case is scored from 1 to 5 across five dimensions.

| Dimension | Weight | What it measures |
| --- | ---: | --- |
| Business value | 30% | Time saved, escalation reduction, downtime impact, or quality of service improvement. |
| Copilot Studio feasibility | 25% | Fit with Copilot Studio, SharePoint knowledge, Power Automate, and Microsoft 365 patterns. |
| Data readiness | 20% | Availability, quality, ownership, and structure of documents or business data. |
| Governance risk | 15% | Safety, validation, compliance, access, and audit complexity. Higher score means lower unmanaged risk. |
| Adoption readiness | 10% | Clarity of users, training path, change impact, and operational ownership. |

Weighted score:

```text
(business value * 0.30)
+(Copilot Studio feasibility * 0.25)
+(data readiness * 0.20)
+(governance risk * 0.15)
+(adoption readiness * 0.10)
```

## 1-5 Definitions

### Business Value

| Score | Definition |
| --- | --- |
| 1 | Nice-to-have convenience with unclear operational impact. |
| 2 | Some time savings, but low volume or weak pain. |
| 3 | Clear productivity gain for one team or repeated workflow. |
| 4 | High-volume support or service process with measurable time and escalation impact. |
| 5 | Direct impact on downtime, regulated operations, customer SLA, or revenue protection. |

### Copilot Studio Feasibility

| Score | Definition |
| --- | --- |
| 1 | Requires custom application architecture outside the Microsoft agent stack. |
| 2 | Possible, but depends on heavy custom connectors or uncertain integration. |
| 3 | Fits Copilot Studio with moderate Power Automate or SharePoint work. |
| 4 | Strong fit for SharePoint knowledge, agent instructions, and one or two flows. |
| 5 | Direct fit for Copilot Studio and Microsoft 365 with minimal custom engineering. |

### Data Readiness

| Score | Definition |
| --- | --- |
| 1 | Source data is missing, stale, unowned, or not accessible. |
| 2 | Useful data exists, but ownership or quality is unclear. |
| 3 | Core sources exist and can support a pilot after cleanup. |
| 4 | Sources are current, owned, permissioned, and mostly structured. |
| 5 | Sources are high quality, governed, versioned, and ready for automation. |

### Governance Risk

| Score | Definition |
| --- | --- |
| 1 | High-risk process with unclear legal, safety, or compliance controls. |
| 2 | Risk is manageable only with significant human review or policy work. |
| 3 | Risk is clear and can be controlled through instructions, citations, and escalation. |
| 4 | Low to moderate risk with established policies and source ownership. |
| 5 | Low-risk support process with strong access control and audit path. |

### Adoption Readiness

| Score | Definition |
| --- | --- |
| 1 | No clear user group, owner, or workflow entry point. |
| 2 | User group exists, but change impact and ownership are unclear. |
| 3 | Clear users and owner, moderate training required. |
| 4 | Clear users, owner, adoption path, and feedback loop. |
| 5 | Strong pull from users with a ready champion and operational KPI. |

## Decision Rule

| Weighted score | Recommendation |
| ---: | --- |
| 4.0 to 5.0 | Build now. Strong pilot candidate. |
| 3.2 to 3.9 | Design next. Validate missing sources or governance details first. |
| 2.4 to 3.1 | Defer. Useful idea, but not ready for first pilot. |
| Below 2.4 | Reject for now. Revisit only if business context changes. |

Override rule: any use case with unresolved safety, validation, personal data, or compliance risk cannot be "Build now" until that risk has an owner and control path.

## Worked Examples

| Use case | Business value | Feasibility | Data readiness | Governance risk | Adoption readiness | Weighted score | Decision |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Dealer troubleshooting agent | 4 | 5 | 4 | 4 | 4 | 4.30 | Build now |
| Structured warranty lookup flow | 4 | 4 | 3 | 4 | 3 | 3.75 | Design next |
| Service-case creation | 4 | 5 | 4 | 4 | 4 | 4.30 | Build now, proven in the recorded path |
| Validation-sensitive escalation assistant | 5 | 4 | 4 | 2 | 3 | 3.95 | Design next with quality owner |
| Predictive maintenance from telemetry | 5 | 2 | 1 | 3 | 3 | 2.95 | Defer |

## Why These Scores Matter

### Dealer Troubleshooting Agent

This is the strongest pilot use case. It uses existing manuals and error-code documentation, supports high-volume dealer questions, and can be governed through source citations and escalation rules.

### Structured Warranty Lookup Flow

This is a strong v2 candidate. It has clear business value, but the customer must confirm the system of record, data ownership, update frequency, and permission model before it becomes a production-grade flow.

### Service-Case Creation

This is already proven in the recorded support path through the `CreateServiceCase` flow. In production, it should generate IDs dynamically, validate fields, and integrate with the customer's case-management system.

### Validation-Sensitive Escalation Assistant

This is high value but governance-constrained. It should not recommend actions directly for validation lockouts. Its best first version is an escalation assistant that gathers evidence and routes the issue to site quality or second-level support.

### Predictive Maintenance From Telemetry

This may become valuable later, but it needs machine telemetry, integration architecture, data-quality review, and a clearer operating model. It should not be the first Copilot Studio pilot.
