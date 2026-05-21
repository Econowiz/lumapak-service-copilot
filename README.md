# LumaPak Service Copilot

LumaPak Service Copilot models a Microsoft Copilot Studio engagement for a Swiss industrial packaging-machine manufacturer. It shows how dealer and service teams can resolve technical issues, check warranty context, and create structured service cases through Power Automate.

This repository contains documentation, sample data, and scenario assets. The Microsoft 365 tenant, Copilot Studio environment, SharePoint site, and Power Automate flow are kept private.

Recorded walkthrough: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

![LumaPak Service Copilot architecture](assets/screenshots/03-architecture.png)

## Status

Recorded support path complete. Consulting kit complete in the repo.

The project has a locked data contract, source-grounded knowledge base, seed CSV data, service-case schema, private SharePoint source setup, a Copilot Studio agent, and a working `CreateServiceCase` Power Automate action. The recorded walkthrough proves the first support path in the Copilot Studio test pane.

The consulting kit packages the customer-engagement layer around the agent: discovery, use-case scoring, business-case framing, governance, rollout, and repeatable agent patterns.

## What The Support Path Proves

- Source-grounded technical answers from SharePoint knowledge documents.
- Warranty context for a seeded serial number.
- Structured service-case creation through a simple workflow action.
- One short German exchange for Swiss-market relevance.
- A trust moment where the agent refuses to guess and offers escalation.

## Scope Boundary

The repo uses a fictional scenario and seed data. It does not include real customer data, tenant-private identifiers, a production deployment, or involvement by Online Consulting AG or any real customer. ERP, CRM, dealer portal, and Azure AI Search integration are treated as roadmap decisions, not implemented scope.

## Consulting Kit

The recorded path proves the Microsoft stack end to end. The consulting kit documents the discovery, prioritization, governance, and rollout artifacts that would surround a customer engagement.

The consulting kit lives in [`docs/consulting-kit/`](docs/consulting-kit/). It contains the customer-facing delivery artifacts for the scenario:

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

## Canonical Support Facts

- Product family: `LP-700 Series`
- Models: `LP-700 CartonPro`, `LP-720 SealCheck`, `LP-750 PharmaLine`
- Tested error code: `E142`
- Tested serial number: `LP750-CH-10492`
- Spare-part SKU style: `LP-SP-70-BELT-INFEED-300`

## Language Strategy

Project documentation is English-first. The recorded path includes one German exchange to show Swiss-market readiness without doubling the documentation workload.

## Roadmap

Future product work would start with the structured warranty lookup flow described as the next candidate in the scorecard.
