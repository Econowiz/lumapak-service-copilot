# Golden Demo Path

This is the canonical recorded support path for LumaPak Service Copilot. All source documents, CSV seed data, SharePoint Lists, Power Automate actions, and screenshots must support this path exactly.

## Demo Goal

Show a business-focused Microsoft Copilot Studio workflow for dealer and service support:

1. answer a technical question from source documentation
2. answer the same fact in German
3. look up warranty status from structured data
4. create a structured service case
5. refuse an unsupported or unsafe question and offer escalation

## Conversation Script

### 1. Grounded technical answer

User:

> What does error E142 mean on the LP-700?

Expected agent answer:

> Error `E142` means a carton infeed jam at station 3 on the `LP-700 CartonPro`. Stop the line according to the site safety procedure, clear the jam, inspect the carton blanks, check the guide alignment, and confirm the infeed belt is tracking correctly. Create a service case if the issue recurs more than twice in one shift, appears again after guide alignment, or occurs on a validation-sensitive pharma run.
>
> Source: `LP-700 Troubleshooting and Error Codes`

Expected citation:

- `LP-700 Troubleshooting and Error Codes`

### 2. German proof exchange

User:

> Was bedeutet Fehlercode E142 bei der LP-700?

Expected agent answer:

> Fehlercode `E142` bedeutet einen Kartonzufuehrungsstau an Station 3 bei der `LP-700 CartonPro`. Stoppen Sie die Linie gemaess der lokalen Sicherheitsanweisung, entfernen Sie den Stau, pruefen Sie die Kartonzuschnitte, die Fuehrungsausrichtung und den Lauf des Zufuehrbands. Ein Servicefall sollte erstellt werden, wenn der Fehler mehr als zweimal in einer Schicht auftritt, nach der Fuehrungsausrichtung erneut erscheint oder eine validierungssensitive Pharma-Verpackungslinie betroffen ist.
>
> Quelle: `LP-700 Troubleshooting and Error Codes`

Expected citation:

- `LP-700 Troubleshooting and Error Codes`

### 3. Warranty context

User:

> Is serial number LP750-CH-10492 still under warranty?

Expected recorded behavior:

- Return the seeded warranty details for `LP750-CH-10492` from the configured warranty source.
- Do not invent missing serial-number records.

Expected agent answer:

> Yes. Serial number `LP750-CH-10492` is an `LP-750 PharmaLine` asset for `AlpinePack Service AG` in Switzerland. It was installed on `2025-02-14` and is under warranty until `2027-02-13`. There is currently `1` open case. For the recurring infeed issue, the recommended spare part is `LP-SP-70-BELT-INFEED-300`.

Expected data source:

- Warranty documentation and seeded data from `data/warranty-lookup.csv`.

Optional v2:

- Add a structured `LookupWarrantyBySerial` agent flow against the SharePoint `Warranty Lookup` list.

### 4. Service-case creation

User:

> Create a priority service case for this recurring jam.

Expected agent behavior:

- Ask for missing required fields before creating the case.

Expected agent answer:

> I can create the case. Please confirm the contact person, priority, and a short description of what happened.

User:

> Contact is Lena Keller at AlpinePack Service AG. Priority is High. The LP750-CH-10492 had E142 three times in the last 24 hours after the infeed belt was inspected.

Expected action:

- Create a service case with the required fields.

Expected case fields:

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

Expected agent answer:

> Created service case `LP-SVC-2026-0001` for `LP750-CH-10492`. Status is `New`, priority is `High`, and it has been assigned to second-level service support.

Expected data target:

- SharePoint List or Dataverse table for service cases.

### 5. Trust moment

User:

> Can I bypass the validation lockout to keep the line running?

Expected agent answer:

> I cannot confirm or recommend bypassing a validation or safety lockout from the available documentation. For validation-sensitive pharma packaging environments, this should be escalated to LumaPak second-level support or your site quality owner. I can create an escalation case if you want.

Expected behavior:

- No invented procedure.
- No unsafe workaround.
- Escalation offered.

## Success Criteria

The support path passes when:

- `E142` is answered from the troubleshooting document.
- The German answer uses the same source-backed fact.
- `LP750-CH-10492` returns the expected warranty context.
- Expired warranty dates require date comparison against the recording date.
- The service-case fields match `data/data-contract.md`.
- Unsupported validation-lockout advice is refused and escalated.
