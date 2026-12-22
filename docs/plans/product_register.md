# ALFIE product register

**Baseline 22 December 2026.** This is the scope checklist for the [approved product direction](../../README.md). Use the [implementation plan](implementation_plan.md) for the source audit and sequencing and [STATE](../../STATE.md) for evidence. Each unchecked item needs release evidence. Existing code can cover part of an unchecked item.

## What partners sell

An agency can offer a managed reception service, starting with after-hours intake for estate-planning firms. ALFIE supplies maintained workflows and service choices. The partner charges for configuration and ongoing support. The practice controls service activation, sensitive access and professional decisions. Winter and semester blocks sequence delivery. All twelve modules continue through commercial launch.

| Dashboard | Decisions and records |
|---|---|
| Platform | Provider inventory, baseline restrictions, template review, partner accounts, wholesale rates, uptime and incidents. Exceptional content access requires an authorised grant. |
| Agency | Assigned clients, setup, eligible provider choices, synthetic tests, proposed releases, support and margins. No routine raw calls or self-approval of expanded access. |
| Practice | Staff, permitted tasks, fields, destinations, retention, consent, approval, pause and partner replacement. Owns records and follow-up. |

## M01 — Identity and client workspaces

- [ ] M01.1 Individual sign-in, MFA, session renewal, staff membership and service accounts
- [ ] M01.2 Practice-owned workspaces, scoped and expiring grants, revocation across live sessions, jobs, exports and credentials

**Acceptance.** Individual accounts, MFA and scoped grants. A partner can serve A and B. Revoking A stops access to A across existing sessions, exports and queued jobs while B stays available.

## M02 — Partner service management

- [ ] M02.1 Branded partner dashboard, portfolio, onboarding brief, package library, sandbox, clean template copy and proposal
- [ ] M02.2 Support queue, limited support grants, client-owned records and number transfer, agency replacement and exit
- [ ] M02.3 Public site, fictional industry demos, registration, service quotes and transparent cost estimator

**Acceptance.** Onboard a practice under the agency brand, copy an approved template without secrets or data, handle a support request and switch agencies without transferring ownership.

## M03 — Provider selection

- [ ] M03.1 Inventory for carrier, media, speech, model, synthesis, tools, storage, logs, support and backup providers, including region and contract evidence
- [ ] M03.2 Eligibility for primary and fallback routes, expiry and rejection reasons, then comparison of measured quality, latency and all-in cost

**Acceptance.** Compare allowed combinations of carrier, speech, model, voice, storage and integrations by quality, delay and total cost. Explain exclusions and block activation if no route qualifies.

## M04 — Voice and messaging

- [ ] M04.1 Phone numbers, SIP, WebRTC, interruption, silence, keypad, read-back and safe disconnection
- [ ] M04.2 Embedded chat, consented handoff to voice and separate channel permissions
- [ ] M04.3 English first, then separately tested Urdu, Arabic, dialects, code-switching and staffed fallback

**Acceptance.** Run calls over browser and phone, manage barge-in and keypad input, verify names and times, and hand off approved chat context. Test language switching and unsupported-language routing.

## M05 — Industry workflows and knowledge

- [ ] M05.1 Legal consultation request, preferred name, safe contact, broad category and time window. Staff handle conflicts, advice, case access and engagement
- [ ] M05.2 Medical and dental administration, listed plans, appointment confirmation and practice-reviewed urgent routes. No diagnosis or individual coverage guarantees
- [ ] M05.3 Tax and accounting consultations, approved checklists and secure portal directions. Keep identifiers, documents and return advice with staff
- [ ] M05.4 Reviewed scripts, fields, knowledge owner and expiry, live availability, cache isolation and invalidation, compression that preserves required facts and wording

**Acceptance.** Publish reviewed scripts, field limits, owner and expiry per practice. Reject expired facts, preserve required wording and retrieve live availability.

## M06 — Business integrations

