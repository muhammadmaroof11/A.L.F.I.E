# ALFIE implementation plan

**Audit snapshot • 22 December 2026 • Git base `3219a11` plus the current working tree.** Includes local edits and untracked work, particularly the campaign and pathway views, urgent-call guard and sprint tests. This is a delivery backlog, not an instruction to delete working code.

The [product register](product_register.md) owns scope and acceptance criteria. [STATE](../../STATE.md) owns verification status. Consult the [architecture](architecture.md) for data boundaries and [pilot plan](risks_and_costs.md) for launch criteria.

## Decision

Keep the backend, both Vue applications and the primary public site as starting points. Reuse service adapters behind client policies. The missing connection is a practice-approved release that binds an agency's configuration to what a live call can actually do. The first business milestone is **one after-hours legal enquiry that produces exactly one permitted, staff-owned outcome and a reconcilable usage record**.

These are source-level findings. Repair the shared paths before expanding the catalogue. Paths starting with a Python module are relative to `backend/`. Line numbers refer to this snapshot.

## Fix first

| Work item | Evidence and impact | Required change and regression test |
|---|---|---|
| F1 • Database lifecycle | `telemetry.py:20–53` assigns its pool after startup. `api.py:124–139` explicitly hands the live pool to chat, but `provisioning.py:4`, `routes/client_routes.py:19`, `routes/billing_routes.py:8`, `worker.py:24`, `webhook_dispatcher.py:20` and `pipeline/context_factory.py:34–38` import the earlier value. A patched route test can hide a stale reference. | Inject live resources or resolve them at use time in each process. Validate API, worker and voice startup with a disposable database and Redis. Provision, load a practice, write a task, dispatch an event and close the pools without patching module globals. |
| F2 • First real voice turn | `agent.py:83–192` connects to the room, builds an agent/session, binds listeners and calls `say`. No session start binding the agent and room was found. `pipeline/audio_engine.py:68–72` also returns a separate session for native speech. Browser tokens carry participant metadata, whereas the worker reads room metadata or splits a name. | Define a trusted practice and agent mapping for browser, demo and SIP entry. Replace or adapt the two speech-committed listeners in `pipeline/dialogue_engine.py:250,330` absent from the pinned SDK event list. Verify startup, greeting, interruption, a completed turn and teardown with actual audio. Verify each engine independently. A simulated token must never count as success. |
| F3 • Practice-specific tools | `agent.py:136–146` supplies room and calendar arguments. `tools/registry.py:35–62` forwards them and auto-adds by industry, even after an explicit list. `tools/medical.py:7` accepts only the tenant identifier. This can prevent clinic session construction. | Allow only the approved intersection of requested tools, workflow and release. Pass typed dependencies, remove duplicates and test the actual registry with production-shaped arguments for every industry. |
| F4 • Truthful outcomes | `telemetry.py:161–206` can return no callback ID. `tools/core.py:234–305` can still promise a callback and notification on failure. `tools/legal.py:185–214` reports a retainer text without a real send. `tools/calendar.py:114–115` can report success without a booking ID. | Make confirmed, pending, refused and failed distinct outcomes. Disable retainer dispatch. Simulate an unavailable database, missing provider identifier, lost reply and failed notification. Assert actual writes, recipients and exact caller-facing status. |
| F5 • Consent and data use | `migrations.py:677–688` and `telemetry.py:157` default callback consent to true. `CallbacksQueue.vue:341–342` can request a forced retry. `worker.py:798–832` exempts forced work from checks. `pipeline/telemetry_sink.py:182–198` writes memory when Redis and a phone are present. | Stop automatic outreach without a documented grant. Re-evaluate at execution, including manual retries. Migrate unknown historic consent to unverified. Disable optional persistence by default. Test declined calls, withdrawal, changed time zones, retries, logs and actual outbound payloads. |
| F6 • Money and delivery | `pipeline/telemetry_sink.py:166–214` finalises calls and queues reporting work. No normal completion producer for `worker.process_billing` or `billing.record_usage` was found. `routes/billing_routes.py:46–55,155–165` marks events in Redis before durable processing and can acknowledge an unavailable database. | Emit one durable usage event per billable session. Make database commit authoritative for payment events. Test crash, replay, no database, duplicate checkout and duplicate completion against real ledgers. Require one correct charge or a visible unresolved event. |
| F7 • End of call | `pipeline/telemetry_sink.py:166–174` passes `metrics_summary` and `waveform_peaks` to `telemetry.complete_call_record` at `telemetry.py:262`, which accepts neither and calls its waveform argument `waveform_data`. The sink queues `process_call_qa`, absent from `worker.WorkerSettings.functions` at `worker.py:1432`. The registered summary job has a different input contract. | Align the completion signature and stored fields. Ensure cleanup even if persistence fails. Register one QA contract, supply permitted inputs and independently queue billing. Verify one completed call, no lingering live entry and one result for each permitted job. |

