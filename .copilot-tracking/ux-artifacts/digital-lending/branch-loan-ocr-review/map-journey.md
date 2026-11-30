<!-- markdownlint-disable-file -->
---
title: Branch personal-loan experience draft
description: Evidence-labelled journey with Microsoft 365 workflow hypotheses and validation research
date: 2026-11-30
evidence_type: Secondary journey synthesis and experience outline
source: Digital lending session context, SME lean canvas and related UX summaries
status: reported
review_status: Draft for human review
---

## Artifact Context

* Project: digital-lending
* Subject: Branch personal-loan document review
* Mode: map-journey
* Status: partial
* Evidence status: reported; no direct user observations
* Sources: S1-S5 and M1-M2 below; latest user request dated 2026-11-30 authorizes the Microsoft 365 benefit hypotheses and validation research
* Change review: Microsoft 365 opportunities and benefit-validation research added 2026-11-30; pending human review, not approved integration scope

## Session and Evidence Boundary

The only session-context artifact found under .copilot-tracking/ is the digital-lending session dated 2026-11-30 (S1). Its use case is OCR-assisted lending-document handling. The related SME summary (S2) identifies a personal-loan pilot at one main branch, up to 20 staff, 09:00-18:00, using a staff-only tablet. These are reported intentions, not completed deployment or study participation.

Only existing non-sensitive summaries were used. No raw workshop evidence, customer documents, regulated data or approved-system records were inspected or copied. Raw evidence must remain in its approved access-controlled source; its reference and custodian are not supplied. The session's earlier output restrictions describe that prior request; the current user request explicitly authorizes this draft under .copilot-tracking/ux-artifacts/.

Source register, reviewed 2026-11-30:

* S1: .copilot-tracking/research/2026-11-30/digital-lending-session-context.md, Session Metadata and Evidence Boundary; session metadata, not user observation
* S2: .copilot-tracking/research/workshop-input/leancanvas.md, Executive Summary, Findings and Recommendation and Alternatives; secondary stakeholder reports and unvalidated hypotheses, not raw workshop evidence
* S3: .copilot-tracking/ux-artifacts/digital-lending/branch-loan-ocr-review/sketch-structure.md, Reported and Unresolved; partial structure based on prior user statements
* S4: .copilot-tracking/dt/digital-lending/user-research.md, source register, R1-R3, A1-A4 and Q1-Q10; research synthesis and proposed study, not completed research
* S5: .copilot-tracking/dt/digital-lending/journey-notes.md, Future journey and Recovery and return paths; assumed concept, not independent evidence

S2-S5 share source lineage; their repetition does not strengthen the underlying evidence.

Microsoft capability references, retrieved 2026-11-30; original summaries only:

