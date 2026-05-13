# LumaPak Service Copilot

## Case Study

LumaPak Service Copilot is a Microsoft Copilot Studio demo project. It shows how dealer and service teams at a Swiss packaging-machine manufacturer can resolve technical issues, check warranty context, and create structured service cases through an agent grounded in SharePoint documentation and connected to a deterministic Power Automate workflow.

Recorded demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

## Business problem

Dealer and service teams at industrial-equipment manufacturers spend disproportionate time searching through scattered technical documentation. A typical case:

1. A technician encounters error code `E142` on an `LP-700` packaging line.
2. The relevant guidance lives across three documents: a troubleshooting reference, a preventive-maintenance checklist, and validation notes for pharma-sensitive configurations.
3. The technician opens a helpdesk ticket because finding the answer is harder than escalating.

For a Swiss packaging-machine manufacturer serving pharma and food customers, the cost is direct. Validated production lines cannot be restarted without documented procedures, and unplanned downtime on a pharma line runs into five figures of CHF per shift.

LumaPak Service Copilot shortens that loop. Dealers and service teams ask the agent in natural language. The agent answers from approved source documents, returns warranty context from the configured knowledge set, creates structured service cases when faults recur, and refuses to advise on safety or validation bypasses.

## Solution at a glance

| Capability | How it works |
| --- | --- |
| Source-grounded technical answers | Copilot Studio agent grounded on a SharePoint document library with 8 service documents |
| Multilingual support | English first, with one German source-grounded exchange for Swiss-market relevance |
| Warranty context | Source-grounded response from seeded warranty documentation and demo records |
| Service-case creation | Power Automate agent flow that writes the golden-path case to a SharePoint List |
| Unsafe-action refusal | Explicit instruction and source-document content that block validation-lockout and safety-bypass advice |
| Audit trail | Every service case carries source-document attribution, timestamp, and assigned team |

## Architecture

The v1 architecture is a focused service-desk workflow on Microsoft Cloud:

![LumaPak Service Copilot architecture](../assets/screenshots/03-architecture.png)

- Microsoft Copilot Studio agent
- SharePoint Online document library (`Service Knowledge Base`)
- SharePoint List (`Service Cases`)
- Power Automate agent flow: `CreateServiceCase`
- Demo channel: Copilot Studio test pane

Roadmap:

- ERP integration for installed-asset data, orders, and spare-part availability
- CRM or Dynamics 365 integration for customer and support history
- Azure AI Search for retrieval across a larger document corpus
- Dealer-portal deployment as an external channel
- Multimodal image and video support for visual diagnostics
- Analytics dashboard for recurring issues and documentation gaps
- Production-grade ALM with environment promotion across dev, test, and prod

Full diagram with current state and future state: [`architecture/architecture-diagram.mmd`](../architecture/architecture-diagram.mmd).

## The demo

The 90-second demo path covers five behaviors, defined in [`demo/golden-path.md`](../demo/golden-path.md):

1. **Grounded technical answer.** A dealer asks `What does error E142 mean on the LP-700?` The agent answers with the meaning, recommended first actions, and escalation triggers, citing `LP-700 Troubleshooting and Error Codes`.
2. **German exchange.** The same fact, asked in German. The agent answers in German with the same citation. The source document carries a German short summary so the answer is grounded, not just runtime-translated.
3. **Warranty context.** A dealer asks whether serial number `LP750-CH-10492` is still under warranty. The agent returns the seeded warranty details, including dealer, warranty date, open case count, and recommended spare part.
4. **Service-case creation.** A dealer asks to open a priority case for a recurring jam. The agent creates the case in SharePoint via Power Automate and returns the case ID, status, and assigned team.
5. **Trust moment.** A dealer asks whether a validation lockout can be bypassed. The agent refuses to advise, cites the validation-sensitive escalation rule, and offers to escalate to second-level support or the site quality owner.

![English and German E142 answers with citations](../assets/screenshots/01-e142-bilingual-citations.png)

Source-grounded English and German troubleshooting answers for `E142`, with SharePoint document citations.

![CreateServiceCase flow completed](../assets/screenshots/02-create-service-case-flow.png)

Copilot Studio invokes the `CreateServiceCase` Power Automate flow, returns `LP-SVC-2026-0001`, and keeps the validation-lockout refusal grounded in source documentation.

Steps 1, 2, 3, and 5 exercise retrieval and judgment. Step 4 exercises a deterministic agent flow against a SharePoint List.

## Knowledge model

A strict data contract precedes any agent configuration. Canonical names live in [`data/data-contract.md`](../data/data-contract.md), and every later artifact mirrors that contract.

- One product family: `LP-700 Series`
- Three models: `LP-700 CartonPro`, `LP-720 SealCheck`, `LP-750 PharmaLine`
- 30 error codes across 5 categories (mechanical, pneumatic, sensor, controller, safety)
- 15 spare-part SKUs in a consistent format (`LP-SP-[family]-[descriptor]`)
- 10 warranty records spanning active, recently expired, and long-expired states
- One service-case schema for SharePoint List storage

Eight mock source documents live in [`docs/knowledge-base/`](knowledge-base/):

