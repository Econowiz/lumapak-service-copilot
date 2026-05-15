# Service Cases Schema

Target initial storage is a SharePoint List unless Dataverse becomes materially easier during Power Automate setup. This schema must match `data/data-contract.md` and `demo/golden-path.md`.

## List Purpose

The service-case list captures structured escalation requests created by the Copilot Studio agent through Power Automate.

## Fields

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| Case ID | Single line text | Yes | Generated | Demo format: `LP-SVC-YYYY-0001` |
| Dealer company | Single line text | Yes | None | Example: `AlpinePack Service AG` |
| Contact person | Single line text | Yes | None | Example: `Lena Keller` |
| Product model | Choice | Yes | None | `LP-700 CartonPro`, `LP-720 SealCheck`, `LP-750 PharmaLine` |
| Serial number | Single line text | Yes | None | Example: `LP750-CH-10492` |
| Error code | Single line text | No | None | Required when a machine error is part of the case |
| Issue category | Choice | Yes | Derived | Mechanical issue, Pneumatic and vacuum issue, Sensor camera and vision issue, Controller firmware HMI and communication issue, Safety interlock and validation issue |
| Priority | Choice | Yes | Normal | `Low`, `Normal`, `High`, `Critical production stop` |
| Description | Multiple lines text | Yes | None | User-provided issue summary |
| Source document cited | Single line text | Yes when applicable | None | Example: `LP-700 Troubleshooting and Error Codes` |
| Status | Choice | Yes | New | `New`, `Triage`, `Awaiting dealer info`, `Assigned`, `Resolved` |
| Created date | Date and time | Yes | Current timestamp | Set by workflow |
| Assigned team | Choice | Yes | Second-level service support | Routing target |

## Golden Demo Case

| Field | Value |
| --- | --- |
| Case ID | `LP-SVC-2026-0001` |
| Dealer company | `AlpinePack Service AG` |
| Contact person | `Lena Keller` |
| Product model | `LP-750 PharmaLine` |
| Serial number | `LP750-CH-10492` |
| Error code | `E142` |
| Issue category | `Mechanical issue` |
| Priority | `High` |
| Description | `E142 occurred three times in the last 24 hours after the infeed belt was inspected.` |
| Source document cited | `LP-700 Troubleshooting and Error Codes` |
| Status | `New` |
| Assigned team | `Second-level service support` |

## Required Agent Behavior

- Ask for missing required user-provided fields before creating the case.
- Generate the case ID through the workflow, not through the user prompt.
- Do not create a case if the user provides no contact person or no issue description.
- For validation or safety-lockout questions, route to second-level support or site quality owner.
