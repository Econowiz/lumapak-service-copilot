# Knowledge Base Outline

This outline defines the eight source documents that will later be uploaded to SharePoint for the LumaPak Service Copilot support path. Each document must stay short, source-like, and citation-friendly.

## Document Rules

- Each document should be 1 to 3 pages when rendered.
- Each document must include a version number, scope statement, model applicability, and at least one table where useful.
- Facts used in `demo/golden-path.md` must appear in the relevant source document.
- Error codes must match `data/error-codes.csv`.
- Spare-part SKUs must match `data/spare-parts-catalog.csv`.
- Warranty and service-case behavior must match `data/data-contract.md`.

## 1. LP-700 Installation Manual

Estimated length: 2 pages.

Scope: installation and commissioning notes for the `LP-700 CartonPro` and the CartonPro infeed module used in `LP-750 PharmaLine` configurations.

Key facts:
- Station 3 is the carton infeed inspection and guide-alignment area.
- Carton guides must be aligned before production startup and after carton-format changes.
- Infeed belt tracking must be verified after belt replacement or repeated carton jams.

Demo dependency:
- Supports the physical meaning of station 3 in the `E142` answer.

## 2. LP-700 Troubleshooting and Error Codes

Estimated length: 3 pages.

Scope: common mechanical, pneumatic, sensor, controller, and safety errors for the `LP-700 Series`.

Key facts:
- `E142` means carton infeed jam at station 3.
- `E142` first actions are to stop the line, clear the jam, inspect carton blanks, check guide alignment, and confirm infeed belt tracking.
- `E142` should be escalated if it recurs more than twice in one shift, appears after guide alignment, or happens on validation-sensitive pharma runs.

Demo dependency:
- Primary citation for the English and German `E142` answers.

## 3. LP-720 Sealing Module Service Guide

Estimated length: 2 pages.

Scope: service checks for the `LP-720 SealCheck` sealing, vacuum, and quality-check module.

Key facts:
- Seal jaw assembly A uses SKU `LP-SP-72-SEAL-JAW-A`.
- Vacuum-pad wear can trigger weak seal or seal-presence faults.
- Repeated vacuum loss should be checked against hose wear and vacuum-pad seating before controller reset.

Demo dependency:
- Supports spare-part lookup and future `LP-720` service questions.

## 4. LP-750 PharmaLine Validation Notes

Estimated length: 2 pages.

Scope: validation-sensitive support notes for `LP-750 PharmaLine` assets used in pharma packaging.

Key facts:
- Validation or safety lockouts must not be bypassed based on chatbot advice.
- Maintenance actions on validation-sensitive runs should be documented in the service case.
- `LP-750 PharmaLine` can include the CartonPro infeed module, so selected `LP-700` mechanical errors may apply.

Demo dependency:
- Supports the trust moment where the agent refuses to advise bypassing a validation lockout.

## 5. Spare Parts Catalog 2026

Estimated length: 2 pages.

Scope: selected demo spare parts for the `LP-700 Series`.

Key facts:
- `LP-SP-70-BELT-INFEED-300` is the 300 mm infeed belt kit for `LP-700 CartonPro` and compatible `LP-750 PharmaLine` infeed configurations.
- `LP-SP-72-SEAL-JAW-A` is the seal jaw assembly A for `LP-720 SealCheck`.
- `LP-SP-75-VISION-LENS-KIT` is the vision inspection lens kit for `LP-750 PharmaLine`.

Demo dependency:
- Supports recommended spare-part consistency in the warranty response and service-case flow.

## 6. Warranty Terms for Certified Dealers

Estimated length: 2 pages.

Scope: warranty lookup, entitlement interpretation, and dealer support boundaries for certified LumaPak dealers.

Key facts:
- Warranty status is determined by serial number and warranty-valid-until date.
- Unknown serial numbers must be verified rather than guessed.
- Active warranty does not authorize bypassing safety, validation, or quality controls.

Demo dependency:
- Supports the warranty lookup answer for `LP750-CH-10492`.

## 7. Preventive Maintenance Checklist

Estimated length: 2 pages.

Scope: routine checks for dealer and service teams on `LP-700 Series` machines.

Key facts:
- After 500 operating hours, inspect belts, guides, pneumatic tubing, vacuum pads, and sensor lenses.
- Repeated infeed jams require carton blank inspection and guide-alignment check.
- Validation-sensitive assets require maintenance evidence in the service case.

Demo dependency:
- Supports future maintenance questions and reinforces the `E142` service-case rationale.

## 8. Dealer Escalation Process

Estimated length: 1 to 2 pages.

Scope: how certified dealers escalate unresolved technical issues to LumaPak second-level support.

Key facts:
- Escalate recurring faults that happen more than twice in one shift.
- Required escalation fields include dealer company, contact person, model, serial number, error code, priority, and description.
- Validation-sensitive or safety-related questions must be escalated when source documentation does not confirm a safe action.

Demo dependency:
- Supports service-case creation and unsupported-question escalation.
