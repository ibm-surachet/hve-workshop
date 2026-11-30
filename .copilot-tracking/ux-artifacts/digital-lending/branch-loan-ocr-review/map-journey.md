<!-- markdownlint-disable-file -->
---
title: Branch personal-loan experience draft
description: Canvas-grounded current journey, future experience and one conditional guidance-agent candidate
evidence_type: Secondary document synthesis; reported workflow and unvalidated concepts
date: 2026-11-30
source: .copilot-tracking/research/workshop-input/leancanvas.md
status: partial
review_status: Human review awaiting
---

# UX Artifact: Branch personal-loan document review

## Artifact Context

* Project: digital-lending
* Subject: branch-loan-ocr-review
* Mode: map-journey
* Status: partial; conditional human-review draft, not validated design
* Primary source: S1 Lean Canvas; S2 supplies session metadata only. Existing structure S3 is downstream interpretation, not independent research.
* Scope: one user role and one core job; current journey, future outline and one research-only Agent Store candidate. No deployment selected or publication requested.
* Assessment date: 2026-11-30. Source/capability desk review completed, AI-assisted, as document assessment only. End-user validation and human review remain pending.

## Observed

* O1 — Observed document state: S1 records stakeholder-reported workflow and proposed scope, with missing baselines and unvalidated benefits. This is not observed end-user behavior.
* O2 — Observed document state: S2 records the digital-lending session, OCR lending-document topic and date; it supplies no behavioral research.

No staff behavior, usability results or measured operational outcomes were observed.

## Reported

* R1 — Staff assisting personal-loan applicants reportedly read paper documents and manually enter information into a system; the combined work is described as time-consuming. Source: S1 LC-P.
* R2 — Intended pilot: one main branch, up to 20 staff, 09:00–18:00, using a staff-only tablet; applicants work through staff. This is intended scope, not deployment evidence. Source: S1 LC-U/LC-C.
* R3 — Intended offering: upload documents, extract fields, possibly compare with authorized core information, then have staff review/correct before submission. Source: S1 LC-O/LC-G D3.
* R4 — Faster completion, extraction accuracy/speed, staff feedback, lending sales and applicant awareness/ease are desired outcomes or proposed measures, not demonstrated benefits. Source: S1 LC-V/LC-M.

## Assumed

* A1 — One core job: prepare accurate, reviewable personal-loan application information for submission. This synthesizes R1/R3; staff walkthroughs must confirm wording and boundaries.
* A2 — Extraction support, source-linked review and a pause/recovery path might reduce avoidable handling effort while retaining staff control. Plausible from R1/R3, but compare against current work and a static checklist before selecting controls.
* A3 — Staff might sometimes need procedural retrieval during review/correction, and a human-invoked guidance assistant might help. LC-O/LC-G make this worth investigating; neither establishes a guidance pain or a need for an agent. Validate relevance and incremental value against reuse alternatives.
* A4 — Teams might be a suitable optional entry point only if staff already use it for this job and the exact client/tenant supports the chosen route. S1 establishes a tablet channel, not Teams use. Verify actual workflow, permissions, licensing and setup effort first.

## Unresolved

* Q1 — Current sequence beyond reading/entry, frequency, bottlenecks, corrections, exceptions and baseline effort are unknown. Proposed owners: UX researcher and branch operations; resolve through approved workflow evaluation.
* Q2 — Staff task/technical skills, tablet familiarity, language and accessibility context are **Unknown**, not absent. **Research gap:** no inclusive recruitment, co-design, accommodations or represented access needs are supplied. Agree participant accommodations and test actual task access with staff; technical assessment belongs to `accessibility`. Do not infer any affected cohort.
* Q3 — Required review steps, supported fields/documents, escalation authority, comparison authorization and submission mechanics are unknown. Proposed owner: lending operations with data/security owners; approve workflow and trusted sources before implementation.
* Q4 — Whether procedural help is needed, whether existing Copilot or an approved agent already suffices, and whether Teams is already used are open questions. Proposed owners: staff/operations and Microsoft 365 administrator; relevance and reuse evaluation precede tool selection.
* Q5 — No approved procedural corpus, tenant access, licenses, permission design or confirmed client compatibility are supplied. Proposed owners: knowledge owner, administrator, privacy/security and accessibility reviewers; obtain approvals before any tenant trial. Bank-private knowledge is not a public asset.
* Q6 — Product ownership, buyer/commercial model, support, acceptance thresholds, distribution eligibility and human approval remain open. Proposed owners must be assigned by the sponsor; no pricing or commercial offer is selected here.

