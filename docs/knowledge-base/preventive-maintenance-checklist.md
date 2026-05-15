# Preventive Maintenance Checklist

Version: 1.0  
Document owner: LumaPak Service Operations  
Intended audience: certified dealers and field service engineers

## Scope

This document covers selected routine checks for dealer and service teams on `LP-700 Series` machines.

It belongs to the LumaPak Service Copilot fictional demo scenario and is written as a source document for agent grounding.

## Model Applicability

| Model | Applicability |
| --- | --- |
| `LP-700 CartonPro` | Full applicability |
| `LP-720 SealCheck` | Sealing, vacuum, cooling, and sensor checks |
| `LP-750 PharmaLine` | PharmaLine checks plus validation-sensitive documentation requirements |

## 500-Hour Checklist

After 500 operating hours, inspect:

- infeed belts and tracking rollers
- carton guide rails
- pneumatic tubing
- vacuum pads
- sensor lenses
- seal jaw movement
- guard interlock indicators
- HMI communication status

## Maintenance Table

| Area | Check | Related model | Related parts |
| --- | --- | --- | --- |
| Carton infeed | Inspect belt tension and tracking | `LP-700 CartonPro` | `LP-SP-70-BELT-INFEED-300` |
| Carton guides | Verify guide alignment after format change | `LP-700 CartonPro` | `LP-SP-70-CARTON-GUIDE-L`; `LP-SP-70-CARTON-GUIDE-R` |
| Vacuum pickup | Inspect suction cups and manifold | `LP-700 CartonPro` | `LP-SP-70-PICK-CUP-SET` |
| Sealing vacuum | Inspect vacuum pads and hoses | `LP-720 SealCheck` | `LP-SP-72-VAC-PAD-SET` |
| Seal jaw | Check movement and wear | `LP-720 SealCheck` | `LP-SP-72-SEAL-JAW-A` |
| Vision system | Clean lens with approved procedure | `LP-750 PharmaLine` | `LP-SP-75-VISION-LENS-KIT` |
| Safety system | Verify guard and safety relay indicators | `LP-700 Series` | `LP-SP-70-GUARD-SWITCH`; `LP-SP-70-SAFETY-RELAY` |

## Repeated Infeed Jams

For repeated infeed jams:

1. Stop the line according to site safety procedure.
2. Clear loose or damaged carton blanks.
3. Inspect carton blank condition.
4. Check guide alignment at station 3.
5. Confirm infeed belt tracking.
6. If the issue recurs more than twice in one shift, create a service case.

This flow supports `E142` service-case creation.

## Validation-Sensitive Assets

For `LP-750 PharmaLine` assets:

- document the maintenance action in the service case
- record whether the issue affected a validated batch
- escalate if a safety, validation, or electronic batch record control is involved
- do not bypass validation controls to keep production running

## Source Facts for Copilot

- After 500 operating hours, inspect belts, guides, pneumatic tubing, vacuum pads, and sensor lenses.
- Repeated infeed jams require carton blank inspection and guide-alignment check.
- Validation-sensitive assets require maintenance evidence in the service case.