* M1: [Application card: Microsoft Copilot (for organizations)](https://learn.microsoft.com/copilot/plan/microsoft-365-copilot-application-card), Key features or capabilities, Limitations and human oversight guidance. Documents Teams conversation recaps/key actions and Outlook thread summaries/email drafting; also explains that generated output can be inaccurate or incomplete. This is product documentation, not evidence of staff adoption or benefit.
* M2: [Integrate web apps](https://learn.microsoft.com/microsoftteams/platform/samples/integrate-web-apps-overview), Prerequisites and Create deep link. Documents Teams web-app integration and navigation to app/tab content, with authentication and entry-point considerations. Does not establish compatibility with this tablet concept or access to core banking.

## Observed

None. Reading a source artifact is not observation of branch work.

## Reported

Staff assisting personal-loan applicants read paper lending documents and enter information into a system. The source describes this as time-consuming but gives no measured baseline. The tablet/OCR flow and staff correction gate are future intent, not observed current practice.

## Assumed

J1 is preparing accurate, reviewable application information for submission. This synthesis needs end-user validation; no emotional state or magnitude of improvement is inferred.

The intended experience below assumes assisted extraction and source-linked review will help J1. Tablet suitability, comparison access, recovery controls and benefit over a non-AI alternative remain unvalidated (S4 A1-A4; S5).

Any benefit from Microsoft 365 Copilot, Teams or Outlook remains assumed. No source establishes that the target staff use these products for this job, need chat/email handoffs, have the required licenses or can process lending information there. Documented capabilities are not validated end-user benefits.

## Unresolved

Collection, completeness checks, verification, current correction practices, submission and post-submission steps are not sufficiently described. See Q1-Q8 in .copilot-tracking/dt/digital-lending/user-research.md. No standard lifecycle stages have been invented to close these gaps.

Microsoft 365-specific questions: Which collaboration tools are already approved and used? Do communication or navigation problems materially affect J1? Which clients, licenses and tenant controls apply? Are non-sensitive process communications permitted? Who owns authentication, access and record retention? These must be resolved before any live integration test.

## Scenario

* Users: One primary role, branch staff assisting a personal-loan applicant; precise role title unknown
* Starting context: Staff have paper lending documents to process; earlier collection sequence unresolved
* Intended outcome: Information ready to proceed toward application submission; final approval is outside this job

## Journey Stages

| Stage | User actions | Thoughts or questions | Pain points | Opportunities | Basis and source |
|---|---|---|---|---|---|
| C1: Read supplied documents | Read hard-copy lending information | Unknown; no direct staff account | Reading is reported as time-consuming; frequency and severity unknown | Investigate what makes information hard to locate or verify | Reported: SME lean canvas, Problem/C2; existing sketch, Reported |
| C2: Enter information | Key document information into a system after reading | Unknown | Entry is part of reported effort; separate error/rework burden unmeasured | Investigate repeated entry and validation work before selecting automation | Reported: SME lean canvas, Problem; existing sketch, Reported |

The source supports reading followed by entry, but not every intermediate action or the full end-to-end journey. Current submission mechanics and staff emotions remain unknown. The opportunity column contains investigation directions, not proven solutions.

## Key Pain Points

* P1, reported: Reading hard-copy lending documents takes too much time according to the stakeholder account (S2 Problem/C2; S4 R1). No observed duration, frequency or severity is available.
* P2, reported: Staff manually key document information into the system (S2 Problem; S3 Reported). Whether entry is the main bottleneck, and its independent time burden, remain open questions.
* P3, assumed: Repeated entry may create correction or rework effort (S2 Problem, candidate hypothesis). No error-rate or rework observations support treating this as a finding.
* P4, open question: Missing or unreadable information, conflicting records and processing interruptions may require recovery, but current staff difficulties and workarounds are not documented (S3 Unresolved; S4 Q3-Q5). These are research gaps, not observed pain points.

## Intended Experience Outline

This is the reported concept plus explicitly assumed design scaffolding, not the current journey. Scope is staff preparation and review, not underwriting, loan approval or a guarantee of funding. Detailed concept decisions remain in S5.

1. Provide documents: Staff add personal-loan documents to the tablet. Reported intent: S2 Core offering and Channels; S3 Reported. Exact intake, document set and session controls are open questions.
2. Inspect proposed information: Present extracted fields and, only if authorized and available, comparison information. Reported intent: S2 Core offering; S3 Reported. Source-linked field navigation is assumed (S4 A3; S5 F3). Comparison is not proof of authenticity or eligibility.
3. Review and correct: Staff check the proposed information and correct errors before submission. Reported boundary: S2 Executive Summary; S3 Reported. How review completion and escalation work remains unresolved.
4. Resolve or pause: Explain missing/unreadable fields or unavailable comparison and offer an approved recovery or manual path. Assumed design proposal: S5 Recovery and return paths; the actual process and owner need confirmation.
5. Confirm and hand off: Let staff inspect a summary and explicitly confirm the authorized submission step. Assumed interaction: S5 F6; staff review before submission is reported. Receipt, pending outcomes, duplicate prevention and authority remain open questions (S4 Q5).

Expected benefit is a hypothesis: less avoidable document-handling effort while preserving staff control. It must be tested against current work and a non-AI alternative; no speed, accuracy or sales improvement is established.

## Potential Microsoft 365 Workflow Fits

Evidence type opportunity hypotheses; date 2026-11-30; status assumed unless explicitly identified as reported or documented. No option is selected for implementation. The current evidence supports investigating document-reading and entry effort (P1/P2), not asserting a communication bottleneck. The ideas below concern adjacent coordination only; they do not directly establish a solution to P1/P2 or replace OCR field review.

### B1: Catch up on an internal exception discussion in Teams

* Supported: Unreadable/missing information and exception routing are unresolved design needs (S3 Unresolved; S4 Q4), not observed collaboration pain. M1 documents that Copilot in Teams can recap conversations and organize key actions.
* Conditional workflow fit: If staff already discuss permitted process questions with supervisors in Teams, a returning staff member could request a recap, verify it against the original discussion, confirm ownership with the supervisor, and return to the controlled review app. This would sit beside intended step 4, Resolve or pause, not add a new current-journey stage.
* Potential benefit, assumed: Less effort reconstructing a discussion or identifying the next human action. Handoff frequency, missed actions and current catch-up effort are unknown; no saving is claimed.
* Boundaries: Start research with synthetic, non-sensitive discussions only. A recap is not an authoritative case status or approval. Keep customer documents/values out of prompts and chats; no auto-assignment, loan decision or core-record update. Keep an ordinary thread/manual summary as an alternative.

### B2: Return from Teams to the controlled review workbench

* Supported: A staff tablet workbench is the reported concept (S2/S3). M2 documents Teams app/tab integration and deep-link navigation in general, not an implemented workbench connection.
* Conditional workflow fit: If Teams is an existing work surface, test a clearly labelled entry point to the approved review app after a process discussion. Staff authenticate in the destination, locate their permitted work and continue field review there. Hosting in a tab versus opening an approved app/browser remains a technical and user-research question.
* Potential benefit, assumed: Less navigation or duplicate copying between collaboration and review. No evidence currently shows such switching or copying occurs; app integration could instead add friction on the tablet.
* Boundaries: This is a non-AI integration option and does not require Copilot as a concept. A link grants no authorization. Do not expose case identifiers, extracted values or customer details in link text, URLs or previews. Client compatibility, session isolation, authentication and return navigation need verification; keep the standalone app as the comparison path.

### B3: Prepare an internal follow-up message in Outlook

* Supported: Staff review/correction before submission is reported (S2/S3). An email handoff is not evidenced. M1 documents Outlook thread summarization and draft-writing assistance.
* Conditional workflow fit: If staff already use approved internal email to resolve procedural questions, they could review a thread summary, draft a non-sensitive follow-up asking for the missing instruction, verify source facts and recipients, then choose whether to send. This would support intended step 4 only when email is genuinely part of that workflow.
* Potential benefit, assumed: Less effort preparing or reconstructing internal process correspondence, while keeping the staff member in their established inbox. Neither email volume nor composition effort is known, and correction/review time could outweigh any benefit.
* Boundaries: No automatic send, fabricated commitment, customer outreach or promise of eligibility/funding. Use synthetic internal correspondence during research. Customer-facing email would require separate evidence and approval; a reusable approved template without Copilot is a viable comparison.

### Availability and data gates

Before testing actual product features, the Microsoft 365 administrator must verify licenses, enabled features, tenant policy and support on the exact managed tablet/client. Product documentation does not prove account availability. Privacy/security owners must approve data categories, recipient permissions, processing locations, retention and source-system boundaries. Do not assume existing Microsoft 365 use authorizes lending-data processing or extends protection to custom integrations.

No Copilot connector, mailbox access, app installation, tenant configuration, external publication or core banking integration has been performed. Neither M1 nor M2 establishes OCR accuracy, document authenticity, lending approval capability, adoption, time savings or financial benefit in this use case.

## Research to Validate Microsoft 365 Benefits

Evidence type proposed research; date 2026-11-30; status assumed plan. No users have been recruited, no sessions have run and no success results are available. Research lead and operations owner are proposed accountable roles; individual assignments and schedule remain open.

### Users and discovery questions

Recruit 4-6 staff who perform U1/J1, spanning task experience and exception handling, as a small formative sample rather than a representative study. Include supervisors or receiving colleagues only where staff confirm a real handoff. Involve the accessibility practitioner and Microsoft 365 administrator for client/access checks, and privacy/security/data owners for approval. They cannot substitute for end-user evidence.

Ask staff to demonstrate an ordinary and an exception path on synthetic materials before mentioning Copilot:

* Where, if anywhere, do Teams or Outlook enter the current job? What alternatives are used, and why?
* When is prior discussion needed, who supplies it, and what makes it hard to find or trust?
* What triggers a handoff, who owns the next action, and how is completion confirmed today?
* What is copied or re-entered between tools, if anything? Can the existing workflow avoid that without AI?
* What information must never enter chat, email, generated drafts or link previews? Refer policy questions to the data owner, not staff inference.
* On the actual tablet, can staff navigate, verify generated output, recover context and return to review using their preferred input/access methods?

Record observations separately from interview statements and unsupported inferences. If collaboration is absent or trivial, stop the affected concept rather than introduce Teams/email to create a use for Copilot.

### Methods and benefit-specific evidence

1. Establish a baseline through consented contextual walkthroughs and task timing with synthetic cases. Map actual entry points and handoffs. If workflow frequency is needed, use an approved short diary or sanitized aggregate summary; keep raw research in the approved system. Confirm that each candidate addresses an actual need before prototyping it.
2. For B1, compare ordinary discussion/manual recap with a Copilot-assisted recap using equivalent synthetic threads and counterbalanced task order. Ask staff to identify the issue, owner, next action and unresolved points, and verify the recap against the thread. Success evidence: correct reconstruction and source checking with lower total catch-up effort, including prompt and correction time. Record omitted or invented actions and over-reliance, not only satisfaction.
3. For B2, compare standalone app navigation with the proposed Teams entry point using an inert link prototype first. Once separately authorized, verify actual authentication and navigation in an approved test tenant/device. Success evidence: correct destination and return path, fewer wrong turns or repeated steps, no unauthorized access or sensitive preview exposure. This isolates integration value from any AI effect.
4. For B3, compare an approved reusable email template/manual thread reading with Copilot-assisted summarization/drafting on synthetic internal correspondence. Use an unsent draft or mock composer, not a live recipient. Success evidence: a complete, source-correct request to the intended recipient with less total reading/composition/review effort and no invented commitment, sensitive content or unintended send.
5. Include keyboard/preferred-input, screen-reader and zoom/reflow tasks on the actual interactive surface when available. Text sketches cannot establish accessible interaction or product compatibility. Record supported conditions and failures rather than assume a named population benefits.
6. Debrief staff and receiving colleagues about usefulness and disruption; triangulate reported preference against task results. Preserve contradictory evidence. A small formative study informs iteration, not statistical population claims or production ROI.

### Success decision and evidence record

Before trials, the research lead and operations/RAI reviewers must agree the baseline, task definitions, meaningful improvement threshold, acceptable error criteria and access/privacy stop rules. Thresholds are not set by this draft because no baseline is available. Measure end-to-end effort, including verification, authentication and context switching; generated output speed alone is not a benefit metric.

For each B1-B3 candidate, retain a sanitized record of role/task, method, client/environment, baseline and assisted results, errors/omissions, verification actions, evidence reference, status and reviewer decision. No personal identifiers, case contents or raw messages go in this repo. Count unauthorized disclosure or unintended consequential action as a stop-and-review event, not a trade-off for speed. An absence of such events in a small study does not establish privacy or security.

Advance only a candidate with observed workflow relevance, agreed task-success evidence, no unresolved blocking safeguard/accessibility findings and human owner acceptance. Otherwise iterate, retain the non-AI alternative or reject it. Do not infer improved applicant outcomes, lending sales or financial return from shorter staff communication tasks.

### Open questions for human review

* M-Q1: Do target staff already use Teams/Outlook for J1, with what frequency and pain? Owner research lead; evidence required before prioritizing B1-B3.
* M-Q2: Which precise product/client features and licenses are available on the managed tablets? Owner Microsoft 365 administrator; verify in the tenant before feature testing.
* M-Q3: Which communications/data and link destinations are permitted, and where is the approved evidence system? Owners privacy/security/data custodian; block live data and recipient tests until resolved.
* M-Q4: Do savings persist after review, corrections and switching, compared with templates or standalone navigation? Owners UX/operations; evaluate paired tasks against agreed thresholds.
* M-Q5: Who owns an exception and its authoritative status outside chat/email? Owner operations; define before trialling handoffs.
* M-Q6: Are any automation or integration changes warranted after research? Owner product and qualified reviewers; no implementation or publication approval is implied.

## Cross-Journey Findings

* The reported burden spans document reading and entry; neither is established as the dominant bottleneck.
* Existing source agreement is shared lineage, not independent triangulation.
* Proposed OCR comparison and mandatory review must not be projected backward into the current journey.

## Validation Priorities

1. Observe the current job on approved synthetic scenarios and confirm stages with staff (Q1).
2. Establish separate time, correction and exception measures before setting improvement targets (Q1/Q8).
3. Establish which information staff trust and how they recover from missing or conflicting values (Q2-Q4).
4. Compare assisted extraction with a non-AI alternative before selecting a future approach (A2/A4).
5. Establish whether Teams or Outlook belongs in the current workflow before testing the conditional B1-B3 hypotheses; use the proposed research above, not product capability claims as evidence of need.

## Human Review

Microsoft 365 workflow opportunities and validation research added 2026-11-30 are pending human review. Documented features are separated from assumed local benefits. Existing current-journey evidence remains reported and partial; no user benefit has been validated by this update.

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