Evidence inventory: **2 observed document-state entries, 4 reported entries, 4 assumptions and 6 open-question groups** above. These count synthesis entries, not independent participants or corroborating sources. **0 observed staff behaviors, 0 study participants, 0 baseline measurements and 0 supplied human sign-offs.** Repeated claims below are not additional evidence.

## Source Register and Canvas Trace

* S1 — [Digital Lending Lean Canvas](../../../research/workshop-input/leancanvas.md), primary safe summary, reviewed 2026-11-30. Stakeholder reports and hypotheses; not raw workshop research.
* S2 — [Digital Lending Session Context](../../../research/2026-11-30/digital-lending-session-context.md), metadata and evidence boundary, reviewed 2026-11-30.
* S3 — [Existing sketch structure](./sketch-structure.md), read for continuity only. Shares S1 lineage; its controls and projections do not validate needs. This pass does not update it or any prototype/Design Thinking file.

| Trace key | Location in S1 | Use and limit |
|---|---|---|
| LC-P | Findings → Problem | Reported reading/manual-entry burden; no measured severity |
| LC-U | Target customer segments; Executive Summary | Intended staff role and pilot, not a research sample |
| LC-V | Value proposition | Goals, not proven benefit or lending outcome |
| LC-O | Core offering | Proposed extraction, possible comparison and human correction/review |
| LC-C | Channels | Staff tablet intent; no Teams or Outlook adoption evidence |
| LC-M | Success metrics | Desired measures; baseline, targets and attribution unknown |
| LC-G | Risks and Open Questions; Decisions D3; Recommendation and Alternatives | Oversight, exceptions and alternatives unresolved; automation is not proof of authenticity |

Only the named safe summaries and existing UX assets were read; no other raw workshop-input files or customer records were inspected. No research, tenant access, package creation or external write occurred. Official documentation below is parent-supplied evidence, not independently refetched in this pass.

## Scenario

* User: branch staff member assisting a personal-loan applicant; precise role title unknown (R2).
* Core job: prepare accurate, reviewable application information for submission (A1).
* Starting context: paper lending documents are available to staff; collection and completeness checks are unknown (R1/Q1).
* Boundary: document preparation/review, not credit approval, authenticity certification or guaranteed funding.

## Journey Stages

| Stage | User actions | Thoughts or questions | Pain points | Opportunities | Basis and source |
|---|---|---|---|---|---|
| C1: Read paper documents | Read supplied hard-copy lending information | Unknown; no direct staff account | Reading contributes to reported time burden; severity unknown | Investigate locating and checking needed information | Reported R1; S1 LC-P |
| C2: Enter information | Key document information into a system after reading | Unknown | Manual entry contributes to reported effort; its separate burden is unmeasured | Investigate entry work and alternatives before automation | Reported R1; S1 LC-P |

This is a simple, partial current journey: only reading followed by entry is supported. Do not insert proposed OCR, agent use, review gates or submission screens into current practice. Emotions, workarounds and later steps remain unknown.

## Pain Points and Cross-Journey Findings

