# Agent Pattern Library

## Purpose

This pattern library gives workshop participants reusable ways to think about Microsoft Copilot Studio opportunities. Each pattern is intentionally small enough to become a pilot slice before broader platform integration.

Reference demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

## Patterns

| Pattern | When to use | Required sources | Microsoft components | Risk level | LumaPak example |
| --- | --- | --- | --- | --- | --- |
| Source-grounded Q&A | Users ask repeated questions from manuals, policies, or service notes. | Trusted SharePoint documents with owners and versioning. | Copilot Studio, SharePoint knowledge. | Low to medium. Risk depends on source quality. | Explain `E142` from troubleshooting docs with citation. |
| Structured lookup | Users need a known record by serial, customer, order, or case ID. | SharePoint List, Dataverse table, ERP, or API source. | Copilot Studio tool, Power Automate, SharePoint or Dataverse. | Medium. Risk depends on data ownership and permissions. | Future `LookupWarrantyBySerial` flow. |
| Case creation | Users need to turn a conversation into structured intake. | Case schema, required fields, routing rules. | Copilot Studio tool, Power Automate, SharePoint List or Dataverse. | Medium. Risk depends on validation and duplicate handling. | `CreateServiceCase` writes `LP-SVC-2026-0001`. |
| Escalation triage | Users need help deciding when to escalate. | Escalation rules, severity definitions, ownership matrix. | Copilot Studio, SharePoint knowledge, optional case flow. | Medium to high. Risk rises with safety or compliance topics. | Escalate recurring `E142` or validation-sensitive cases. |
| Dealer onboarding | External partners need guided access to procedures and support rules. | Onboarding docs, FAQs, training content, permissions model. | Copilot Studio, SharePoint, Teams or external channel. | Medium. External access must be reviewed. | Guide a new certified dealer through warranty and escalation rules. |
| Documentation-gap analytics | Teams want to identify missing or unclear documentation. | Agent usage logs, unanswered questions, feedback labels. | Copilot Studio analytics, Power BI, SharePoint backlog. | Low to medium. Avoid exposing sensitive prompt content. | Report repeated unanswered service questions to documentation owner. |

## Pattern Selection Guide

Start with source-grounded Q&A when the customer already has trusted documents. Add structured lookup when the question depends on a specific record. Add case creation when the agent must trigger a business process. Add escalation triage when the risk of unsupported answers is meaningful. Add analytics only after users are actively asking enough questions to produce signal.

## LumaPak Recommended Sequence

1. Source-grounded troubleshooting for known LP-700 Series error codes.
2. Service-case creation for recurring or validation-sensitive issues.
3. Structured warranty lookup once the warranty system of record is confirmed.
4. Escalation triage with quality-owner review.
5. Documentation-gap analytics after pilot usage begins.

## Pattern Anti-Patterns

- Do not start with telemetry prediction before the customer has accessible, reliable telemetry.
- Do not expose external dealer access before permissions, DLP, and content ownership are understood.
- Do not let the agent answer validation-sensitive procedures without a human escalation boundary.
- Do not build broad "ask anything" agents when the customer needs source-backed service support.
