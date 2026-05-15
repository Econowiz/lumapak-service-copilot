# Business Case One-Pager

## Purpose

This one-pager shows how a LumaPak-style customer could reason about the value of a Copilot Studio service agent. All numbers below are modeled assumptions for the fictional demo scenario. They are not measured customer results.

Reference demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

## Scenario

Certified dealers contact LumaPak support for recurring machine issues, warranty context, and escalation guidance. Many questions are answerable from existing manuals and support documents, but the current workflow depends on manual document search and inconsistent ticket intake.

The recorded support path proves a narrower workflow:

- Answer `E142` from SharePoint knowledge.
- Return warranty context for `LP750-CH-10492`.
- Create a structured service case through Power Automate.
- Refuse unsafe validation-lockout bypass advice.

## Mock Assumptions

| Assumption | Conservative value | Notes |
| --- | ---: | --- |
| Dealer/support questions per week | 300 | Across certified dealers and service teams. |
| Share answerable from source documents | 45% | Questions with existing manuals, error-code docs, warranty terms, or escalation docs. |
| Manual search and intake time per question | 8 minutes | Open PDFs, search docs, confirm escalation fields. |
| Agent-assisted answer and intake time | 2 minutes | Ask, review cited answer, create case if needed. |
| Time saved per answerable question | 6 minutes | Conservative before/after delta. |
| Fully loaded support cost | CHF 85/hour | Placeholder for modeling only. |

## Estimated Weekly Impact

| Metric | Calculation | Result |
| --- | --- | ---: |
| Answerable weekly questions | 300 * 45% | 135 |
| Weekly minutes saved | 135 * 6 | 810 minutes |
| Weekly hours saved | 810 / 60 | 13.5 hours |
| Weekly capacity value | 13.5 * CHF 85 | CHF 1'147.50 |
| Annualized capacity value | CHF 1'147.50 * 48 working weeks | CHF 55'080 |

## Qualitative Benefits

- Faster first response for dealers and field service teams.
- Better reuse of existing technical documentation.
- More consistent escalation intake.
- Less repeated support work for known error codes.
- Safer behavior for validation-sensitive or unsupported requests.
- Better signal on documentation gaps from questions the agent cannot answer.

## What The Model Does Not Claim

- No measured production ROI.
- No real LumaPak customer data.
- No measured downtime reduction.
- Production compliance remains a rollout gate, not an assumption in this model.
- Some dealer questions will still need human support or system-of-record lookup.

## Funding Logic

The business case is strongest when the first pilot focuses on repeated, source-backed questions with a clear escalation path. The pilot should measure:

- answer accuracy with citations
- time to first useful response
- number of avoided manual searches
- number of structured service cases created
- questions with no trusted source
- user feedback from dealers and service teams

The first funding decision should be based on pilot evidence, not generic AI optimism.
