# ALFIE architecture and data boundaries

This is the target design for the [twelve modules](implementation_plan.md). Verify the existing implementation before assigning work. The three dashboards represent three authorities, regardless of how the UI is packaged.

## Ownership

| Actor | Can do | Requires a separate decision |
|---|---|---|
| Platform operator | Maintain service inventory, reviewed templates, baseline safeguards, platform billing and health | Exceptional content access needs a purpose, client authorisation, expiry and audit. |
| Agency or freelancer | Configure assigned clients, compare eligible services, test synthetic calls, quote prices and investigate failures | A partner cannot approve its own expanded access, redirect data or see real caller content by default. |
| Client practice | Approve releases, manage staff, handle tasks, inspect decisions, pause service and replace partners | Staff assignments, access to private records and exports are independently scoped. |

## Configuration and release

A client brief identifies permitted purposes, professional boundaries, fields, recipients, processing locations, support locations, retention, notices, consent and handoff arrangements. Record each requirement's source, reviewer and review date.

Check the complete route, including carrier, media, speech recognition, language model, synthesis, tools, analytics, logs, support and backups. Check alternatives independently. Remove ineligible options before comparing price, language accuracy and response time. Missing or conflicting evidence prevents use of the affected route.

Version the prompt, model, voice, knowledge snapshot, destinations, schema, policy and tests together. Both API and UI edits produce reviewable changes. Only an approved release may receive production traffic. Recheck actual configuration against the approved record, including external integrations. Suspend unapproved changes and revalidate before rollback.

## Runtime sequence

1. Resolve the practice from a trusted number or authenticated session. Load the approved release and active permissions before connecting a processor. Provide the approved disclosure and decline path.
2. Apply per-practice rules to live processing, storage, monitoring and onward delivery separately. Recording, saved transcripts and persistent caller memory start disabled. Keep chat handoff limited to authorised details.
3. Treat speech, retrieved documents and tool outputs as untrusted inputs. A model can propose an action. Only the application may authorise it. Verify caller identity through an approved channel for private requests.
4. Construct each outgoing message from the recipient's permitted fields. Filter before enqueueing. Repeat the check for retries, fallbacks and exports. Return only necessary results to the model.
5. Use a stable operation ID for business writes. Confirm the authoritative record before speaking. Reconcile ambiguous responses and refer unresolved outcomes to staff.
6. Wait for staff acceptance on handover. A failed transfer may create an authorised task with owner, deadline and escalation. Urgent calls use the practice's reviewed route. Never promise an unsaved task.
7. Record the decision and usage without including raw content. Enforce retention per record, applicable holds, credential revocation and deletion after restore. Flag unconfirmed external erasure.

## Logical records

| Group | Required relationships |
|---|---|
| Identity | A person belongs to an organisation. A practice grants a partner limited capabilities for a defined period. Changing partners does not change the practice's identity. |
| Policy | A provider record identifies service, endpoint, location, evidence and expiry. A policy version binds permitted purposes, fields and destinations to a practice. |
| Release | A draft references a workflow, knowledge revision, providers and policy. Approval records the client approver, test results and effective version. |
| Service | A session references its practice and release. Consent events, action results, handoff tasks, retries and delivery records reference that session. |
| Accountability | A decision captures actor, purpose, action, destination, reason, time and outcome. Usage events reconcile to the applicable rate and billing period. Keep operational and caller records separate. |

## Industry boundaries

- **Legal** collects a preferred name, safe contact method, broad category and consultation window. Staff handle conflicts, case information, legal advice and representation.
- **Medical and dental** manages approved administrative requests and confirmed appointments. The clinic owns urgent procedures, clinical decisions and individual insurance eligibility.
- **Tax and accounting** schedules consultations and directs callers to the approved portal. Professionals handle returns, sensitive documents, individual advice and private account details.

## Technology direction

The proposal identifies FastAPI, Vue, LiveKit, WebRTC, SIP, PostgreSQL, Redis, ARQ, containerised services and monitored deployments. Keep provider choices configurable. Scope knowledge caches by practice, release and language. Preserve consent text, verified facts and tool outcomes through compression. Store credentials separately from templates and logs. Validate the actual stack during implementation.