## Implementation order

| Order | Focus | Exit condition |
|---|---|---|
| 1 | Stabilise the existing runtime. Address F1, F2, F3, F4 and F7. Restrict outbound and payment operations while F5 and F6 are unresolved. | An isolated browser call loads the intended practice, starts, persists an honest outcome and finishes cleanly. |
| 2 | Build delegated ownership and release controls across M01, M02, M03, M07 and M08. | The agency proposes a workflow and the practice approves it. Both API and dashboard changes follow the same rules. |
| 3 | Deliver the legal intake demonstration below with M04, M05, M06, M09, M10 and M11. | An allowed callback, a blocked disclosure, a revoked grant and a reconcilable usage event are visible to the right parties. |
| 4 | Complete live operations and M12. Resolve F5 and F6, activate tested telephony, incident response, service reporting and provider contracts. | The practice approves a staffed fallback, data map, recovery process and commercial terms before a paid pilot. |
| 5 | Extend to clinic and tax workflows, regional deployment, multilingual services, approved campaigns and partner scale. | Review each workflow, channel and jurisdiction separately against the [product register](product_register.md). |

Discovery, partner interviews and pricing work can run alongside these steps. The sequence describes dependencies, not a cut in product scope.

## Removal sequence

1. **Disable misleading behaviour first.** Separate demo fixtures from live answers, recordings, campaign counts and revenue. Withdraw unsupported professional, compliance and performance claims. Keep synthetic examples visibly labelled.
2. **Consolidate after checking consumers.** Compare the two sites and keep the active site's deployment path. Replace duplicate billing and configuration paths after parity and migration. Keep historical migrations.
3. **Retire old sectors safely.** Remove unrelated niche selectors and templates from new client onboarding. Map existing assignments, prompts, tools, tests, assets and saved records before deleting any dependency. Preserve client exports and rollback.
4. **Keep useful product work.** The partner workspace, outbound engine, messaging, specialist workflows, speech alternatives, billing and dedicated deployment remain planned even if the current implementation is partial.

## Evidence boundary

The review covers the current source, including local work. Both dashboard and website builds completed. The backend run timed out and the follow-up was stopped. No complete backend pass, real integration, commercial pilot or compliance result is claimed. No removals or runtime changes were made in this audit.

## First demonstration

- [ ] Create two practices with different destination rules. Give a second agency no grants.
- [ ] Let the agency configure a legal intake script using fictitious records. Require the firm to approve it.
- [ ] Trigger a failed transfer. Offer a permitted callback, save it once, assign staff and show closure.
- [ ] Allow the CRM to receive only the approved status. Inspect outbound payloads, retries and diagnostics.
- [ ] Attempt a destination change through the API. Keep the approved release active until reviewed.
- [ ] Simulate provider failure with an ineligible backup. Use the approved staff route.
- [ ] Remove one grant mid-session and demonstrate continued service for the other practice.
- [ ] Reconcile the call with the usage record and show the client an explanation without a transcript.

## Module-by-module disposition

**Reuse** identifies a starting point, not a production guarantee. **Change** means adapting an existing path. **Build** means no complete implementation was found. **Retire** means remove, replace or isolate after checking dependencies and preserving records. Each M-number maps to the component checklist in the [register](product_register.md).

### M01 — Identity and client workspaces

- **Reuse** the provisioning flow, tenant IDs, token rotation and revocation in `provisioning.py`, `auth.py`, `routes/auth_routes.py` and both Vue auth stores.
- **Change** the tenant-as-subject login and two issued roles at `routes/auth_routes.py:42–90`. Separate the person, organisation, practice and selected grant. Apply them consistently in REST, WebSocket, supervisor audio, downloads and workers.
- **Build** individual memberships, MFA, scoped service identities, expiring support permissions, per-practice revocation and an audit of access. Prove that removing one assignment leaves another working.
- **Retire** implicit broad content access for setup roles and use of a shared practice identity after migrating existing owners.

