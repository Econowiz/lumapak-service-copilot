# LumaPak Service Copilot

LumaPak Service Copilot is a fictional Microsoft Copilot Studio demo project for a Swiss industrial packaging-machine manufacturer. It demonstrates how dealer and service teams could use a Teams-accessible agent, grounded in SharePoint documentation, to resolve technical issues, check warranty status, and create structured service cases through Power Automate.

This repository contains the public project artifact. The Microsoft 365 tenant, Copilot Studio environment, SharePoint site, and Power Automate flows are kept private.

## Status

Phase 1: execution foundation complete.

The project now has a locked data contract, golden demo path, mock knowledge base, seed CSV data, and service-case schema before any Microsoft tenant artifacts are created. This keeps the source documents, CSV data, SharePoint Lists, Power Automate actions, demo script, and case study aligned.

## What v1 Will Prove

- Source-grounded technical answers from SharePoint knowledge documents.
- A warranty or serial-number lookup backed by structured data.
- Structured service-case creation through a simple workflow action.
- One short German exchange for Swiss-market relevance.
- A trust moment where the agent refuses to guess and offers escalation.

## What v1 Will Not Claim

- No real customer data.
- No production deployment.
- No involvement by Online Consulting AG or any real customer.
- No full ERP, CRM, dealer portal, or Azure AI Search integration in v1.
- No claim that the prototype is fully production-compliant.

## Repository Map

```text
lumapak-service-copilot/
  README.md
  architecture/
    architecture-diagram.mmd
  docs/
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

Use `docs/tenant-build-runbook.md`, `docs/sharepoint-upload-manifest.md`, and `docs/implementation-notes.md` to build the private Microsoft tenant demo.
