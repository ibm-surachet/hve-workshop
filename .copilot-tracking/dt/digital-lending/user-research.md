<!-- markdownlint-disable-file -->
---
title: Digital lending user research
description: Evidence register and proposed study for branch document review
date: 2026-11-30
evidence_type: Secondary synthesis and proposed research protocol
source: .copilot-tracking/research/workshop-input/leancanvas.md
status: reported
review_status: Awaiting human review
---

## Lean Canvas basis

The [Digital Lending Lean Canvas](../../research/workshop-input/leancanvas.md) is the primary source of truth for this UX pack. Alignment date: 2026-11-30; status: draft for human review. Its reported statements remain reported; its hypotheses and unknowns never become observed findings by appearing in a journey or prototype. Session context supplies metadata only; other UX artifacts are downstream interpretations, not independent evidence.

Trace keys used across this pack refer to these exact Lean Canvas locations:

* LC-P: Findings, Problem row: reported effort reading hard copies and entering information
* LC-U: Findings, Target customer segments row and Executive Summary: branch staff, personal loans, one main branch, up to 20 staff, 09:00-18:00
* LC-V: Findings, Value proposition row: faster completion, lending sales and customer awareness/ease are desired outcomes, not demonstrated benefits
* LC-O: Findings, Core offering row and Executive Summary: document intake, extraction, possible comparison, staff review/correction before submission
* LC-C: Findings, Channels row: staff-only branch tablet concept; device/deployment/accessibility questions unresolved
* LC-M: Findings, Success metrics row: accuracy, speed and staff feedback need definitions, baselines and targets
* LC-G: Risks and Open Questions; Decisions and Feedback D3; Recommendation and Alternatives: authenticity, oversight, exception handling and non-OCR alternatives remain unresolved

Study methods, sample sizes, owners, interface controls and safeguards below are proposed responses to those gaps, not requirements already approved in the canvas. UX Q1-Q10 are local research questions, not the canvas's separately numbered Q1-Q9. No revenue, pricing or competitive claims are converted into UX requirements.

## Evidence boundary

No user interviews, contextual observations, usability sessions, or baseline measurements were conducted for this work. Reported claims below are secondary accounts, not observed user needs. Proposed research and design choices have status assumed until reviewed. Unknowns have status open question. No claims of improved accuracy, faster lending, or product approval are made.

Only non-sensitive summaries are retained. Do not add customer documents, identity numbers, income values, account information, application identifiers, recordings, or regulated data. Use wholly synthetic tasks. Raw evidence stays in an approved, access-controlled system; its approved reference, custodian, permission and retention policy must be supplied before collection. Gitignore is not a privacy control.

## Source register

All local sources were reviewed on 2026-11-30. The current user direction requires Lean Canvas grounding; it does not authorize raw customer-data access.

* S1: .copilot-tracking/research/2026-11-30/digital-lending-session-context.md, session metadata only. Status observed for artifact contents, not staff behavior.
* S2: .copilot-tracking/research/workshop-input/leancanvas.md, primary source; trace keys LC-P through LC-G above. Status reported for stated input; candidate hypotheses remain assumed. Original user statements were not independently re-observed. No other workshop-input evidence was read.
* S3: .copilot-tracking/ux-artifacts/digital-lending/branch-loan-ocr-review/sketch-structure.md, downstream partial UX structure, not an additional source of user needs. Its interface proposals remain assumed; S2 governs scope and claims.
* S4: Current user request dated 2026-11-30, authorizes design evidence, journeys, workshop planning, accessibility and responsible AI requirements. Status reported direction, not user research.

## Primary user and core job

* U1: Branch staff member assisting a personal-loan applicant. One primary role, grounded in S2 LC-U; precise role title and representativeness remain open question.
* J1: Prepare accurate, reviewable personal-loan application information from supplied documents so the application can proceed to submission. Status assumed synthesis of S2 LC-P/LC-O, to be validated with U1.
* Scope: Reported pilot of one main branch, up to 20 staff, 09:00-18:00, staff-only tablet use (S2 LC-U/LC-C). This is an intended pilot, not a participant count or completed deployment.
* Boundary: No customer self-service, creditworthiness scoring, loan approval, pricing, fraud verdict, or autonomous core-system update is authorized by this draft.

## Study goals

Proposed goals, evidence type research plan, date 2026-11-30, source S2 LC-P/LC-O/LC-C/LC-M/LC-G gaps, status assumed:

* G1: Establish how staff read documents and enter fields, including normal and exception paths.
* G2: Measure task duration, correction effort and handoff failures without storing case contents here.
* G3: Understand which source evidence staff need to verify a field and recover from extraction failure.
* G4: Test whether assisted extraction helps J1 compared with a simpler non-AI workflow improvement.
* G5: Discover device, input, language, accessibility and shared-session constraints without assuming which populations are affected.
* G6: Test whether a human-invoked document-review guidance agent adds value over the current process, a static checklist or an existing approved Copilot experience. This is a user-requested research extension grounded in LC-O/LC-G gaps, not a canvas-validated need for an agent or Microsoft 365 channel.

