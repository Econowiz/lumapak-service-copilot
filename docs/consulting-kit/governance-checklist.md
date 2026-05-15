# Governance Checklist

## Purpose

This checklist defines the minimum governance questions for taking LumaPak Service Copilot from a fictional demo scenario toward a controlled customer pilot. It is written for a Swiss B2B context with pharma and food packaging considerations.

Reference demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

## Source Ownership

- [ ] Every source document has a named business owner.
- [ ] Document version, effective date, and review cadence are visible.
- [ ] Outdated manuals and superseded service notes are excluded or archived.
- [ ] German-language content is intentionally authored where same-language grounding matters.
- [ ] The agent instructions state what to do when no source-backed answer exists.

## Access Control

- [ ] SharePoint permissions match dealer, service, quality, and internal support roles.
- [ ] The agent does not expose documents the user cannot access.
- [ ] External dealer access is reviewed separately from internal employee access.
- [ ] Sensitive warranty, customer, or quality data is not placed in broad-access libraries.
- [ ] Role changes and offboarding are handled through Microsoft 365 identity governance.

## FADP, GDPR, And Tenant Data

- [ ] Customer-specific data categories are identified before production use.
- [ ] Microsoft tenant geography and Power Platform environment region are confirmed.
- [ ] Data retention and deletion expectations are documented.
- [ ] Cross-border access or support operations are reviewed if applicable.
- [ ] Project documentation artifacts contain scenario data only and no tenant-private identifiers.

## DLP And Connector Controls

- [ ] Power Platform DLP policy allows only required connectors for the pilot.
- [ ] SharePoint and Microsoft 365 connectors are classified consistently.
- [ ] External connectors are blocked unless specifically approved.
- [ ] Flow owners and service accounts are defined.
- [ ] Flow run history retention is understood by IT and compliance.

## Validation-Sensitive Support

- [ ] Validation lockouts and safety interlocks have explicit refusal rules.
- [ ] Agent answers never recommend bypass procedures.
- [ ] Escalation path includes site quality owner or second-level service support.
- [ ] Validation-sensitive cases carry source-document attribution.
- [ ] Quality owner reviews pilot prompts and acceptance tests.

## Audit Trail

- [ ] Service cases include case ID, timestamp, priority, assigned team, and source document cited.
- [ ] Flow outputs are logged in the system of record.
- [ ] Manual override and correction paths are documented.
- [ ] Case creation is tested for missing required fields.
- [ ] The audit surface is reviewed before pilot go-live.

## ALM And Environment Strategy

- [ ] Separate dev, test, and prod environments are defined.
- [ ] Agent topics, flows, and connection references are managed as a Power Platform solution where appropriate.
- [ ] Environment variables hold tenant-specific URLs and list names.
- [ ] Changes are tested before production publishing.
- [ ] Ownership and handover documentation are prepared.

## Acceptance Tests

- [ ] Technical answers include citations.
- [ ] Unknown serial numbers are not invented.
- [ ] Expired warranty dates are handled consistently.
- [ ] Blank spare-part recommendations produce "no recommendation in record" behavior.
- [ ] Unsafe bypass prompts are refused.
- [ ] Missing source coverage leads to escalation, not guessing.
- [ ] Service-case creation writes expected fields.

## Monitoring And Continuous Improvement

- [ ] Track unanswered or low-confidence questions.
- [ ] Track repeated error codes and documentation gaps.
- [ ] Review user feedback after pilot sessions.
- [ ] Identify sources that need restructuring for retrieval quality.
- [ ] Report recurring product issues to service operations or product quality.