### M02 — Partner service management

- **Reuse** platform tenant management in `super_admin_ui/src/views/Tenants.vue` and `TenantDetail.vue`, the client roster, agent configuration, pathway editor and onboarding API. Use `alfie_website` as the public starting point because Compose mounts its build and its demo requests an API token.
- **Change** the split between who prepares a configuration and who activates it. Extract shared editors and give partners a separate authorised workspace. Keep real call history and staff work with the practice.
- **Build** partner portfolio, branding, package copies without secrets, client briefs, quotes, synthetic previews, support grants, onboarding and agency replacement. Connect the demo, signup and cost estimator to approved services and actual rate assumptions.
- **Retire** the second site after checking unique content. Its demo uses timers. Remove silent live-to-simulation fallback in the primary `DemoArena.jsx` and unsupported certification, uptime and response claims in `Footer.jsx`, `BusinessScaleSection.jsx` and industry pages.

### M03 — Provider selection

- **Reuse** provider health and circuit breakers in `pipeline/audio_mesh.py`, plugin construction in `pipeline/audio_engine.py`, the model gateway configuration and voice lists.
- **Change** default provider order into an ordered subset of a practice's eligible routes. Validate direct plugins, the gateway, native speech, logging, storage and recovery separately. The existing `hybrid_router.py` handles conversational timing and fillers.
- **Build** evidence inventory with endpoint, processing and support locations, data use, contract terms, expiry, reviewer and cost. Explain rejected combinations before ranking eligible ones by measured quality, delay and cost.
- **Retire** automatic use of an unreviewed alternate. If no route qualifies, use a pre-approved staffed path or local message.

### M04 — Voice and messaging

- **Reuse** the LiveKit entrypoint, endpointing, interruption handling, keypad utilities, Twilio routing, phone-number UI, chat widget and escalation records. Treat the audio adapters as candidates pending SDK tests.
- **Change** session lifecycle, tenant resolution and audio event contracts in F2. `webchat.py:301–345` marks escalation and returns dial instructions. `pipeline/context_factory.py:349–375` imports history. Bind handoff to a short-lived practice-specific grant and pass only selected fields.
- **Build** real phone and browser smoke tests, verified channel handoff, field read-back, English/Urdu/Arabic test sets, language approval and human fallback.
- **Retire** production mock tokens, generated numbers and synthetic audio substitutes. Preserve explicit sandbox fixtures.

### M05 — Industry workflows and knowledge

- **Reuse** `pipeline/pathways.py`, `guardrails/slot_tracker.py`, the pathway editor and simulator, prompt registry, medical scheduling structure, FAQ cache and cache invalidation.
- **Change** personal-injury fields in `tools/legal.py:15–24` to minimal estate-planning intake. Treat a clinic plan list as administrative information only. Review date-of-birth collection and location-specific urgent scripts. Connect the saved pathway and knowledge version to live calls. The editor persists `alfie_pathways`, while `dialogue_engine.py:85` expects `pathway_graph`. No corresponding load from that table was found in the call resolver.
- **Build** tax intake and secure portal routing across prompt, tool, UI and tests. Add practitioner sign-off, field limits, knowledge expiry, release-aware caching and correctness checks for compressed prompts.
- **Retire** case disclosure, retainer promises and unreviewed professional advice from automated intake. Unpublish fleet, rental, property and hospitality choices before retiring dependent assets or data.

### M06 — Business integrations

- **Reuse** Cal.com operations in `tools/calendar.py`, CRM adapters, `webhook_dispatcher.py` signing and retries, SMS sending and the dead-letter queue.
- **Change** direct CRM writes and independently configured webhooks to use one practice-scoped action service. Validate both inputs and results. Send approved fields only, including failed deliveries. Apply F4 to every business write.
- **Build** destination records, secure document links, per-operation IDs, durable delivery, receipt lookup, reconciliation and staff resolution. Verify downstream state on lost replies and retries.
- **Retire** arbitrary dynamic destinations from live agent configuration and parallel writes that report success independently. Preserve approved custom connectors behind policy checks.

### M07 — AI security and data protection

