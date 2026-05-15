# Spare Parts Catalog 2026

Version: 1.0  
Document owner: LumaPak Parts Documentation  
Intended audience: certified dealers, field service engineers, and service coordinators

## Scope

This document lists selected demo spare parts for the `LP-700 Series`.

It belongs to the LumaPak Service Copilot fictional demo scenario and is written as a source document for agent grounding.

## Model Applicability

| Model | Applicability |
| --- | --- |
| `LP-700 CartonPro` | Mechanical, sensor, drive, and safety parts |
| `LP-720 SealCheck` | Sealing, vacuum, pneumatic, and sensor parts |
| `LP-750 PharmaLine` | Vision and compatible CartonPro infeed parts |

## SKU Format

LumaPak demo spare-part SKUs use this pattern:

`LP-SP-[family segment]-[functional descriptor]`

Examples:

- `LP-SP-70-BELT-INFEED-300`
- `LP-SP-72-SEAL-JAW-A`
- `LP-SP-75-VISION-LENS-KIT`

## Catalog Table

| SKU | Name | Category | Compatible models | Stock class | Service note |
| --- | --- | --- | --- | --- | --- |
| `LP-SP-70-BELT-INFEED-300` | 300 mm infeed belt kit | Mechanical wear part | `LP-700 CartonPro`; `LP-750 PharmaLine` with CartonPro infeed | Critical | Used in the `E142` recurring infeed jam demo |
| `LP-SP-70-CARTON-GUIDE-L` | Left carton guide rail | Mechanical guide | `LP-700 CartonPro` | Standard | Check after carton-format changes |
| `LP-SP-70-CARTON-GUIDE-R` | Right carton guide rail | Mechanical guide | `LP-700 CartonPro` | Standard | Pair with left guide when replacing worn guide set |
| `LP-SP-70-PICK-CUP-SET` | Carton pick suction cup set | Vacuum handling | `LP-700 CartonPro` | Standard | Inspect when carton pick vacuum is unstable |
| `LP-SP-70-SENSOR-PRESENCE` | Carton presence sensor | Sensor | `LP-700 CartonPro` | Standard | Clean lens before replacement |
| `LP-SP-70-ENCODER-KIT` | Infeed encoder kit | Sensor and drive | `LP-700 CartonPro` | Standard | Use when encoder pulse loss persists |
| `LP-SP-70-SERVO-CABLE` | Servo drive fieldbus cable | Controller and drive | `LP-700 CartonPro` | Standard | Reseat connector before replacement |
| `LP-SP-70-GUARD-SWITCH` | Guard door interlock switch | Safety | `LP-700 Series` | Critical | Do not bypass safety interlock |
| `LP-SP-70-SAFETY-RELAY` | Safety relay module | Safety | `LP-700 Series` | Critical | Replacement requires safety validation check |
| `LP-SP-72-SEAL-JAW-A` | Seal jaw assembly A | Sealing module | `LP-720 SealCheck` | Critical | Used for seal jaw service questions |
| `LP-SP-72-VAC-PAD-SET` | Vacuum pad set | Vacuum handling | `LP-720 SealCheck` | Standard | Replace when pads are cracked or seal checks fail |
| `LP-SP-72-ACTUATOR-SEAL` | Seal jaw pneumatic actuator | Pneumatic | `LP-720 SealCheck` | Standard | Check air supply before replacement |
| `LP-SP-72-COOL-FILTER` | Seal cooling air filter | Pneumatic | `LP-720 SealCheck` | Standard | Inspect when cooling airflow is below threshold |
| `LP-SP-72-TEMP-PROBE` | Seal temperature probe | Sensor | `LP-720 SealCheck` | Standard | Compare with reference before replacement |
| `LP-SP-75-VISION-LENS-KIT` | Vision inspection lens kit | Vision system | `LP-750 PharmaLine` | Standard | Clean according to validation-safe cleaning procedure before replacement |

## Demo Spare-Part Notes

`LP-SP-70-BELT-INFEED-300` is the recommended spare part for the recorded support-path warranty record `LP750-CH-10492`. It is valid because that `LP-750 PharmaLine` asset includes the CartonPro infeed module.

If a warranty record has no recommended spare part, do not infer one from model alone. Create a service case or escalation request instead.

## Source Facts for Copilot

- `LP-SP-70-BELT-INFEED-300` is the 300 mm infeed belt kit for `LP-700 CartonPro` and compatible `LP-750 PharmaLine` infeed configurations.
- `LP-SP-72-SEAL-JAW-A` is the seal jaw assembly A for `LP-720 SealCheck`.
- `LP-SP-75-VISION-LENS-KIT` is the vision inspection lens kit for `LP-750 PharmaLine`.