## Participants

No participants or completed studies are documented in the Lean Canvas; this UX work recruited no participants. Proposed sample: 4-6 staff performing J1, spanning task experience and normal/exception handling. This is a planning assumption, not a claim of representativeness or a canvas-specified sample. Recruitment owner: research lead, assignment pending.

Invite a branch supervisor, lending operations owner, accessibility practitioner, privacy/compliance reviewer and technical representative to the workshop as stakeholders, not substitutes for end users. Ask participants privately about access and communication preferences; keep personal responses outside the repo. Applicants are beneficiaries, not the selected primary user; their experience needs separately approved research.

## Observations

* O1: No observed user behavior is available in the canvas. Source S2 LC-G; date 2026-11-30; evidence type evidence-gap review; status open question.
* R1: Staff reportedly read hard-copy lending documents and key information into a system; this is described as time-consuming. Source S2 LC-P; date 2026-11-30; evidence type secondary stakeholder report; status reported.
* R2: The intended tablet concept extracts fields and may compare them against core banking information; authorization is unresolved. Source S2 LC-O/LC-C; date 2026-11-30; evidence type stated concept; status reported, not proof of availability.
* R3: Staff review and correct extracted values before submission. Source S2 LC-O and Executive Summary; date 2026-11-30; evidence type stated oversight boundary; status reported.

## Themes

* T1: Manual transcription effort is the reported problem to investigate, not a measured bottleneck (R1; status reported).
* T2: Reviewability and staff control belong in concept testing because the source explicitly retains staff correction (R3; status reported).
* T3: Extraction alone may not address collection, verification or handoff problems. Compare non-AI alternatives before choosing a direction (S2 Recommendation and Alternatives; status assumed).
* T4: Matching a stored value does not establish document authenticity or loan eligibility. Neither has supporting evidence here (S2 Risks and Open Questions; status open question).

## Proposed research method

Status assumed; date 2026-11-30; source G1-G5. Seek consent before sessions and avoid real case data in the workshop. Use synthetic document packets and authorized system demonstrations. Keep raw notes only in the approved research system. Record sanitized findings here only after custodian approval, with a source reference and evidence class.

1. Ask each staff participant to demonstrate the current sequence, handoffs and recovery on a synthetic case without suggesting OCR first.
2. Capture which stages exist, elapsed task time, fields needing correction and unresolved exceptions. Agree metric definitions before collecting a baseline; do not invent numeric targets.
3. Test the same job with the lo-fi concept and a non-AI alternative; counterbalance order where practical. Include missing information, unreadable pages, comparison unavailable and interrupted submission.
4. Ask participants to explain what is verified, uncertain and still their responsibility. Record behavior separately from stated preference.
5. Review findings with participants, preserve contradictory evidence and update the open register. Only then revisit problem framing and workshop entry readiness.

## Benefit validation and evidence capture

Evidence type proposed study; date 2026-11-30; source LC-P/LC-O/LC-M/LC-G and the user's Agent Store discovery request; status assumed. The UX UI Designer experience draft owns the detailed Store candidate and route assessment. Neither a prototype nor Microsoft capability documentation establishes end-user need.

* Baseline task: Have staff prepare a synthetic application packet using their demonstrated current method. Record task sequence, elapsed active effort, corrections, unresolved items and whether every required human review step was performed. Actual required steps and the scoring key need operations approval first.
* Comparison task: Use equivalent synthetic packets for a static checklist, proposed workbench and, only after an approved procedural source exists, the candidate guidance experience. Counterbalance order to reduce practice effects. Include a missing item, an unavailable comparison and an uncertain handoff without using live case data.
* Agent-specific questions: Do staff need procedural guidance while checking fields? Can they find and verify an authoritative answer faster or with fewer missed steps? Is Teams actually used at that point, or would an extra surface distract them? Would native Copilot, an already-approved agent or a static checklist suffice?
* Evidence of success: Correct source-backed review steps, ability to identify unknown information, preservation of human control, task completion and total effort including sign-in, navigation and verification. Check discovery/setup, citation navigation and recovery on the target tablet with the intended input/access methods.
* Decision rule: Research/operations owners agree meaningful improvement and error thresholds before evaluation, using the baseline rather than invented savings. Zero observed failures in a small formative study does not establish reliability or compliance. Keep, revise or reject each concept based on observed task evidence and unresolved safeguards.
* Evidence record: For each approved session, retain only sanitized role/task, date, method, conditions, measured result, source reference, evidence class and limitation. Raw notes/recordings remain in the approved system; its custodian and reference are unresolved. No participant identities, case contents or regulated documents belong here.

Current result: no such study has run. Observed task outcomes and benefit validation remain open question. Proposed sample sizes and measures are not research findings. Qualified human review and any certification are pending.

## Assumptions and open questions

