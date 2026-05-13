# SharePoint Upload Manifest

This manifest prepares the mock source documents and structured lists for SharePoint setup. It is a planning artifact for the private Microsoft tenant, not proof that upload has already happened.

## Target Site

Suggested SharePoint site:

`LumaPak Service Copilot Demo`

## Document Library

Library name:

`Service Knowledge Base`

Upload these files from `docs/knowledge-base/`:

| Upload order | File | Knowledge role |
| --- | --- | --- |
| 1 | `lp-700-troubleshooting-error-codes.md` | Primary source for `E142` and technical answers |
| 2 | `lp-700-installation-manual.md` | Station 3 and infeed-module context |
| 3 | `lp-750-pharmaline-validation-notes.md` | Validation-sensitive escalation and lockout refusal |
| 4 | `warranty-terms-certified-dealers.md` | Warranty lookup interpretation and unknown-serial behavior |
| 5 | `dealer-escalation-process.md` | Service-case creation and escalation rules |
| 6 | `spare-parts-catalog-2026.md` | Spare-part SKU grounding |
| 7 | `preventive-maintenance-checklist.md` | 500-hour maintenance and repeated-jam support |
| 8 | `lp-720-sealing-module-service-guide.md` | SealCheck support and spare-part questions |

Knowledge-source description:

> Mock service and dealer-support documentation for LumaPak AG's LP-700 Series packaging machines. Use this source for error-code explanations, service steps, spare-part references, warranty terms, preventive maintenance, validation-sensitive support rules, and dealer escalation guidance.

## SharePoint Lists

### Warranty Lookup

Source file:

`data/warranty-lookup.csv`

Expected rows:

10 records.

Validation after import:

- `LP750-CH-10492` exists.
- `LP750-CH-10492` has recommended spare part `LP-SP-70-BELT-INFEED-300`.
- `LP720-AT-08977` has no recommended spare part.
- `LP700-DE-10221` has no recommended spare part.
- `LP720-CH-10064` has expired warranty date `2026-03-17`.

### Service Cases

Schema source:

`data/service-cases-schema.md`

Initial state:

Empty list before demo.

Expected first demo row:

`LP-SVC-2026-0001`

## Copilot Studio Knowledge Sources

Add:

- `Service Knowledge Base` document library
- `Warranty Lookup` SharePoint List if available as a knowledge source

Tool-backed lookup remains the canonical warranty path for the demo because it produces deterministic output from `LP750-CH-10492`.

## Upload Verification Checklist

- All eight documents are uploaded.
- File names remain unchanged.
- The `Warranty Lookup` list has 10 rows.
- The `Service Cases` list exists and is empty before the demo.
- The agent can answer `What does error E142 mean on the LP-700?`.
- The agent can answer `Was bedeutet Fehlercode E142 bei der LP-700?`.
- The warranty flow can retrieve `LP750-CH-10492`.
- A screenshot does not expose tenant-private URLs or user details before publishing.