* **Reported:** paper reading/manual entry takes too much time (R1/LC-P); neither stage is established as the dominant bottleneck.
* **Assumed:** errors, repeated entry or rework might add effort (A2; LC-P hypothesis), but no rates or direct accounts substantiate them.
* **Open question:** difficulty finding procedural guidance is not a reported pain (A3/Q4). Product capability cannot establish demand.
* Source agreement across downstream assets is shared lineage, not independent triangulation. No current-user thoughts or satisfaction claims are inferred.

## Future Solution and Experience Outline

Conditional concept, separate from the current journey; no implementation or selected deployment is implied.

| Step | Staff experience and system intent | Basis and open boundary |
|---|---|---|
| F1: Provide documents | Staff supplies documents through the intended tablet workflow | Reported R2/R3, LC-C/LC-O; intake controls and document set open |
| F2: Inspect proposed information | Staff views extracted fields and comparison information only if authorized and available | Reported R3, LC-O; OCR and remote bank integration are not implemented or guaranteed; source-linked navigation assumed A2 |
| F3: Review and correct | Staff checks/corrects information before submission | Reported R3, LC-O/LC-G D3; exact review criteria open Q3 |
| F4: Resolve or pause | Use an approved manual/escalation path if information or guidance is missing, stale or conflicting | Assumed A2; recovery ownership and mechanics open Q3. The candidate below is optional research beside this step, not a dependency |
| F5: Hand off reviewed information | Continue to the authorized submission process after human review | Reported review boundary R3; final confirmation, submission response and duplicate prevention are undecided |

Proposed benefit is less avoidable handling effort with retained staff control, not guaranteed time savings, ROI, sales uplift, credit approval or document authenticity. LC-V/LC-M supply goals, not outcome evidence.

## One Conditional Microsoft 365 Copilot Agent Store Candidate

**Working identity: Branch Review Guidance Assistant.** Positioning: human-invoked procedural guidance for staff preparing personal-loan documents, using only approved, non-customer procedural knowledge. It is a candidate for evaluation, **not a validated need, eligible listing, existing Store agent or selected deployment** (A3; LC-O/LC-G).

* Proposed end-user benefit: help a staff member locate the applicable review/correction step, inspect its approved source and recognize when to escalate, without replacing their review. Whether this is useful or improves effort is untested.
* Proposed interaction: staff asks a generic process question without applicant details; assistant offers bounded guidance with a source reference, indicates unavailable/uncertain guidance and directs staff to the approved human escalation path. Staff verifies the source and returns to the controlled review workflow. Source freshness, citation behavior and escalation wording require evaluation.
* Knowledge/data boundary: no customer documents, identifiers, extracted values, case status or lending records in prompts, knowledge, logs, screenshots or evaluation outputs. No mailbox access, automatic messages, actions on applications, OCR service, underwriting, core lookup or bank-record updates. Do not widen permissions to manufacture eligibility.
* **Teams fit, conditional:** consider an optional Teams conversational entry only if actual existing staff workflow supports it and the precise host/client/agent route passes administrator checks (A4/Q4/Q5; M1/M6). Otherwise stop the Teams premise; keep the tablet workflow and approved checklist available. No Outlook integration is proposed.
* Declarative-agent configuration may be worth investigating for a bounded purpose and curated knowledge (M1), but reuse first. Documentation does not establish bank tenant availability or exact distribution eligibility. In particular, verify knowledge-only/line-of-business restrictions for the exact public route before any packaging commitment (M5).

### Reuse and non-agent alternatives

| Alternative | Evaluation question | Decision boundary |
|---|---|---|
| Existing native Microsoft 365 Copilot | Can available, approved capabilities already support the same source-backed procedural task? | Do not assume access to bank knowledge or licensing; prefer reuse if equivalent |
| An already approved agent | Does the tenant already have a maintained agent with the right scope, sources and permissions? | No agent inventory supplied; reuse only after owner/admin review |
| Static approved checklist | Can staff find the required step and escalation path as reliably with less setup and verification? | Prefer the simpler route if it meets the job |
| This one guidance candidate | Does constrained conversation add relevant, source-correct help beyond those comparators? | Retain only if evidence supports differentiated task value; otherwise revise or stop |