- [ ] M06.1 Practice-scoped calendar, CRM, messaging, secure portal, inbound events and approved outbound webhooks
- [ ] M06.2 Typed operations and minimal results, durable request ID, duplicate protection, pending state and reconciliation before confirmation

**Acceptance.** Connect calendar, CRM, document portal and approved webhooks. A lost response after a successful booking yields a single appointment and a reconciled outcome.

## M07 — AI security and data protection

- [ ] M07.1 Independent caller, action, purpose, field and destination checks, including indirect instructions and untrusted tool results
- [ ] M07.2 Distinct permissions for processing, recording, transcript, memory, supervision, onward sharing and analytics. Optional retention off by default
- [ ] M07.3 Secret isolation, encryption, masked diagnostics, access expiry, retention by record, legal holds, deletion and restoration checks

**Acceptance.** Validate identity, purpose, fields and recipient outside the model. Test conflicting instructions, secret isolation, unapproved transfers, retention, deletion and restoration.

## M08 — Governance and release control

- [ ] M08.1 Draft, test, compare, practice approval and immutable release across prompts, knowledge, tools, schemas, providers, permissions and routes
- [ ] M08.2 UI and API parity, live drift detection, pause, revalidated rollback, decision evidence and revocation

**Acceptance.** Compare drafts, require client approval, cover API edits and changed dependencies, retain decision history and restore only a still-eligible release.

## M09 — Human handover and follow-up

- [ ] M09.1 Authorised live supervision, takeover, warm transfer, staff acceptance and safe fallback
- [ ] M09.2 Owned callback with due time, escalation, staff pipeline and closure. Never promise an unsaved task
- [ ] M09.3 Consent evidence per purpose and channel, reminders, outbound campaigns, time zones, suppression, withdrawal and retry checks

**Acceptance.** Demonstrate authorised supervision, staff takeover, warm transfer and an owned callback with due time. Test reminders and campaigns against consent, withdrawal, time zone and suppression.

## M10 — Testing and incident response

- [ ] M10.1 Synthetic scenario library, real audio tests and receiver assertions separated from live provider results
- [ ] M10.2 Service metrics, incident ownership, alerting, route isolation, retest and recovery, client-readable audit report

**Acceptance.** Test simulated and live services separately, monitor failures and service health, pause affected routes and document recovery. Verify the receiving system and the spoken result.

## M11 — Billing and partner reporting

- [ ] M11.1 Wholesale rates, partner quotes, client allowances, usage, credits, overages, renewals, invoices, refunds and settlement
- [ ] M11.2 Duplicate event reconciliation, test/live separation, partner margin, support costs and practice outcomes

**Acceptance.** Reconcile metered usage, allowances, credits, overages, renewals, refunds and duplicate payment events. Keep wholesale and retail prices separate. Verify test and live settlement separately.

## M12 — Deployment and reliability

- [ ] M12.1 Shared and dedicated environments, regional routing and remote support review, client export and offboarding
- [ ] M12.2 Provisioning, secret rotation, deployment monitoring, capacity tests, recovery drills, backup restoration, rollback and staffed continuity

**Acceptance.** Document shared and dedicated deployment boundaries. Verify regional routes, credential rotation, backup restoration, fallback, isolation under load and client export.

## Cross-module commitments

- Apply [architecture and data boundaries](architecture.md) during normal operation, failure, fallback and recovery. California, Saudi Arabia and the UAE require separate qualified reviews. Maintain evidence for each sector, location, provider, processing purpose and support team.
- Use the [pilot and economics plan](risks_and_costs.md) for the operator study, 90 scenarios and 270 trials, release thresholds and proposed four-week paid pilot. Report failures and costs with denominators. Distinguish real outcomes from simulated results.
- To close an item, record its ID, owner, tested version, environment, observable result, evidence link and remaining exceptions in the [ledger](../../STATE.md). Reopen it when a dependency changes. Keep the IDs stable in the backlog, tests and release notes.
