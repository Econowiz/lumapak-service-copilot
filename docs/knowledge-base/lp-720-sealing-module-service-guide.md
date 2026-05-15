# LP-720 Sealing Module Service Guide

Version: 1.0  
Document owner: LumaPak Technical Documentation  
Intended audience: certified dealers, field service engineers, and second-level service support

## Scope

This document covers selected service checks for the `LP-720 SealCheck` sealing, vacuum, and quality-check module.

It belongs to the LumaPak Service Copilot fictional demo scenario and is written as a source document for agent grounding.

## Model Applicability

| Model | Applicability |
| --- | --- |
| `LP-700 CartonPro` | Not applicable |
| `LP-720 SealCheck` | Full applicability |
| `LP-750 PharmaLine` | Applicable only when the SealCheck module is installed downstream |

## Sealing and Vacuum Checks

| Check | Normal action | Related code |
| --- | --- | --- |
| Vacuum pressure | Inspect hose, pump filter, and pad seating | `E204` |
| Seal jaw movement | Confirm air pressure and actuator movement | `E219` |
| Vacuum pad wear | Inspect pads for cracking or flattening | `E236` |
| Cooling airflow | Inspect cooling line and filter condition | `E289` |
| Seal presence sensor | Inspect sensor alignment and jaw cycle completion | `E337` |
| Temperature probe | Compare probe reading against reference check | `E381` |
| Seal guard interlock | Inspect guard position and interlock sensor alignment | `E548` |

## Selected Error Guidance

| Code | Meaning | Recommended action | Spare part |
| --- | --- | --- | --- |
| `E204` | Vacuum pressure below threshold | Inspect the vacuum hose and pump filter; restart the vacuum check | `LP-SP-72-VAC-PAD-SET` |
| `E219` | Seal jaw pneumatic actuator slow response | Check air supply pressure and confirm smooth actuator movement | `LP-SP-72-ACTUATOR-SEAL` |
| `E236` | Vacuum pad wear detected | Inspect pads for cracking and replace the pad set if worn | `LP-SP-72-VAC-PAD-SET` |
| `E289` | Seal cooling airflow below threshold | Inspect the cooling line and check filter condition | `LP-SP-72-COOL-FILTER` |
| `E337` | Seal presence sensor mismatch | Inspect sensor alignment and confirm seal jaw cycle completion | None |
| `E381` | Seal temperature probe drift | Compare the probe reading against the reference check | `LP-SP-72-TEMP-PROBE` |
| `E417` | Seal module firmware version mismatch | Verify the approved firmware version and module compatibility | None |
| `E548` | Seal guard interlock mismatch | Inspect guard position and check interlock sensor alignment | None |

## Spare-Part Notes

| SKU | Description | Service note |
| --- | --- | --- |
| `LP-SP-72-SEAL-JAW-A` | Seal jaw assembly A | Use for seal jaw wear or replacement cases |
| `LP-SP-72-VAC-PAD-SET` | Vacuum pad set | Replace when pads are cracked or seal checks fail |
| `LP-SP-72-ACTUATOR-SEAL` | Seal jaw pneumatic actuator | Check air supply before replacement |
| `LP-SP-72-COOL-FILTER` | Seal cooling air filter | Inspect when cooling airflow is below threshold |
| `LP-SP-72-TEMP-PROBE` | Seal temperature probe | Compare with reference before replacement |

## Service Notes

- Repeated vacuum loss should be checked against hose wear and vacuum-pad seating before any controller reset.
- Do not replace a seal jaw assembly before confirming that air supply and jaw movement are stable.
- Safety-related seal guard issues must not be bypassed.

## Source Facts for Copilot

- Seal jaw assembly A uses SKU `LP-SP-72-SEAL-JAW-A`.
- Vacuum-pad wear can trigger weak seal or seal-presence faults.
- Repeated vacuum loss should be checked against hose wear and vacuum-pad seating before controller reset.