Every entry: evidence type research gap or design hypothesis; date 2026-11-30; grounded in S2 LC-P/LC-O/LC-C/LC-M/LC-G unless stated otherwise. Owners are proposed roles, not assigned people. Review before ideation and again before any pilot. Q9/Q10 are workshop logistics from the user's workshop request, not canvas findings.

* A1 (assumed): U1/J1 is the right focus. Research lead validates against representative staff work.
* A2 (assumed): A tablet review workbench reduces effort. UX lead compares current, non-AI and assisted alternatives.
* A3 (assumed): Source-linked fields and explicit correction improve verification. UX lead tests field checking, not preference alone.
* A4 (assumed): Assisted extraction is useful. Product owner retains the option to choose no AI; validate against G4 and LC-G. Generic collaboration and task-coordination ideas remain outside the active concept. The latest request authorizes evaluating one guidance-agent candidate in the experience draft; it does not establish its benefit, existing Teams use or publication readiness.
* Q1 (open question): What is the actual sequence, time burden and error/rework baseline? Research lead obtains approved observations.
* Q2 (open question): Which documents, fields, languages and quality conditions are in scope? Operations owner provides a sanitized specification.
* Q3 (open question): Which core comparison data are authorized and reliable; what does a mismatch mean? Data owner and compliance approve rules.
* Q4 (open question): What are escalation, missing-document, partial-result and manual fallback rules? Operations owner agrees them with staff.
* Q5 (open question): Who may submit, and how are uncertain outcomes and duplicate retries handled? Product and integration owners define the boundary.
* Q6 (open question): Which device/input/access needs must be supported? Accessibility lead validates on the target tablet and with end users; affected populations remain unknown.
* Q7 (open question): Where is the approved evidence system; what are access, lawful processing, residency and retention rules? Privacy/data owner supplies approved references, not customer data.
* Q8 (open question): Which quality, fairness, latency and usability thresholds gate a pilot? RAI/operations owners approve them before evaluation.
* Q9 (open question): Who facilitates, attends, decides and records workshop outcomes? Sponsor confirms invitations and decision authority.
* Q10 (open question): Can the facilitator access the official AI Discovery Cards guide and supply the selected card content through an approved channel? On 2026-11-30 the user reported that material is unavailable and directed that card selection remain pending. Facilitator resolves before card ideation; no card content is invented.
* Q11 (open question): Is approved procedural knowledge available for a guidance agent, and do staff need it at the point of review? Research and operations owners validate G6 before any build.
* Q12 (open question): Is Microsoft 365 Copilot or Teams an approved existing work surface on the actual tablet, and are permissions/licensing available? The tenant administrator and end users must confirm; a documented capability is not tenant access.
* Q13 (open question): Who owns the proposed agent, and is the intended audience bank-internal or external customers? Sponsor/publisher must resolve this before choosing organizational sharing or a public Marketplace/Agent Store route. The canvas does not decide a commercial model.

## Artifact index

* [Journey notes and future concept](journey-notes.md)
* [Lo-fi review wireframe](wireframes/review-workbench.md)
* [Workshop plan](workshop-plan.md)
* [Accessibility and responsible AI requirements](requirements.md)
* [UX UI Designer experience draft and Agent Store assessment](../../ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md)
* [RAI requirements and guardrails draft](../../rai-plans/digital-lending/rai-plan.md)
* [Independent RAI review findings](../../rai-reviews/digital-lending/rai-review.md)
* [Accessibility requirements draft](../../accessibility/digital-lending/accessibility-plan.md)
* [Independent accessibility gap review](../../accessibility/digital-lending/accessibility-review.md)

## Delivery coverage and review state

Evidence type artifact coverage assessment; date 2026-11-30; source current files and the user's requested deliverables; status reported for document presence, not validation of user benefit.

* Design evidence: this research plan, the wireframe folder, journey notes, workshop plan and proposed requirements are persisted in this project folder with evidence metadata.
* Primary focus: U1 is the branch staff member; J1 is preparing accurate, reviewable information for submission. Both are canvas-grounded; the synthesized job wording needs human validation.
* Current/future journeys: journey notes contain the reported current sequence, known pain points, intended F1-F6 flow, recovery hypotheses and decision log.
* Workshop: the 180-minute plan includes end users/stakeholders, framing gate, conditional official-card ideation and human-owned convergence. Card selection is pending by user direction.
* Accessibility/RAI: requirements define proposed constraints, verification methods, ownership and review gates for the workbench and conditional guidance concept. No conformance or professional sign-off has occurred.
* UX UI Designer: the requested agent updated the canonical experience draft linked above with the journey, one conditional Store use case, research/success criteria, packaging/discovery/reviewability and unresolved decisions. This is AI-assisted authoring/desk review, not a completed end-user study.
* Validation status: observed user needs, benefit measurements, tenant/client access, approved procedural knowledge, human approvals and external certification remain unavailable or pending. No production implementation, package submission or publishing is authorized by these drafts.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