- **Reuse** safety filters, anti-hallucination checks, emergency signal detection, logging filters, cache namespaces and audio storage adapters as separate controls.
- **Change** where checks run. `pipeline/dialogue_engine.py:264–299` publishes a transcript event before the emergency check. `telemetry.py:322–340` builds a completion webhook including audio and QA fields. Filter before processing, publication, storage, queueing and delivery. Check permissions independently of model output.
- **Build** action-specific identity checks, minimum permitted fields, consent history, restricted diagnostics, secret separation, record schedules, holds, deletion evidence and backup restore checks.
- **Retire** the universal 90-day caller-memory behaviour, unrestricted history reuse, raw personal data in routine diagnostics and synthetic records presented as evidence. Preserve permitted memory as opt-in.

### M08 — Governance and release control

- **Reuse** configuration and knowledge editors, tool registry, graph validation, test calls and `routes/client_routes.py:3075–3178` simulation.
- **Change** mutable configuration endpoints into draft producers. Bind a release to scripts, knowledge, schema, destination, provider chain, permissions and tests. Keep current approved traffic stable during edits.
- **Build** a practice approval queue, version comparison, named decision owner, independent sign-off, immutable release, runtime release ID, expiry, drift detection, emergency pause, audited exceptions and revalidated rollback.
- **Retire** direct publication through alternate API paths and the assumption that a saved or valid graph is approved.

### M09 — Human handover and follow-up

- **Reuse** `tools/core.py` transfer and callback primitives, `LiveCalls.vue`, `useLiveCallAudio.js`, `CallbacksQueue.vue`, `LeadsKanban.vue`, campaign CSV validation, pacing and time-window utilities.
- **Change** transfer initiation into confirmed staff acceptance. Separate task creation, notification and actual delivery. Make owner, due time, escalation and closure visible. Apply F4 and F5 before enabling outreach.
- **Build** authorised live join and takeover tests, a staff coverage roster, suppression and withdrawal checks on every send, carrier receipt reconciliation and channel-specific reminders.
- **Retire** fabricated campaign results. `worker.py:1194–1240` defaults the answering-machine outcome to human and synthesises an ID. Do not use these counts as real calls. Keep campaigns in commercial scope.

### M10 — Testing and incident response

- **Reuse** existing Python suites, LiveKit mocks, pathway simulations, API health and metrics, Prometheus/Grafana configuration, QA views, dead letters and the dashboard smoke-test setup.
- **Change** `.github/workflows/ci.yml` from manual-only to reviewed pull-request checks. Align the runner with pytest-style tests and production dependencies. Exercise actual session events, migrations and receivers. Avoid replacing both sides of a boundary with mocks.
- **Build** the 90-case evaluation, operator study, provider failure drills, incident ownership, client-safe reporting, rerun evidence and a release gate that also measures unnecessary refusals.
- **Retire** synthetic QA, historical pass counts and UI build success as release evidence. Keep simulated tests clearly identified.

### M11 — Billing and partner reporting

- **Reuse** tenant balances, included minutes and row locks in `worker.py:392–516`, checkout, vouchers, payment ledger, migration 023 and the existing revenue, credits and client billing screens.
- **Change** F6 first. Unify `billing.py` flat-rate telemetry and the worker's subscription accounting around one billable event. Reconcile retries, credits and renewal events with the database.
- **Build** partner-to-practice contracts, wholesale versus retail rates, setup fees, refunds, invoice reconciliation, support cost and margin reporting. Run test settlement before enabling a merchant account.
- **Retire** fabricated revenue entries, duplicate rate calculations and payment success responses without durable acceptance.

### M12 — Deployment and reliability

- **Reuse** root Compose services, backend Dockerfiles, Caddy, gateway configuration, metrics, migration runner, backup and restoration scripts.
- **Change** deployment ownership. The production overlay references `alfie-mongodb` outside the root service list. The platform directory also contains separate Compose definitions. Validate actual merged service names, paths, health checks and dependency versions before choosing one supported deployment.
- **Build** clean-install checks, shared and dedicated environment profiles, regional routing evidence, key rotation, load tests, recovery objectives, restore drills and client export/exit tests.
- **Retire** redundant manifests, ad hoc schema scripts and unused service references only after mapping consumers, preserving migrations and proving a clean installation and upgrade.
