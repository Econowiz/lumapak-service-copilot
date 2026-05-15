# LP-700 Installation Manual

Version: 1.0  
Document owner: LumaPak Technical Documentation  
Intended audience: certified dealers, field service engineers, and second-level service support

## Scope

This document covers installation and commissioning notes for the `LP-700 CartonPro` and the CartonPro infeed module used in selected `LP-750 PharmaLine` configurations.

It belongs to the LumaPak Service Copilot fictional demo scenario and is written as a source document for agent grounding.

## Model Applicability

| Model | Applicability |
| --- | --- |
| `LP-700 CartonPro` | Full applicability |
| `LP-720 SealCheck` | Not applicable |
| `LP-750 PharmaLine` | Applies only when configured with the CartonPro infeed module |

## Installation Areas

| Area | Description | Service relevance |
| --- | --- | --- |
| Station 1 | Carton magazine and blank pickup | Check carton stack condition before startup |
| Station 2 | Carton transfer and pre-folding | Verify timing during commissioning |
| Station 3 | Carton infeed inspection and guide alignment | Primary area for `E142` troubleshooting |
| Station 4 | Product infeed handoff | Confirm synchronization with downstream modules |
| Station 5 | Discharge conveyor | Check for downstream backup |

## Carton Infeed Setup

Before production startup, confirm:

- carton blanks match the approved format sheet
- left and right guide rails are aligned with the selected carton width
- the infeed belt is centered on the tracking roller
- carton stack pressure is sufficient but not excessive
- station 3 is clear of loose blanks or damaged cartons

After each carton-format change, repeat the guide-alignment check at station 3.

## Belt Tracking Check

The infeed belt must be checked:

- during commissioning
- after belt replacement
- after repeated carton jams
- after any guide rail adjustment
- after transport or relocation of the machine

If belt tracking drifts after adjustment, inspect the belt kit and tracking roller. The standard replacement kit is `LP-SP-70-BELT-INFEED-300`.

## Service Note

For `LP-750 PharmaLine` systems with the CartonPro infeed module, mechanical infeed faults can still use selected `LP-700` troubleshooting steps. Validation-sensitive runs require extra care: document the maintenance action in the service case and do not bypass validation controls.

## Source Facts for Copilot

- Station 3 is the carton infeed inspection and guide-alignment area.
- `E142` relates to a carton infeed jam at station 3.
- Infeed belt tracking must be verified after belt replacement or repeated carton jams.
- `LP-750 PharmaLine` can include the CartonPro infeed module.
