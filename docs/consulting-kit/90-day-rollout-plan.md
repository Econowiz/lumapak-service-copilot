# 90-Day Rollout Plan

## Purpose

This rollout plan shows how the LumaPak Service Copilot prototype could move from discovery to a controlled customer pilot. It is not a production deployment plan. It is a consulting delivery outline for a fictional fictional demo scenario.

Reference demo: [LumaPak Service Copilot | Copilot Studio Demo](https://www.loom.com/share/a63059ae3c0d4deeb6125eae778b6612)

## Days 0-30: Discover And Scope

Goal: decide which agent use case is worth piloting and whether the customer is ready.

Key activities:

- Run the discovery workshop.
- Map current dealer and service support workflow.
- Inventory source documents, warranty data, and escalation rules.
- Score candidate use cases with the use-case scorecard.
- Confirm source owners and quality/compliance reviewers.
- Define pilot user group and success measures.
- Confirm Microsoft 365, SharePoint, Power Platform, and DLP constraints.

Deliverables:

- Current-state workflow.
- Use-case shortlist.
- Scored pilot recommendation.
- Source inventory with owners.
- Governance risk notes.
- Pilot success criteria.

Decision gate:

> Proceed only if the pilot use case has a named business owner, trusted source documents, access-control path, and measurable success criteria.

## Days 31-60: Build And Validate Prototype

Goal: build a narrow working slice and prove it with representative users.

Key activities:

- Prepare SharePoint source library and required Lists.
- Clean and structure the highest-value source documents.
- Configure Copilot Studio agent instructions and knowledge sources.
- Build the first Power Automate action, such as service-case creation.
- Test core prompts: technical answer, multilingual exchange, warranty context, case creation, unsafe refusal.
- Run governance acceptance tests with quality and IT.
- Capture feedback from service and dealer representatives.

Deliverables:

- Working Copilot Studio pilot agent.
- Knowledge-source readiness report.
- Flow run validation evidence.
- Prompt acceptance-test results.
- Known limitations and backlog.
- Demo recording for stakeholders.

Decision gate:

> Proceed only if the agent answers from trusted sources, refuses unsafe requests, writes structured cases correctly, and has an owner for ongoing content quality.

## Days 61-90: Pilot And Operationalize

Goal: run the pilot with a controlled user group and prepare the production decision.

Key activities:

- Train pilot users and support champions.
- Launch to selected dealers or internal service team.
- Monitor questions, unanswered prompts, and case quality.
- Review documentation gaps weekly.
- Tune source structure and escalation instructions.
- Confirm ALM and environment promotion approach.
- Prepare production backlog: ERP, CRM, Azure AI Search, dealer portal, analytics.

Deliverables:

- Pilot usage summary.
- User feedback summary.
- Documentation-gap backlog.
- Governance review outcome.
- Production recommendation.
- Roadmap with estimated implementation waves.

Decision gate:

> Move toward production only if adoption is real, source ownership is stable, governance controls are accepted, and the business case is supported by pilot evidence.

## Metrics To Track

| Metric | Why it matters |
| --- | --- |
| Time to first useful answer | Measures whether the agent reduces search effort. |
| Citation coverage | Confirms answers remain source-grounded. |
| Escalation case completeness | Measures structured intake quality. |
| Unanswered questions | Shows documentation gaps and scope limits. |
| Unsafe prompt refusal rate | Confirms governance behavior. |
| User feedback | Measures trust and adoption readiness. |

## Production Backlog

Likely items after the pilot:

- Dynamic service-case IDs and field validation.
- Structured warranty lookup against a system of record.
- ERP integration for installed assets and spare parts.
- CRM or Dynamics 365 integration for account and support history.
- Azure AI Search for larger document estates.
- Dealer portal channel for external access.
- Analytics dashboard for recurring issues and documentation gaps.