Recommendation: **research-first internal evaluation**, initially with synthetic tasks and an approved procedural excerpt or inert mock, not customer data. Such an evaluation does not imply a tenant installation, internal release or public eligibility.

## Validation Priorities and Proposed Evaluation

No interviews, recruitment or tests were conducted by this pass. The following is a future protocol, not results.

* Proposed users: 4–6 branch staff performing the one core job, with varied task experience; formative, not representative. Staff skill/access needs are unknown (Q2); agree accommodations before sessions. Operations and Microsoft 365 administrator/accessibility/privacy reviewers are stakeholders, not substitutes for staff evidence; security and knowledge owners approve relevant boundaries.
* Questions: Where does review/correction become difficult today? Is procedural retrieval needed at all? Which approved source is trusted? Is Teams genuinely already part of this work? Can staff discover, invoke, verify and leave the candidate without extra burden? When should they disregard an answer or escalate?
* Methods: first document a consented current-task walkthrough and baseline on synthetic standardized cases. Then compare current process, static checklist, native Copilot, any approved agent and the candidate where available and authorized; counterbalance equivalent tasks/order. Record unavailable comparator conditions rather than simulating product capability as fact. Include ordinary, ambiguous, unavailable-source, stale-source and out-of-scope cases. Use a mock before any separately approved tenant trial.
* Measures: relevance to actual work; correct source-backed review decisions against an operations-approved answer key; citation/source verification; complete end-to-end effort including discovery, setup, reading, correction and verification; error and overreliance; recovery/escalation; task accessibility; and discovery/setup task completion. Satisfaction alone cannot establish benefit.
* Accessibility: research must record staff task access, input preferences, assistive technology and accommodation needs without inventing a cohort. Technical review and implementation checks route to `accessibility`; no conformance assessment is performed here.

### Success criteria and acceptance inputs

All inputs below are **Assumed proposed evaluation criteria**, not observed acceptance or approved requirements. Operations, research and accountable reviewers must approve meaningful thresholds **prospectively**, before trials; no numeric pass thresholds are invented.

| Input | Proposed success evidence | Owner / stop condition |
|---|---|---|
| AC1 — Assumed: relevance and differentiation | Staff demonstrate a real procedural need; candidate adds task value beyond current work, checklist and available approved Copilot alternatives | Research/operations; stop agent direction if no incremental value |
| AC2 — Assumed: decision quality and control | Correct source-backed steps and escalation, with verified sources; record omissions, invented guidance and overreliance | Operations/knowledge owner; unresolved unsafe guidance blocks progression |
| AC3 — Assumed: total effort and access | End-to-end effort and task access meet prospectively agreed criteria without quality loss; include setup, verification and recovery | Research/accessibility/admin; unusable or unsupported client path blocks progression |
| AC4 — Assumed: data and governance | Authorized sources/permissions, no lending-data exposure, agreed ownership, support and content freshness | Privacy/security/admin/knowledge owner; absent approval blocks tenant trial |
| AC5 — Assumed: discovery and release fidelity | Staff can recognize the purpose, complete setup and invoke appropriate starters; reviewers reproduce expected behavior on the exact candidate version | Product/admin/release owner; failed exact-route review blocks distribution |

These are local evaluation hypotheses; M1–M6 inform capability constraints but do not establish end-user acceptance. LC-M business outcomes require separate baseline and attribution work; a small formative study cannot prove ROI or lending-sales impact.

## Packaging, Discovery and Reviewability: Conditional Gates

Planning notes only; no schema, manifest, package, installation, configuration or listing is generated. Marketplace and Agent Store are not interchangeable approvals. Confirm the exact component/package/host and product-specific route first (M1–M5).

