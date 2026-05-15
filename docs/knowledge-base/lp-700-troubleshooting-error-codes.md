# LP-700 Troubleshooting and Error Codes

Version: 1.0  
Document owner: LumaPak Technical Documentation  
Intended audience: certified dealers, field service engineers, and second-level service support

## Scope

This document lists selected troubleshooting guidance and error codes for the `LP-700 Series`. It includes mechanical, pneumatic, sensor, controller, and safety-related examples used by the LumaPak Service Copilot demo.

It belongs to the LumaPak Service Copilot fictional demo scenario and is written as a source document for agent grounding.

## Model Applicability

| Model | Applicability |
| --- | --- |
| `LP-700 CartonPro` | Full applicability |
| `LP-720 SealCheck` | Only where the source document states module relevance |
| `LP-750 PharmaLine` | Applies to CartonPro infeed module faults and selected validation-sensitive notes |

## Safety First

Before clearing a jam or inspecting a guard, follow the site's safety procedure. Do not bypass guards, safety relays, validation lockouts, or emergency stop chains. If the available documentation does not confirm a safe action, escalate to second-level service support.

## Centerpiece Demo Error

| Field | Value |
| --- | --- |
| Error code | `E142` |
| Meaning | Carton infeed jam at station 3 |
| Category | Mechanical issue |
| Primary model | `LP-700 CartonPro` |
| Applies to | `LP-700 CartonPro`; `LP-750 PharmaLine` when configured with CartonPro infeed module |
| First recommended action | Stop the line according to site safety procedure; clear the jam; inspect carton blanks; check guide alignment; confirm infeed belt tracking |
| Spare part | `LP-SP-70-BELT-INFEED-300` |
| Escalation trigger | Recurring more than twice in one shift, appearing after guide alignment, or occurring on validation-sensitive pharma runs |

## Error-Code Reference

| Code | Category | Model scope | Meaning | Recommended action | Spare part | Escalation trigger |
| --- | --- | --- | --- | --- | --- | --- |
| `E101` | Mechanical issue | `LP-700 CartonPro` | Carton magazine low or empty | Refill the carton magazine and confirm blank orientation | None | If warning remains after refill |
| `E118` | Mechanical issue | `LP-700 CartonPro` | Carton blank skew at infeed | Check blank stack alignment and adjust the guide rail position | `LP-SP-70-CARTON-GUIDE-L` | If skew repeats after guide adjustment |
| `E127` | Mechanical issue | `LP-700 CartonPro` | Infeed belt tracking deviation | Inspect belt tension and align the tracking roller | `LP-SP-70-BELT-INFEED-300` | If belt drifts again after adjustment |
| `E142` | Mechanical issue | `LP-700 CartonPro` | Carton infeed jam at station 3 | Stop the line according to site safety procedure; clear the jam; inspect carton blanks; check guide alignment; confirm infeed belt tracking | `LP-SP-70-BELT-INFEED-300` | If recurring more than twice in one shift, appearing after guide alignment, or occurring on validation-sensitive pharma runs |
| `E166` | Mechanical issue | `LP-700 CartonPro` | Discharge conveyor backup detected | Clear downstream cartons and verify the discharge sensor state | None | If backup occurs without downstream blockage |
| `E184` | Mechanical issue | `LP-750 PharmaLine` | Pharma carton transfer hesitation | Check transfer timing and verify the CartonPro infeed module status | `LP-SP-70-CARTON-GUIDE-R` | If hesitation appears during validated batch run |
| `E248` | Pneumatic and vacuum issue | `LP-700 CartonPro` | Carton pick vacuum unstable | Check suction cup seating and inspect the vacuum manifold | `LP-SP-70-PICK-CUP-SET` | If vacuum instability repeats after cup cleaning |
| `E304` | Sensor camera and vision issue | `LP-700 CartonPro` | Carton presence sensor blocked | Clean the sensor lens and verify mounting bracket position | `LP-SP-70-SENSOR-PRESENCE` | If blockage is reported with clear sensor path |
| `E366` | Sensor camera and vision issue | `LP-700 CartonPro` | Encoder pulse loss on infeed | Check encoder cable seating and inspect the drive coupling | `LP-SP-70-ENCODER-KIT` | If pulse loss returns after cable reseat |
| `E402` | Controller firmware HMI and communication issue | `LP-700 Series` | HMI communication timeout | Check the network cable and restart the HMI session | None | If timeout repeats after cable check |
| `E456` | Controller firmware HMI and communication issue | `LP-700 CartonPro` | Servo drive communication lost | Check drive status and reseat the fieldbus connector | `LP-SP-70-SERVO-CABLE` | If communication loss repeats after connector reseat |
| `E489` | Controller firmware HMI and communication issue | `LP-700 Series` | Remote support session unavailable | Verify service network access and dealer permissions | None | If remote support is needed for production stop |
| `E503` | Safety interlock and validation issue | `LP-700 Series` | Guard door interlock open | Close the guard door and verify the interlock indicator | `LP-SP-70-GUARD-SWITCH` | If interlock remains open after guard closure |
| `E519` | Safety interlock and validation issue | `LP-700 Series` | Emergency stop chain active | Confirm all emergency stop buttons are released and reset the safety chain | None | If safety chain does not reset |
| `E584` | Safety interlock and validation issue | `LP-700 Series` | Safety relay reset not accepted | Verify guard status; check emergency stop state; confirm relay indicator | `LP-SP-70-SAFETY-RELAY` | If reset remains blocked after all checks |

## Escalation Guidance

Escalate to second-level service support when:

- a mechanical fault repeats more than twice in one shift
- a safety or validation control cannot be reset through documented checks
- a dealer requests advice to bypass a safety, quality, or validation lockout
- the serial number or installed configuration cannot be verified

## Deutschsprachige Kurzzusammenfassung

Fehlercode `E142` bedeutet einen Kartonzufuehrungsstau an Station 3 bei der `LP-700 CartonPro`.

Erste Massnahmen: Linie gemaess der lokalen Sicherheitsanweisung stoppen, Stau entfernen, Kartonzuschnitte pruefen, Fuehrungsausrichtung kontrollieren und Lauf des Zufuehrbands bestaetigen.

Eskalieren Sie den Fall, wenn der Fehler mehr als zweimal in einer Schicht auftritt, nach der Fuehrungsausrichtung erneut erscheint oder eine validierungssensitive Pharma-Verpackungslinie betroffen ist.

## Source Facts for Copilot

- `E142` means carton infeed jam at station 3.
- `E142` first actions are: stop the line, clear the jam, inspect carton blanks, check guide alignment, and confirm infeed belt tracking.
- `E142` can apply to `LP-750 PharmaLine` when configured with the CartonPro infeed module.
- `E142` should trigger service-case creation when it recurs more than twice in one shift, appears after guide alignment, or occurs on a validation-sensitive pharma run.
