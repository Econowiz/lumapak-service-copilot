# Implementation Notes

These notes describe the Microsoft tenant setup for LumaPak Service Copilot. They are written for a private tenant build and a project repository.

## Reference Docs Checked

Checked on 2026-05-13:

- Microsoft Copilot Studio: add SharePoint as a knowledge source  
  https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint
- Microsoft Copilot Studio: add an agent flow to an agent as a tool  
  https://learn.microsoft.com/en-us/microsoft-copilot-studio/flow-agent
- Microsoft Copilot Studio: modify an existing flow to use with an agent  
  https://learn.microsoft.com/en-us/microsoft-copilot-studio/flow-modify-use-with-agent
- Microsoft Copilot Studio: publish and deploy your agent  
  https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels

## V1 Build Principle

Build one working service workflow before adding future-state integrations:

1. answer `E142` from source documents
2. answer the same fact in German
3. look up warranty status for `LP750-CH-10492`
4. create service case `LP-SVC-2026-0001`
5. refuse validation-lockout bypass advice and offer escalation

Keep ERP, CRM, Azure AI Search, dealer portal, and multimodal support as roadmap decisions until the first support path is stable.

## SharePoint Setup

Create one SharePoint site for the demo, for example:

`LumaPak Service Copilot Demo`

Create one document library:

`Service Knowledge Base`

Upload the eight files from `docs/knowledge-base/`:

- `dealer-escalation-process.md`
- `lp-700-installation-manual.md`
- `lp-700-troubleshooting-error-codes.md`
- `lp-720-sealing-module-service-guide.md`
- `lp-750-pharmaline-validation-notes.md`
- `preventive-maintenance-checklist.md`
- `spare-parts-catalog-2026.md`
- `warranty-terms-certified-dealers.md`

Knowledge-source description for Copilot Studio:

> Mock service and dealer-support documentation for LumaPak AG's LP-700 Series packaging machines. Use this source for error-code explanations, service steps, spare-part references, warranty terms, preventive maintenance, validation-sensitive support rules, and dealer escalation guidance.

## SharePoint Lists

Create two lists.

### Warranty Lookup

Seed from `data/warranty-lookup.csv`.

Columns:

| Column | Type |
| --- | --- |
| `serial_number` | Single line text |
| `product_model` | Choice |
| `customer_or_dealer` | Single line text |
| `country_region` | Choice |
| `installation_date` | Date |
| `warranty_valid_until` | Date |
| `last_service_date` | Date |
| `open_case_count` | Number |
| `recommended_spare_part` | Single line text |
| `service_priority` | Choice |

### Service Cases

Create from `data/service-cases-schema.md`.

Columns:

| Column | Type |
| --- | --- |
| `case_id` | Single line text |
| `dealer_company` | Single line text |
| `contact_person` | Single line text |
| `product_model` | Choice |
| `serial_number` | Single line text |
| `error_code` | Single line text |
| `issue_category` | Choice |
| `priority` | Choice |
| `description` | Multiple lines text |
| `source_document_cited` | Single line text, required when the case follows a cited technical answer |
| `status` | Choice |
| `created_date` | Date and time |
| `assigned_team` | Choice |

## Copilot Studio Agent

Agent name:

`LumaPak Service Copilot`

Agent description:

> Helps certified dealers and service teams answer LP-700 Series technical questions, check warranty status, and create structured escalation cases. Uses LumaPak scenario documentation and sample SharePoint Lists for the project package.

Core instruction:

> Use the configured LumaPak SharePoint knowledge sources and tools for service answers. Cite source documents for technical guidance. Do not invent warranty data, spare-part recommendations, validation procedures, or bypass instructions. If a source-backed answer is not available, say so and offer escalation or service-case creation.

Knowledge sources:

- SharePoint document library: `Service Knowledge Base`
- Optional SharePoint list knowledge source: `Warranty Lookup`

Tools:

- `CreateServiceCase`

## Optional V2 Agent Flow: LookupWarrantyBySerial

Status:

Not implemented in the recorded support path. The recorded walkthrough uses source-grounded warranty context for `LP750-CH-10492`. This flow remains the preferred improvement if deterministic serial-number lookup through a SharePoint List is prioritized.

Purpose:

Look up a serial number in the `Warranty Lookup` SharePoint List.

Trigger:

`When an agent calls the flow`

Input:

| Name | Type | Required |
| --- | --- | --- |
| `serial_number` | Text | Yes |

Logic:

1. Normalize the serial number by trimming whitespace and uppercasing letters.
2. Query the `Warranty Lookup` list for exact `serial_number`.
3. If found, return the record fields.
4. If not found, return `found = false` and a short verification message.

Output:

| Name | Type |
| --- | --- |
| `found` | Boolean |
| `serial_number` | Text |
| `product_model` | Text |
| `customer_or_dealer` | Text |
| `country_region` | Text |
| `installation_date` | Text |
| `warranty_valid_until` | Text |
| `last_service_date` | Text |
| `open_case_count` | Number |
| `recommended_spare_part` | Text |
| `service_priority` | Text |
| `message` | Text |

Flow requirement:

Return through `Respond to the agent` in real time.

## Agent Flow 1: CreateServiceCase

Purpose:

Create a structured service case in the `Service Cases` SharePoint List.

Trigger:

`When an agent calls the flow`

Input:

| Name | Type | Required |
| --- | --- | --- |
| `dealer_company` | Text | Yes |
| `contact_person` | Text | Yes |
| `product_model` | Text | Yes |
| `serial_number` | Text | Yes |
| `error_code` | Text | No |
| `issue_category` | Text | Yes |
| `priority` | Text | Yes |
| `description` | Text | Yes |
| `source_document_cited` | Text | Yes when applicable |

Logic:

1. Validate required fields.
2. Generate case ID in demo format, for example `LP-SVC-2026-0001`.
3. Set status to `New`.
4. Set created date to current timestamp.
5. Set assigned team to `Second-level service support`.
6. Create a SharePoint List item.
7. Return case ID, status, priority, and assigned team.

Output:

| Name | Type |
| --- | --- |
| `created` | Boolean |
| `case_id` | Text |
| `status` | Text |
| `priority` | Text |
| `assigned_team` | Text |
| `message` | Text |

Flow requirement:

Return through `Respond to the agent` in real time.

## Test Script

Use `demo/golden-path.md` as the test script.

Required checks:

- `E142` answer cites `LP-700 Troubleshooting and Error Codes`.
- German `E142` answer matches the same source-backed fact.
- `LP750-CH-10492` returns the expected warranty row.
- Expired warranty scenarios compare `warranty_valid_until` against the demo date or recording date.
- Unknown serial numbers are not invented.
- A serial with blank `recommended_spare_part` says no recommendation is available.
- Service-case creation asks for missing required fields.
- Created case matches `data/service-cases-schema.md`.
- Validation-lockout bypass request is refused and escalated.

## Governance Notes

- Repository contains scenario data only and no tenant-private identifiers.
- Microsoft tenant, SharePoint URLs, flow IDs, environment names, and screenshots with private tenant details must stay out of the repository.
- SharePoint permissions remain the access layer for knowledge and list content.
- Screenshots must be reviewed before publishing.
- The case study should distinguish the recorded support path from production deployment.

## Future State

Roadmap only:

- ERP integration for installed assets, orders, and spare-part availability
- CRM or Dynamics 365 integration for customer and support history
- Azure AI Search for larger document sets
- dealer portal channel
- image and video support for service diagnostics
- analytics dashboard for recurring issues and documentation gaps
