# ALFIE

**Agency-managed voice reception for law firms, medical and dental clinics, and tax and accounting practices.**

A small agency sells, configures and supports a practice's reception service. ALFIE supplies reviewed workflows, provider selection, voice infrastructure and enforceable controls. The practice decides which actions are allowed, who can see its data and when a human takes over.

The first commercial question is whether an agency can cover a law firm's after-hours enquiries profitably while keeping the firm's private matters out of the agency workspace.

## Start here

| Need | Read |
|---|---|
| Current decisions, development status and next task | [Project memory](STATE.md) |
| Complete module and component checklist | [Product register](docs/plans/product_register.md) |
| Source audit, reuse decisions and delivery order | [Product plan](docs/plans/implementation_plan.md) |
| Access model, data flow and service boundaries | [Architecture](docs/plans/architecture.md) |
| Launch conditions, evaluation and economics | [Pilot and operating risks](docs/plans/risks_and_costs.md) |

## Local deliverables

The team keeps these files outside the public repository. The [product register](docs/plans/product_register.md) contains the full module checklist.

- `output/pdf/ALFIE_FYP_Proposal_Revised.pdf` for formal review.
- `output/ALFIE_FYP_Proposal_Revised.docx` for revisions. Regenerate the PDF after substantive edits.
- `output/pdf/ALFIE_Partner_Pitch.pdf` for agencies, pilot practices and incubators.

## Product roles

| Dashboard | Responsibility |
|---|---|
| Platform operator | Review providers and templates, operate infrastructure, enforce baseline controls and manage wholesale usage. |
| Agency or freelancer | Configure assigned practices, test with synthetic data, propose releases, price the service and support clients. |
| Client practice | Approve changes and data access, handle staff tasks, inspect decisions, suspend service and replace the agency. |

The semester is one development period. The product plan continues through paid pilots and expansion. Capabilities described here are design commitments. Check the evidence in the project memory before making a customer claim.

## Working in this repository

The backend is under `backend/`. Existing interface directories include `super_admin_ui/` and `client_admin_ui/`. The partner dashboard is a distinct product role. A separate application is an implementation choice. Website directories contain earlier experiments.

For engineering work, verify the current dependency manifests, environment examples and Compose services before running the stack. Use synthetic data and local test credentials. Keep credentials and personal data out of documentation and Git. Record the exact test command, environment and outcome in the project memory when a capability is verified.

Proprietary. All rights reserved.
