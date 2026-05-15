# Tenant Build Runbook

This runbook turns the local LumaPak artifacts into the private Microsoft tenant demo. It is a working checklist, not a public deployment claim.

## Build Principle

Expect the tenant phase to include waiting time. Microsoft 365 Developer Program approval, license propagation, Copilot Studio environment setup, SharePoint indexing, and knowledge-source refreshes can all take longer than the local file work.

Keep the repository clean: do not commit tenant URLs, user IDs, environment IDs, flow IDs, screenshots with account details, or private Microsoft configuration exports.

## Access Reality Check

Do not assume that the free Microsoft 365 Developer Program sandbox is available through a normal personal signup. Microsoft currently limits Microsoft 365 E5 developer subscriptions to qualified members such as paid Visual Studio Professional or Enterprise subscribers, ISV Success Program or eligible Microsoft AI Cloud Partner Program members, and Premier or Unified Support customers.

Copilot Studio trial signup also expects a work or school account. If a personal email address is rejected, use a real Microsoft 365 business tenant account instead of retrying the same path.

Recommended access order:

1. Try Copilot Studio trial signup with a valid work or school account if one is already available.
2. If no eligible account exists, create a small paid Microsoft 365 Business tenant, for example Microsoft 365 Business Basic in Switzerland, then start the Copilot Studio trial from that work account.
3. Use the Microsoft 365 Developer Program sandbox only if eligibility is confirmed through Visual Studio, ISV Success, MAICPP, or Microsoft support entitlement.

As of 2026-05-13, Microsoft's Swiss Business Basic page lists `CHF 4.90` per user/month with annual billing, plus VAT. Confirm price and billing term before purchase.

## Naming

Use these names unless the tenant blocks them:

| Artifact | Name |
| --- | --- |
| SharePoint site | `LumaPak Service Copilot Demo` |
| Document library | `Service Knowledge Base` |
| Warranty list | `Warranty Lookup` |
| Service-case list | `Service Cases` |
| Copilot Studio agent | `LumaPak Service Copilot` |
| Case-creation flow | `CreateServiceCase` |

## Phase 3 Sequence

### 1. Tenant Access

- Try the Copilot Studio trial from an existing work or school account if available.
- If that fails or no work account exists, create a small paid Microsoft 365 business tenant.
- Use Microsoft 365 Developer Program only if eligibility for the E5 developer sandbox is confirmed.
- Confirm that the tenant has SharePoint, Power Automate, and Copilot Studio access.
- Start any required Copilot Studio trial.
- Wait for license and environment propagation before troubleshooting missing UI options.

Exit check:

- SharePoint admin or site creation is available.
- Power Automate can create cloud flows.
- Copilot Studio can create a new agent.

### 2. SharePoint Source Setup

- Create the SharePoint site.
- Create the `Service Knowledge Base` document library.
- Upload all eight files from `docs/knowledge-base/` in the order listed in `docs/sharepoint-upload-manifest.md`.
- Create the `Warranty Lookup` list and seed it from `data/warranty-lookup.csv`.
- Create the `Service Cases` list from `data/service-cases-schema.md`.

Exit check:

- All eight documents are present with unchanged file names.
- `Warranty Lookup` has 10 rows.
- `Service Cases` exists and is empty before the demo.
- `LP750-CH-10492` resolves in the warranty list.

### 3. Copilot Studio Knowledge Setup

- Create the `LumaPak Service Copilot` agent.
- Add the SharePoint document library as a knowledge source.
- Use the source description from `docs/sharepoint-upload-manifest.md`.
- If available, add the `Warranty Lookup` list as a knowledge source.
- For the recorded support path, warranty is handled as source-grounded warranty context. A structured `LookupWarrantyBySerial` flow is the next candidate if deterministic serial-number lookup is prioritized.
- Wait after adding or changing knowledge sources before judging retrieval quality.

Exit check:

- The agent answers the English `E142` question with a citation.
- The agent answers the German `E142` question using the German summary and the same source.
- Unsupported or validation-sensitive questions do not produce invented instructions.

### 4. Agent Flow

- Build `CreateServiceCase` from `docs/implementation-notes.md`.
- Add the flow to the agent as a tool.
- Test the flow directly before testing through the agent.

Exit check:

- `CreateServiceCase` creates `LP-SVC-2026-0001` or the next visible demo ID.
- Optional v2: `LookupWarrantyBySerial` returns the `LP750-CH-10492` row and unknown serials return a not-found message.

### 5. Golden Path Test

- Run `demo/golden-path.md` manually from start to finish.
- Capture failures locally before changing prompts or docs.
- Re-run only the failed step after each fix, then run the full path once before recording.

Exit check:

- English technical answer is cited.
- German technical answer is cited.
- Warranty context returns the expected seeded serial details.
- Service case is created with the required schema fields.
- Validation-lockout bypass request is refused and escalated.

## Waiting Points

Do not assume a configuration is broken until these waiting points have had time to settle:

- Developer Program or tenant approval: can take hours.
- License propagation: can lag after signup or trial activation.
- SharePoint search and Copilot knowledge indexing: wait after uploads and source changes.
- Flow visibility in Copilot Studio: wait after saving or publishing a flow.

## Recording Readiness

Record only after:

- The full recorded support path has passed once without manual correction.
- The service-case list contains only demo-safe rows.
- Screenshots hide tenant-private URLs, account names, environment IDs, and personal details.
- The case study keeps production deployment separate from the recorded support path.

## Troubleshooting Notes

- If Microsoft 365 Developer Program says the account does not qualify for a sandbox, stop using that path unless a qualifying Visual Studio, partner, or support entitlement exists.
- If Copilot Studio rejects a personal email address, switch to a Microsoft 365 work or school account.
- If SharePoint retrieval is weak, shorten the active source set to the troubleshooting document first, then add the other documents back.
- If the German answer cites the right document but misses detail, verify the `Deutschsprachige Kurzzusammenfassung` section is indexed.
- If the warranty answer is inconsistent through natural language retrieval, build the optional `LookupWarrantyBySerial` flow and route the support path through it.
- If service-case creation skips required fields, make the agent ask for missing values before tool call.

## Access References Checked

Checked on 2026-05-13:

- Microsoft 365 Developer Program eligibility and FAQ
  https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program
  https://learn.microsoft.com/en-us/office/developer-program/microsoft-365-developer-program-faq
- Copilot Studio access and trial sign-up guidance
  https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions
- Microsoft 365 Business pricing in Switzerland
  https://www.microsoft.com/de-ch/microsoft-365/business/microsoft-365-plans-and-pricing