| Gate | Proposed preparation and discovery detail | Outstanding evidence / approval |
|---|---|---|
| Identity and positioning | Working name above; describe branch staff, procedural review/correction and human verification. No OCR, authenticity, approval or savings claim. Use role/task-specific metadata and explicitly state exclusions | Product/operations verify actual value and distinction from native Copilot |
| Starter concepts | “Where is the approved correction procedure?”; “Which review steps need human confirmation?”; “What should I do when guidance is unavailable?” These are proposed concepts, not working starters | Test implemented responses, source references, ambiguity and recovery before listing |
| Package exactness | Track exact app/agent identity, package version and matching component definitions/assets for the selected supported host. Where applicable, M4 describes an outer Microsoft 365 app package containing manifest.json, referenced icons and supported component definitions; external services are separate | Administrator/release owner verifies current product-specific format and supported route. Cowork-specific examples are not universal declarative-agent templates; no schema versions or asset dimensions assumed |
| Customer/tenant prerequisites | Document approved corpus provisioning, knowledge permissions, supported tablet/client/Teams conditions, required licenses, administrator consent/setup and remaining customer configuration | All unknown; no broad permissions or presumed tenant availability. Licensing, ownership, buyer and commercial model stay open |
| Internal audience gate | Distinguish test sharing from organization distribution. Require an approved evaluation scope, owners, synthetic cases and access/privacy checks | Research-only recommendation; no internal release selected. Development installation is not production publication |
| External audience gate | Only reconsider public Marketplace/Agent Store after demonstrated value, exact knowledge-capability/route eligibility, tested version, verified publisher/authorized seller and applicable Partner Center review | Not ready. Private bank corpus is not public content; listing is not customer admin approval, installation or availability. No certification or acceptance guarantee |
| Listing and trust | Accurately describe implemented behavior, prerequisites and limitations; use only implemented-version screenshots with synthetic/non-sensitive content. Provide appropriate icons, support contact/process, privacy notice and terms | No implemented version, screenshots or approved legal/support assets supplied. Do not represent an HTML prototype as a Store agent |
| Reproducible review | Identify exact version/package and approved synthetic knowledge setup; walkthrough: discover → setup → invoke → inspect cited procedure → verify/escalate → return to review. Supply expected source-backed responses and explicit non-answer cases | Reviewer access without private bank credentials/data; test ordinary case, denied access, stale/missing source, ambiguous question and requests outside scope. No fabricated test results |
| Lifecycle | Assign product/release, operations/knowledge, admin, privacy/security, accessibility and support owners; record approvals, source review dates, regression checks, version/listing alignment, change communication and withdrawal/rollback process | Owners unassigned; content expiry, support response and withdrawal authority require human decisions before release |

## Reviewed Results and Readiness

| Review activity | Recorded result as of 2026-11-30 | Limit / disposition |
|---|---|---|
| Source alignment desk review | **Completed, AI-assisted — document assessment only.** Current journey limited to LC-P reading/entry; LC-O future intent and LC-G oversight retained | No staff behavior observed; reported claims not promoted to findings |
| Capability/distribution desk review | **Completed, AI-assisted — document assessment only.** One narrow procedural candidate replaces the generic collaboration list; M1–M6 support conditional capability/route questions | Parent-supplied documentation summaries, not tenant tests, eligibility decisions or Microsoft certification |
| End-user relevance, comparison and usability validation | **Pending; no results** | No staff recruited, sessions run or baselines measured |
| Technical feasibility, client/accessibility, security/privacy and knowledge readiness | **Pending / Not ready** | No tenant access, approved corpus or authorized integration evidence supplied |
| Human design review; public Marketplace/Agent Store certification | **Human review awaiting; public readiness Not ready** | No human sign-off or public submission; only a human can approve |

Unresolved blockers Q1–Q6 do not prevent this conditional draft; they block validated benefit claims, implementation/release decisions and public readiness. The next explicit action is qualified human review of this draft and prospective evaluation criteria; any later research or tenant activity requires its own authorization. This pass stops after saving and checking this file.

## Microsoft Evidence