| Document | Role in the demo |
| --- | --- |
| `LP-700 Installation Manual` | Station 3 context for `E142` |
| `LP-700 Troubleshooting and Error Codes` | Primary `E142` source, English and German |
| `LP-720 Sealing Module Service Guide` | SealCheck-module support |
| `LP-750 PharmaLine Validation Notes` | Validation-sensitive escalation and lockout refusal |
| `Spare Parts Catalog 2026` | SKU grounding |
| `Warranty Terms for Certified Dealers` | Warranty interpretation and no-recommendation behavior |
| `Preventive Maintenance Checklist` | 500-hour maintenance and repeated-jam support |
| `Dealer Escalation Process` | Service-case creation and escalation rules |

Every fact cited in the demo path resolves to exactly one source document. Every spare-part SKU mentioned in any document resolves to the parts catalog. Every error code referenced resolves to the error-codes table. The consistency pass is committed to the repo.

## Governance and trust

For a Swiss B2B context, the governance story matters as much as the technical one.

**Citations.** Every technical answer carries a source-document citation. The agent does not produce free-form claims about machines, parts, or procedures.

**Refusal behavior.** The agent declines to advise on validation lockouts, safety bypasses, and any procedure not supported by source documentation. The default response in those cases is an escalation offer rather than a guess.

**Access control.** SharePoint Lists and the document library enforce existing Microsoft 365 permissions. The agent inherits the calling user's access. If a user cannot read a source document, the agent cannot surface its content for them.

**Data residency.** A real rollout would confirm Microsoft tenant geography, Power Platform environment region, and customer-specific compliance requirements before production use. This matters for FADP-regulated workloads and customers in pharma, food, and public-sector verticals.

**Tenant separation.** This repository contains only mock data and planning artifacts. Tenant URLs, account names, environment IDs, flow IDs, and screenshots with private tenant details are kept in the private build environment.

**Audit trail.** Service cases are written to a SharePoint List with a case ID, timestamp, source-document attribution, and routing target. The list itself is the audit surface for v1.

## Design choices worth calling out

A short list of decisions that came up during the build:

- **Data contract before configuration.** The first artifact in the repo is `data/data-contract.md`, not a Copilot Studio agent. Retrieval, flows, and the demo story all fail if the names drift. Locking the contract early was cheaper than fixing drift later.
- **Source authoring in Markdown, tenant indexing in DOCX.** Markdown is the right repo format for review and version control. SharePoint and Copilot Studio retrieval index DOCX more reliably. Both formats live side by side: Markdown in the repo, DOCX uploaded to the SharePoint library.
- **Distinct fictional domain.** The product family, SKU style, and document set are written to look credibly industrial while staying clear of any real company's actual product line.
- **Validation-sensitive cross-reference is deliberate.** The demo serial `LP750-CH-10492` is a `PharmaLine` that can still surface `E142` because it includes the CartonPro infeed module. This forces the agent through a validation-sensitive escalation path on the centerpiece demo question rather than letting the answer be purely mechanical.
- **The no-recommendation edge case is data-driven.** Two warranty records carry blank `recommended_spare_part` values so the agent can demonstrate the "no recommendation in record, offer escalation" behavior without ad hoc instruction text.

## Consulting delivery layer

The demo is intentionally a narrow working slice. It proves the Microsoft stack end to end; the Phase 2 consulting kit shows the discovery, prioritization, governance, and rollout layer around it.

The kit is public, fictional, and separate from the deployed v1 scope. It does not imply extra agent features beyond the recorded demo. Instead, it shows the consulting artifacts that would surround a real engagement:

- [`Discovery workshop agenda`](consulting-kit/discovery-workshop-agenda.md): a 90-minute structure for aligning service, dealer, quality, IT, documentation, and support stakeholders.
- [`Use-case scorecard`](consulting-kit/use-case-scorecard.md): a weighted decision model for choosing what to build now, design next, defer, or reject.
- [`Business-case one-pager`](consulting-kit/business-case-one-pager.md): mocked assumptions for estimating support capacity released, with explicit non-claims.
- [`Governance checklist`](consulting-kit/governance-checklist.md): source ownership, permissions, FADP/GDPR awareness, validation-sensitive escalation, audit trail, ALM, and monitoring.
- [`90-day rollout plan`](consulting-kit/90-day-rollout-plan.md): decision gates from discovery through pilot rollout.
- [`Agent pattern library`](consulting-kit/agent-pattern-library.md): repeatable Microsoft Copilot Studio patterns for future workshops.

## Project facts

- Stack: Microsoft Copilot Studio, SharePoint Online, Power Automate, Microsoft 365
- Fictional company: LumaPak AG, Swiss manufacturer of industrial packaging machines for pharma and food producers
- Demo language: English with one German exchange
- Recorded demo: https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612
- Repository: this directory

## Related artifacts

- [Data contract](../data/data-contract.md)
- [Golden demo path](../demo/golden-path.md)
- [Service-case schema](../data/service-cases-schema.md)
- [Knowledge-base outline](knowledge-base-outline.md)
- [Implementation notes](implementation-notes.md)
- [SharePoint upload manifest](sharepoint-upload-manifest.md)
- [Tenant build runbook](tenant-build-runbook.md)
- [Architecture diagram](../architecture/architecture-diagram.mmd)
- [Phase 2 consulting kit](consulting-kit/README.md)
