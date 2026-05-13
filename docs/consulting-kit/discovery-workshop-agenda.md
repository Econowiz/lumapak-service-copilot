# Discovery Workshop Agenda

## Purpose

This 90-minute workshop helps a fictional LumaPak customer team move from broad AI interest to a prioritized Copilot Studio use-case shortlist. The workshop is designed for a first customer session before implementation.

If the session includes more than six active stakeholder voices, extend the agenda to 120 minutes or split discovery and prioritization into separate meetings.

Reference demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

## Participants

| Role | Why they are needed |
| --- | --- |
| Service lead | Owns dealer support process, escalation rules, and service KPIs. |
| Dealer manager | Represents partner experience, adoption concerns, and external support needs. |
| Quality or compliance owner | Defines validation-sensitive rules, escalation boundaries, and audit expectations. |
| IT or Microsoft 365 admin | Confirms tenant, SharePoint, Power Platform, DLP, and access constraints. |
| Documentation owner | Knows source-document quality, update cadence, and gaps. |
| Support operations | Understands case intake, routing, backlog, and reporting. |

## 90-Minute Structure

| Time | Segment | Goal | Output |
| --- | --- | --- | --- |
| 0-10 min | Context and success definition | Agree why the session exists and what a good pilot proves. | Shared success statement. |
| 10-25 min | Current support workflow | Map how dealers currently find answers, check warranty context, and escalate. | Before-state workflow and pain points. |
| 25-40 min | Knowledge-source review | Identify manuals, error-code tables, warranty rules, escalation documents, and owners. | Source inventory with readiness notes. |
| 40-55 min | Use-case ideation | Generate candidate agent use cases without judging too early. | Raw use-case list. |
| 55-70 min | Risk and governance screen | Flag safety, validation, data access, DLP, and ownership constraints. | Risk notes per candidate. |
| 70-85 min | Prioritization | Score the best candidates with the use-case scorecard. | Shortlist with one pilot candidate. |
| 85-90 min | Next actions | Confirm owners, missing inputs, and timeline for prototype decision. | Action list and decision gate. |

## Discovery Questions

### Business Context

- Which dealer or service questions create the most repeated work today?
- Which answers must be source-backed because of safety, validation, warranty, or compliance?
- Which support interactions create avoidable escalations?
- What would make a first pilot worth funding?

### Current Workflow

- Where does a dealer look first when an error code appears?
- Which documents are trusted, current, and owned?
- Where does warranty context live today?
- What information is required before a service case can be created?
- Which cases must always be escalated to a human?

### Microsoft Readiness

- Which SharePoint sites or libraries contain the relevant documents?
- Are document permissions already aligned with support roles?
- Is Power Platform available in the tenant?
- Are DLP policies already defined for SharePoint, Teams, and Power Automate?
- What environment strategy exists today: dev, test, prod, or ad hoc?

### Adoption

- Which dealer group should pilot first?
- What training would the service team need?
- What would make users trust the agent?
- How will the team report wrong, missing, or outdated answers?

## Workshop Outputs

The workshop should end with:

- A shortlist of 3 to 5 agent use cases.
- One recommended pilot use case.
- Named source owners for each knowledge domain.
- Initial risk classification for each use case.
- A list of missing documents, permissions, or data fields.
- A 30-day plan for pilot scoping and acceptance criteria.

## Recommended Pilot Candidate

For the LumaPak scenario, the strongest first pilot is:

> Source-grounded dealer troubleshooting for recurring LP-700 Series error codes, with structured service-case creation for escalation.

Reason: it has visible business value, manageable scope, clear knowledge sources, low integration dependency, and an obvious trust boundary for validation-sensitive cases.
