<!-- markdownlint-disable-file -->
---
title: Digital lending architecture design plan
description: Phase-aligned solution approaches, tradeoffs, cloud options and publication considerations
date: 2026-11-30
status: Draft for human review
---

## Scope and decision state

Use the [architecture notes](./architecture-notes.md) for confirmed inputs and
evidence limits, the [implementation plan](./implementation-plan.md) for draft
P01-P06 tasks, and the [Mermaid diagram](./architecture-diagram.mmd) for logical flows.
No plan phase or cloud architecture has human approval. These proposals do not
supersede E2/E3 or expand permission to handle sensitive evidence.

The application remains a staff-assisted document workflow. An OCR result or bank
field comparison is not proof of authenticity, eligibility or a lending decision.
Human inspection, correction and explicit confirmation remain in scope.

## P01: Scope, ownership and authority

Approach: resolve the proposed platform, document/field scope, actor permissions,
processing permissions, data classification, residency, retention, vendors and
system ownership before selecting deployment units. Approve quality/freshness and
recovery criteria with named owners; unknown values are not defaults.

Tradeoff: delaying a service choice slows provisioning but avoids committing to a
hosting or data-processing model the bank cannot approve. A bank-managed deployment
and publisher-hosted service have different operating, isolation and legal duties.

Cloud architecture: Azure is an option to evaluate, not a selected deployment.
Subscription, tenant, region, identity provider, device management and private
connectivity remain decisions. Do not infer them from the tablet channel.

Well-Architected concerns: Security requires a permission/handling boundary;
Reliability needs business impact and recovery objectives; Cost Optimization needs
approved volumes and cost owners; Operational Excellence needs accountable review
and change owners; Performance Efficiency needs workload and latency evidence.

Follow-up `SEC-P01` / `P01-T01`: security/privacy/data owners approve the boundary
and data-handling record. Verify synthetic-only test scope and the absence of raw
customer values in repository artifacts before dependent work starts (E2 RA4/RA8).

## P02: Six-state experience

Approach: use synthetic inputs for empty intake, processing, review/correction,
exception recovery, summary and outcome states. Source context and per-item review
are reachable without a side-by-side-only or touch-only layout. Re-extraction or
correction resets affected review completion. Summary navigation never submits.

Tradeoff: an explicit review step adds effort but prevents OCR proposals from being
presented as verified values. A richer desktop-like layout must not prevent tablet
reflow, keyboard access or assistive-technology comprehension.

Cloud architecture: no cloud is required for a static synthetic prototype.
Browser/hybrid/native platform and an approved host are unresolved. Do not add a
backend, Microsoft 365 permissions or real document storage to test screen order.

Well-Architected concerns: Security includes shared-device exposure and clear
session behavior; Reliability includes recoverable corrections; Cost Optimization
favors validating the experience before paid processing; Operational Excellence
requires repeatable synthetic tasks; Performance Efficiency includes perceived
progress and usable feedback rather than fabricated percentage/latency claims.

Follow-up `SEC-P02` / `P02-T01`: UX/security owners specify sign-out, session expiry,
per-case access and safe recovery. Verify that edited values cannot retain stale
review approval, and that no consequential action fires on input change (AX6/AX7,
RA1). Manual/escalation options still require operations approval.

## P03: Extraction and normalized proposed fields

Approach: evaluate extraction and normalization as a source-preserving logical
capability. Preserve document/page references, missing/unreadable/uncertain states,
version provenance and human correction. Do not fabricate missing values or claim
confidence equals correctness. Define a normalized field contract only after P01.

User-requested evaluation candidates include payslips, ID documents, 6-12 months
of statements across banks such as SCB/KBank/TTB, house registration, passbooks,
refinancing and guarantor documents. These are candidate conditions from the
conversation, not an approved support matrix. Layout, language, page continuity
and bank variation need measured coverage; no universal format support is promised.

Tradeoff: managed OCR can reduce model operations but adds vendor, residency and
per-page cost considerations; a bank-approved alternative can improve control but
increase implementation/evaluation effort. Generic extraction alone may not
provide the normalized financial fields operations needs.

Cloud architecture: Azure AI Document Intelligence is a candidate OCR service;
bank-approved storage/processing alternatives must be compared. Azure Blob Storage
or an existing approved document store are candidate storage choices only if
retention, access and data processing are approved. No queue, database, model
training pipeline or API is mandated or drawn without a design decision.

Well-Architected concerns: Security covers upload validation, per-case access,
approved vendor handling and preventing document content from controlling actions;
Reliability covers explicit extraction failure and resumable review; Cost
Optimization considers pages/reprocessing/retention; Operational Excellence records
approved version and evaluation evidence; Performance Efficiency measures actual
document conditions and volume rather than assuming throughput.

Follow-up `SEC-P03` / `P03-T01`: model/data/security owners approve input size/type
limits, processing isolation, access and deletion behavior. Test authorized
ground-truth cases for unsupported/poor-quality documents, source provenance,
review reset and ordinary extraction failure; no adversarial test content is
created here (RA1/RA2/RA4/RA5/RA8/RA9).

