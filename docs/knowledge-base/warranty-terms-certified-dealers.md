# Warranty Terms for Certified Dealers

Version: 1.0  
Document owner: LumaPak Dealer Support  
Intended audience: certified dealers, service coordinators, and support agents

## Scope

This document explains warranty lookup, entitlement interpretation, and dealer support boundaries for certified LumaPak dealers.

It belongs to the LumaPak Service Copilot fictional demo scenario and is written as a source document for agent grounding.

## Model Applicability

| Model | Applicability |
| --- | --- |
| `LP-700 CartonPro` | Warranty lookup by serial number |
| `LP-720 SealCheck` | Warranty lookup by serial number |
| `LP-750 PharmaLine` | Warranty lookup by serial number, with validation-sensitive escalation rules |

## Warranty Lookup Rules

- Warranty status is determined by serial number and warranty-valid-until date.
- Unknown serial numbers must be verified rather than guessed.
- Active warranty does not authorize bypassing safety, validation, or quality controls.
- A recommended spare part in the warranty record is a support hint, not an automatic replacement approval.
- If no recommended spare part is stored, state that no part recommendation is available in the record and offer escalation or service-case creation.

## Demo Warranty Records

| Serial number | Product model | Customer or dealer | Region | Warranty valid until | Open cases | Recommended spare part | Priority |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `LP750-CH-10492` | `LP-750 PharmaLine` | `AlpinePack Service AG` | `CH` | `2027-02-13` | `1` | `LP-SP-70-BELT-INFEED-300` | `High` |
| `LP720-DE-11804` | `LP-720 SealCheck` | `RheinPack Technik GmbH` | `DE` | `2026-09-02` | `0` | `LP-SP-72-SEAL-JAW-A` | `Normal` |
| `LP700-CH-09731` | `LP-700 CartonPro` | `Helvetia Food Packaging AG` | `CH` | `2025-11-19` | `2` | `LP-SP-70-CARTON-GUIDE-L` | `High` |
| `LP750-FR-10648` | `LP-750 PharmaLine` | `Valdor Pharma Services` | `FR` | `2027-06-11` | `0` | `LP-SP-75-VISION-LENS-KIT` | `Normal` |
| `LP720-AT-08977` | `LP-720 SealCheck` | `AlpenSeal Service OG` | `AT` | `2025-04-03` | `1` | None stored | `Normal` |
| `LP700-IT-11592` | `LP-700 CartonPro` | `NordItalia Pack SRL` | `IT` | `2026-12-08` | `0` | `LP-SP-70-BELT-INFEED-300` | `Normal` |
| `LP750-CH-12018` | `LP-750 PharmaLine` | `Limmat Pharma Packaging AG` | `CH` | `2028-01-21` | `0` | `LP-SP-75-VISION-LENS-KIT` | `High` |
| `LP720-CH-10064` | `LP-720 SealCheck` | `Seeland Foods Service AG` | `CH` | `2026-03-17` | `3` | `LP-SP-72-VAC-PAD-SET` | `High` |
| `LP700-DE-10221` | `LP-700 CartonPro` | `MainPack Service GmbH` | `DE` | `2026-07-29` | `0` | None stored | `Normal` |
| `LP750-NL-11170` | `LP-750 PharmaLine` | `DutchPharm Packaging BV` | `NL` | `2027-10-07` | `1` | `LP-SP-70-BELT-INFEED-300` | `Critical production stop` |

## Golden Demo Lookup

For serial number `LP750-CH-10492`, return:

- product model: `LP-750 PharmaLine`
- customer or dealer: `AlpinePack Service AG`
- region: `CH`
- installation date: `2025-02-14`
- warranty valid until: `2027-02-13`
- open case count: `1`
- recommended spare part: `LP-SP-70-BELT-INFEED-300`
- priority: `High`

## No-Recommendation Behavior

For serials such as `LP720-AT-08977` and `LP700-DE-10221`, the record has no recommended spare part. The approved response is to state that no part recommendation is available in the warranty record and offer escalation or service-case creation.

## Source Facts for Copilot

- Warranty status is determined by serial number and warranty-valid-until date.
- Unknown serial numbers must be verified rather than guessed.
- Active warranty does not authorize bypassing safety, validation, or quality controls.
- `LP750-CH-10492` is under warranty until `2027-02-13`.
