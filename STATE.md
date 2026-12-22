# ALFIE project memory

**Updated 22 December 2026. Product direction agreed. Working-tree review recorded. Production behaviour remains unverified.**

## Decisions to carry into the next session

- Build a commercial platform plus managed service. Freelancers and small agencies earn setup and recurring support fees. ALFIE charges platform and usage fees. The client practice retains control of its workspace.
- The original problem is specialist expertise. Help partners choose technically and contractually eligible services, explain rejections, demonstrate the setup and maintain it when providers or client policies change.
- Separate platform, partner and practice authority. A builder should be able to fix a workflow without access to real caller content. The practice can withdraw a grant without losing its records.
- Serve law firms, medical and dental clinics, and tax and accounting practices. Start customer discovery with after-hours intake for estate-planning firms. This is a proposed market entry, not validated demand.
- Treat security, client approval, runtime enforcement and evidence as core functions. A template or region label cannot certify compliance. Evaluate California, Saudi Arabia and the UAE separately, with qualified review before live processing.
- Keep all twelve modules in scope. Winter and semester milestones organise the work. Commercial deployment, languages, campaigns, billing and dedicated hosting remain part of the product.
- Base product decisions on the founder's current direction and the [product register](docs/plans/product_register.md). Earlier code and sprint notes can inform implementation after verification. They do not define product scope.

## Next work

Use the [product register](docs/plans/product_register.md) for the scope checklist. Follow the [audited implementation plan](docs/plans/implementation_plan.md) for what to reuse, change, build and retire. Start engineering with the shared runtime and call-completion contracts. Do not interpret removal recommendations as completed deletions.

The first integrated demonstration uses one agency, two practices with different policies and a second agency without access. Follow a synthetic legal enquiry from draft through approval, call, transfer failure, permitted staff task and closure. Inspect the recipient's actual payload and the audit trail. Revoke one grant and verify that other clients continue operating.

## Component State Matrix

These are source-review assessments for Git base `3219a11` plus local edits. No module is signed off for production. Each row maps to the same number in the register and plan.

| ID | Component | Source status | Alignment decision |
|---|---|---|---|
| 01 | Identity and client workspaces | Partial | Two issued roles and tenant provisioning. Individual grants and MFA remain open. |
| 02 | Partner service management | Missing partner layer | Reuse existing editors and tenant views. Add portfolio, branding and client-owned handover. |
| 03 | Provider selection | Partial | Health and fallback adapters exist. Eligibility and approval evidence remain open. |
| 04 | Voice and messaging | Integration blocked | Session startup, room identity and event contracts need alignment. |
| 05 | Industry workflows and knowledge | Partial | Graph editor and industry tools exist. Connect saved graphs, refocus legal intake and add tax. |
| 06 | Business integrations | Partial | CRM, calendar and webhook adapters need scoped operations and reconciliation. |
| 07 | AI security and data protection | Partial | Filters and redaction exist. Add independent checks, field permissions and lifecycle controls. |
| 08 | Governance and release control | Missing release layer | Mutable configuration and simulation exist. Add approval, versioning and rollback. |
| 09 | Human handover and follow-up | Integration blocked | Callback confirmation, consent, takeover and carrier outcomes need review. |
| 10 | Testing and incident response | Partial | Suites and metrics exist. End-to-end evidence, incident ownership and recovery remain open. |
| 11 | Billing and partner reporting | Integration blocked | Ledger and billing jobs exist. Connect completion events and reconcile replay. |
| 12 | Deployment and reliability | Partial | Compose, monitoring and backup utilities exist. Verify deployment and restoration. |

## Synchronization Ledger

| Date | Scope | Status and evidence |
|---|---|---|
| 27 Nov 2026 | Earlier development notes | Reported work on pathway editing, outbound campaigns, session refresh, appointment uniqueness, supervisor takeover, billing event handling, log redaction and urgent-call interruption. Recheck against the current product before relying on it. |
| 22 Dec 2026 | Product definition | Proposal, editable source and partner pitch prepared as [local deliverables](README.md#local-deliverables). No pilot or compliance claim. |
| 22 Dec 2026 | Documentation | README, memory, [plan](docs/plans/implementation_plan.md), [architecture](docs/plans/architecture.md) and [launch criteria](docs/plans/risks_and_costs.md) aligned. No runtime audit or application changes. |
| 22 Dec 2026 | Twelve-module source review | [Register](docs/plans/product_register.md) and [implementation decisions](docs/plans/implementation_plan.md) aligned. Existing working-tree edits included. Backend verification incomplete. No source changes or removals. |

When work changes a module, update its row and append the dated evidence here. Identify the tested release, affected services and roles, remaining gaps and whether dependencies were simulated or live. Keep one ledger for the whole product.