## P04: Comparison and submission contracts

Approach: establish authorized reference reads, comparison freshness and explicit
unavailable/conflicting/stale states. Bind final staff confirmation to the reviewed
data version. Agree submission identifiers, duplicate prevention and reconciliation
with the real destination owner before any consequential integration.

Tradeoff: direct synchronous calls can simplify a small workflow but couple staff
progress to bank-system availability. An asynchronous adapter can decouple delays
but requires durable state and reconciliation. Neither is selected; an unknown
outcome cannot be treated as failed or retried blindly.

Cloud architecture: a bank-approved API/adapter runtime is a candidate. If Azure
is approved, evaluate App Service or Container Apps against the selected runtime,
operations model and bank connectivity. Hosting does not imply a public endpoint,
a particular identity flow, or that an adapter already exists.

Well-Architected concerns: Security enforces caller, case and action permissions;
Reliability requires duplicate prevention and authoritative outcomes; Cost
Optimization considers support/reconciliation overhead; Operational Excellence
requires contract/version ownership and controlled audit access; Performance
Efficiency considers comparison latency, timeouts and dependency limits.

Follow-up `SEC-P04` / `P04-T01`: integration/security owners approve contracts and
least-privilege read/write separation. Test denied access, unavailable/stale
comparison, changes after review and interrupted/duplicate submission in an
authorized non-production system (RA1/RA3/RA7/RA9). Do not use an agent instruction
as authorization and do not infer an OBO/token scheme before choosing the surface.

## P05: Controlled deployment and pilot operations

Approach: after architecture approval, define environment-specific deployment,
release/rollback, recovery, pause/manual fallback, monitoring, deletion and support
procedures. Validate end-to-end workflow and specialist gates before any real-data
pilot; no cloud resources are provisioned by this request.

Tradeoff: managed services can reduce operational work but do not remove data,
availability or support responsibilities. Single-region simplicity versus more
complex recovery must follow approved impact/recovery requirements, not an assumed
enterprise topology or an invented availability percentage.

Cloud architecture: Entra ID, Key Vault and Azure Monitor are candidates for
identity, secrets and operations only if Azure is chosen. Select environments,
network ingress/egress, storage, backup, deployment identity and resource ownership
explicitly. Their absence in the diagram means undecided, not unnecessary.

Well-Architected concerns: Security requires scoped deployments, retention and
incident access; Reliability requires restore and rollback evidence; Cost
Optimization needs budgets, paid-service and retention estimates; Operational
Excellence needs safe releases, runbooks and accountable support; Performance
Efficiency needs representative load, queueing if selected, and dependency tests.

Follow-up `SEC-P05` / `P05-T01`: platform/security/operations owners verify artifact
provenance, least-privilege deployment, access, recovery/deletion, non-sensitive
diagnostics and incident ownership. Do not put documents, extracted values or
identifiers in ordinary logs. Specialist review, not a diagram, authorizes pilot.

## P06: Conditional publication architecture

This is publication-needs analysis, not a requirement to build an agent or sell the
workflow. Keep an internal bank pilot, a commercial software offer, and a Microsoft
365 companion surface as separate decisions. A public listing does not authorize
data access to a customer's bank systems.

### Microsoft Marketplace

Per the offer guide [M2], select offer type from delivery, ownership and commerce:
publisher-hosted SaaS and customer-deployed Azure Application are candidate routes,
not interchangeable hosting labels. App Service/Container Apps are hosting options,
not Marketplace offer types. No offer type, plan, price, fee, billing unit or market
is selected. Commercial/pricing planning requires a separate product/finance decision.

Packaging: verify the chosen route's current schema, deployable/package boundary,
identity, version, permissions and technical validation before producing a package.
Do not create a generic ZIP and describe it as certification-ready. SaaS fulfillment
and entitlement integration require route-specific planning if transacting.

Discoverability: describe only tested behavior; provide accurate capabilities,
supported document conditions, accessible assets, privacy/terms/support links,
prerequisites and onboarding. No claim of universal bank support, fraud verification,
automatic lending approval or Microsoft endorsement is justified.

Supportability/integration: identify installation or activation owners, tenant and
endpoint configuration, contracts, entitlement checks, cancellation/offboarding,
compatibility, incidents and retirement. Customer Azure costs, backend operation,
Microsoft licenses and commercial software charges must remain distinguishable.

### Microsoft 365 Copilot Agent Store

Assess whether a companion agent solves a stated staff task; no such task or agent
shape is confirmed. If selected, compare declarative versus custom-engine needs
using route-specific evidence. Do not expose raw lending packets to chat as a
convenience or bypass the workbench's human-confirmation boundary.

Current publishing guidance [M3/M4] distinguishes test sharing, organizational
distribution and public Marketplace publication. Package support depends on the
authoring tool, capabilities and target experiences. These sources discuss plugin
packages and do not prove eligibility for every standalone agent or that an item
will appear in every Agent Store experience.

