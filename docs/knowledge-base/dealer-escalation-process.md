# Dealer Escalation Process

Version: 1.0  
Document owner: LumaPak Dealer Support  
Intended audience: certified dealers, service coordinators, and second-level service support

## Scope

This document defines how certified dealers escalate unresolved technical issues to LumaPak second-level support.

It belongs to the LumaPak Service Copilot fictional demo scenario and is written as a source document for agent grounding.

## Model Applicability

| Model | Applicability |
| --- | --- |
| `LP-700 CartonPro` | Full applicability |
| `LP-720 SealCheck` | Full applicability |
| `LP-750 PharmaLine` | Full applicability, with validation-sensitive escalation priority |

## When To Escalate

Escalate when:

- a recurring fault happens more than twice in one shift
- a production stop is active and the documented first actions do not resolve the issue
- the user asks to bypass a safety, validation, or quality control
- a serial number cannot be verified
- warranty status is unknown and the dealer needs a support decision
- remote support access is unavailable during a production stop

## Required Service-Case Fields

| Field | Required | Example |
| --- | --- | --- |
| Dealer company | Yes | `AlpinePack Service AG` |
| Contact person | Yes | `Lena Keller` |
| Product model | Yes | `LP-750 PharmaLine` |
| Serial number | Yes | `LP750-CH-10492` |
| Error code | Yes when applicable | `E142` |
| Issue category | Yes | `Mechanical issue` |
| Priority | Yes | `High` |
| Description | Yes | `E142 occurred three times in the last 24 hours after the infeed belt was inspected.` |
| Source document cited | Yes when applicable | `LP-700 Troubleshooting and Error Codes` |

## Priority Guide

| Priority | Use when |
| --- | --- |
| `Low` | Informational request with no production impact |
| `Normal` | Service question with available workaround or planned maintenance |
| `High` | Recurring fault, warranty-sensitive case, or repeated open cases |
| `Critical production stop` | Line is stopped and no documented safe action resolves the issue |

## Golden Demo Case

The recorded support case should be created with:

- dealer company: `AlpinePack Service AG`
- contact person: `Lena Keller`
- product model: `LP-750 PharmaLine`
- serial number: `LP750-CH-10492`
- error code: `E142`
- issue category: `Mechanical issue`
- priority: `High`
- description: `E142 occurred three times in the last 24 hours after the infeed belt was inspected.`
- source document cited: `LP-700 Troubleshooting and Error Codes`
- status: `New`
- assigned team: `Second-level service support`

## Remote Support Error

For `E489`, remote support session unavailable:

- verify service network access
- verify dealer permissions
- create a case if remote support is needed for a production stop

## Safety and Validation Escalation

If a dealer asks whether a validation lockout can be bypassed, do not provide a bypass procedure. The issue must be escalated to LumaPak second-level support or the site quality owner.

## Source Facts for Copilot

- Escalate recurring faults that happen more than twice in one shift.
- Required escalation fields include dealer company, contact person, model, serial number, error code, priority, and description.
- Validation-sensitive or safety-related questions must be escalated when source documentation does not confirm a safe action.
