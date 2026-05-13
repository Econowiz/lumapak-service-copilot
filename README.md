# LumaPak Service Copilot

LumaPak Service Copilot is a fictional Microsoft Copilot Studio demo project for a Swiss industrial packaging-machine manufacturer. It demonstrates how dealer and service teams could use a source-grounded agent to resolve technical issues, check warranty context, and create structured service cases through Power Automate.

This repository contains the public project artifact. The Microsoft 365 tenant, Copilot Studio environment, SharePoint site, and Power Automate flow are kept private.

Recorded demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

![LumaPak Service Copilot architecture](assets/screenshots/03-architecture.png)

## Status

Recorded v1 demo complete. Phase 2 consulting kit complete in the repo.

The project has a locked data contract, golden demo path, mock knowledge base, seed CSV data, service-case schema, private SharePoint source setup, a Copilot Studio agent, and a working `CreateServiceCase` Power Automate action. The recorded demo proves the v1 path in the Copilot Studio test pane.

Phase 2 does not add new deployed agent features. It packages the customer-engagement layer around the prototype: discovery, use-case scoring, business-case framing, governance, rollout, and repeatable agent patterns.

## What v1 Proves

- Source-grounded technical answers from SharePoint knowledge documents.
- Warranty context for a seeded serial number.
- Structured service-case creation through a simple workflow action.
- One short German exchange for Swiss-market relevance.
- A trust moment where the agent refuses to guess and offers escalation.

## What v1 Will Not Claim

- No real customer data.
- No production deployment.
- No involvement by Online Consulting AG or any real customer.
- No full ERP, CRM, dealer portal, or Azure AI Search integration in v1.
- No claim that the prototype is fully production-compliant.

## Phase 2 Consulting Kit

The demo is intentionally a narrow working slice. It proves the Microsoft stack end to end; Phase 2 shows the discovery, prioritization, governance, and rollout layer around it.

The consulting kit lives in [`docs/consulting-kit/`](docs/consulting-kit/). It contains fictional consulting deliverables for a portfolio prototype:

- [Consulting kit overview](docs/consulting-kit/README.md)
- [Discovery workshop agenda](docs/consulting-kit/discovery-workshop-agenda.md)
- [Use-case scorecard](docs/consulting-kit/use-case-scorecard.md)
- [Business-case one-pager](docs/consulting-kit/business-case-one-pager.md)
- [Governance checklist](docs/consulting-kit/governance-checklist.md)
- [90-day rollout plan](docs/consulting-kit/90-day-rollout-plan.md)
- [Agent pattern library](docs/consulting-kit/agent-pattern-library.md)

## Repository Map

```text
lumapak-service-copilot/
  README.md
  architecture/
    architecture-diagram.mmd
  docs/
    consulting-kit/
      README.md
      discovery-workshop-agenda.md
      use-case-scorecard.md
      business-case-one-pager.md
      governance-checklist.md
      90-day-rollout-plan.md
      agent-pattern-library.md
    implementation-notes.md
    knowledge-base-outline.md
    knowledge-base/
      dealer-escalation-process.md
      lp-700-installation-manual.md
      lp-700-troubleshooting-error-codes.md
      lp-720-sealing-module-service-guide.md
      lp-750-pharmaline-validation-notes.md
      preventive-maintenance-checklist.md
      spare-parts-catalog-2026.md
      warranty-terms-certified-dealers.md
    sharepoint-upload-manifest.md
    tenant-build-runbook.md
  data/
    data-contract.md
    error-codes.csv
    service-cases-schema.md
    spare-parts-catalog.csv
    warranty-lookup.csv
  demo/
    golden-path.md
  assets/
    screenshots/
```

## Canonical Demo Facts

- Product family: `LP-700 Series`
- Models: `LP-700 CartonPro`, `LP-720 SealCheck`, `LP-750 PharmaLine`
- Demo error code: `E142`
- Demo serial number: `LP750-CH-10492`
- Demo spare-part SKU style: `LP-SP-70-BELT-INFEED-300`

## Language Strategy

Project documentation is English-first. The demo includes one German exchange to show Swiss-market readiness without doubling the documentation workload.

## Roadmap

Publish the project documentation package, then optionally create a `project site` project page that links to the recorded demo, case study, and Phase 2 consulting kit. Future product work would start with the structured warranty lookup flow described as a v2 candidate in the scorecard.