Packaging: verify the exact supported app/plugin/agent artifacts, manifests,
versioned contracts and final package validation for the selected route. Package
metadata and connection definitions do not deploy or secure the remote backend.

Discoverability: agree the intended tenant/users/experience, name, listing,
conversation starters, supported actions and prerequisites; test actual discovery
and use. Public publication is not customer admin installation, user availability,
consent, connection or entitlement [M3].

Supportability: hand off exact identity/version, permissions, setup, licensing,
external dependencies, diagnostics, recovery, support, update and retirement
ownership. Tools Registry and Agent Registry are distinct inventories under the
current guidance [M3]; verify controls in the actual tenant.

Integration expectations: choose the API/OpenAPI, MCP or other supported surface
only after defining the user task. Authentication support differs between API
plugins, MCP declarative actions and outer package connectors [M5]. Validate tokens
and tenant/user/case/action permissions server-side; installation or natural-language
instructions cannot establish entitlement. Tenant/account availability is unverified.

Tradeoff: Microsoft 365 distribution may improve access to a justified companion
task but adds packaging, consent, operations and data-boundary obligations. It is
not needed to validate the tablet review workflow.

Cloud/Well-Architected concerns: an optional agent frontend would not replace the
approved backend, human confirmation or support model. Evaluate isolation and
authorization (Security), dependency/outcome recovery (Reliability), separate
Microsoft/backend/model costs (Cost Optimization), lifecycle/tenant support
(Operational Excellence), and tool latency/capacity (Performance Efficiency).

Follow-up `SEC-P06` / `P06-T01`: publishing/tenant/security owners verify exact
surface permissions, package/listing consistency, authorized actions, entitlement,
data disclosures and offboarding before any distribution. Verify current
certification policies for this financial-services scenario; eligibility is not
assessed or guaranteed. No submissions or publisher sign-ins are authorized.

## Microsoft IQ relevance and open questions

The term "Microsoft IQ" is ambiguous. Assessment assumption: Work IQ may be the
intended product; this is not a user decision. [M6] describes a Work IQ CLI/MCP path
to Microsoft 365 information. That does not establish authorized lending-data
access, a core-banking connector or a required runtime dependency.

Work IQ Dev Tools appears in current plugin authoring/publication guidance [M3/M4].
Its role as development tooling is distinct from adding Work IQ data access to this
product. Neither tool is installed or authenticated in this task.

No confirmed requirement uses Microsoft 365 mail, meetings, Teams messages or
enterprise knowledge. Therefore do not add a Work IQ connection, indexing pipeline,
Microsoft 365 grounding or IQ component/arrow to the architecture. If the intended
product is Fabric IQ, Foundry IQ or another service, relevance remains unassessed
until product identity and an authorized use case are supplied.

Open questions for `P01-T01`/`P06-T01`: Which IQ product and staff task? Which
approved data source and permissions? Is a companion agent needed at all? Which
tenant, licenses, release status and residency constraints apply? Would any proposed
grounding cross the raw-document boundary? Owners: product, bank data/security and
tenant administrators. No new requirement is inferred from the product name.

## Evidence and validation

E1-E4 are defined in the architecture notes. Public guidance was retrieved on
2026-11-30; titles and canonical URLs below identify the evidence actually read.
Only generic guidance is verified; no tenant, seller account, subscription,
certification, deployable service configuration or product eligibility was checked.

* M1: [Microsoft Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/pillars). Used for pillar coverage, not a workload assessment result.
* M2: [Publishing guide by offer type](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type). Used to separate offer types and delivery options.
* M3: [Choose how to publish and distribute your plugin](https://learn.microsoft.com/en-us/plugins/publish). The previous Copilot publishing URL redirected here; route scope was preserved rather than assumed universal.
* M4: [Publish your Microsoft 365 Copilot plugin to Microsoft Marketplace](https://learn.microsoft.com/en-us/plugins/publish-plugin-publicly). Used for package, listing, publisher, support and separate submission/publication considerations.
* M5: [Configure authentication for MCP and API plugins](https://learn.microsoft.com/en-us/plugins/plugin-authentication). Used to flag surface-specific authentication differences; no scheme was selected.
* M6: [Microsoft Work IQ CLI](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/cli). Used only to evaluate conditional relevance, not to approve customer-data access.

Security actions `SEC-P01` through `SEC-P06` are proposed follow-ups tied to the
implementation phases, not confirmed exploitable vulnerabilities or completed
controls. Current implementation drift is not assessed. No environment testing,
runtime security audit, conformance check, cloud provisioning or publication occurred.
The bounded independent design review retained these same phase-linked gates and
confirmed no exploitable vulnerability from the available design-only evidence;
see the notes' security review disposition. This does not close any implementation control.

## Human Review

- [ ] Implementation phase order and architecture assumptions reviewed by qualified owners
- [ ] Security, deployment, support and optional publication follow-ups accepted by accountable humans
- [ ] Data processing, integrations and any IQ scope independently approved before implementation