All six references: official Microsoft documentation, **retrieved by parent 2026-11-30**, supplied as summaries; original paraphrases here. These establish documented capabilities/constraints only, not staff need, tenant entitlement or public eligibility.

* M1 — [Declarative agents for Microsoft 365 Copilot](https://learn.microsoft.com/microsoft-365/copilot/extensibility/overview-declarative-agent): a scoped named conversational experience can combine instructions, curated knowledge and supported actions/hosts. Assess reuse, permissions, target experience and licensing first.
* M2 — [Choose how to publish and distribute your plugin](https://learn.microsoft.com/microsoft-365/copilot/extensibility/publish): distinguish testing, organization distribution and public Marketplace; verify exact component/host route, standalone-agent guidance and customer setup. Development installation alone is not publication.
* M3 — [Publish your plugin to Microsoft Marketplace](https://learn.microsoft.com/microsoft-365/copilot/extensibility/publish-plugin-publicly): public submission involves an eligible tested version, publisher/seller authorization, accurate listing and legal/support material, reproducible review setup and Partner Center assessment. Listing does not grant customer installation or admin approval.
* M4 — [Package your plugin for Microsoft 365 Copilot](https://learn.microsoft.com/microsoft-365/copilot/extensibility/package-plugin): package contents must correspond to the supported component/host route; do not generalize a product-specific example into a universal agent template or hide external-service dependencies.
* M5 — [Agent Store Validation Guidelines](https://learn.microsoft.com/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines): evaluate differentiated enterprise value, truthful discovery material, functioning starters/source references/recovery and relevant clients; verify exact action/knowledge restrictions. More permissions are not a remedy for unproven value or eligibility.
* M6 — [Integrate web apps](https://learn.microsoft.com/microsoftteams/platform/samples/integrate-web-apps-overview): Teams navigation/integration requires authentication, client and entry-point validation. This is not evidence of existing staff Teams use, this app's compatibility or Store-agent status.

## Responsible AI and Accessibility Review Records

Evidence type AI-assisted draft planning and independent document review; date 2026-11-30; source linked records and their cited Lean Canvas/experience inputs; status reported for document work only. The exact named RAI Planner was used; unavailable accessibility-planning/reviewer and RAI-reviewer roles used the skill-backed equivalents approved by the user.

* [RAI planning draft](../../../rai-plans/digital-lending/rai-plan.md): 15 proposed guardrails and eight planning gap candidates; provisional capture, with hard approvals pending.
* [Independent RAI findings](../../../rai-reviews/digital-lending/rai-review.md): nine open document-review findings, including evaluation thresholds, recourse/accountability, exception/submission rules and data/knowledge-source approvals.
* [Accessibility planning draft](../../../accessibility/digital-lending/accessibility-plan.md): 14 provisional requirements, source/surface/state traceability, deciding verification methods and unresolved decisions.
* [Independent accessibility findings](../../../accessibility/digital-lending/accessibility-review.md): nine open document-review findings, including source inspection/focus return, error/status announcements, authentication/timeouts, fallback, financial confirmation and target-host acceptance.

The independent reviewers assessed this experience and the proposed DT requirements, not the concurrently authored planner outputs. No prototype source/runtime, keyboard interaction, screen reader, rendered contrast/reflow or model-evaluation checks were performed. These records are not certification, statutory classification, validated benefits or qualified human sign-off. All findings remain open until evidence and accountable human review resolve them.

The full six-phase planner workflows remain incomplete: hard gates are unconfirmed and authoritative state-schema availability blocked recovery validation. RAI state exists but is schema-unverified; accessibility state was not fabricated. Use the Markdown records as provisional drafts, not approved stateful assessments. See the [requirements review summary](../../../dt/digital-lending/requirements.md#domain-planning-and-independent-review-records) for next actions and limitations.

## Human Review

Status: **Human review awaiting**. AI-assisted desk review is not user validation, design approval, privacy/security sign-off or certification. Only a human may check the box below.

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
