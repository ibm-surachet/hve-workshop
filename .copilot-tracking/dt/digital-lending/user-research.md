<!-- markdownlint-disable-file -->
---
title: Digital lending user research
description: Evidence register and proposed study for branch document review
date: 2026-11-30
evidence_type: Secondary synthesis and proposed research protocol
source: SME context pack and existing UX structure; see source register
status: reported
---

## Evidence boundary

No user interviews, contextual observations, usability sessions, or baseline measurements were conducted for this work. Reported claims below are secondary accounts, not observed user needs. Proposed research and design choices have status assumed until reviewed. Unknowns have status open question. No claims of improved accuracy, faster lending, or product approval are made.

Only non-sensitive summaries are retained. Do not add customer documents, identity numbers, income values, account information, application identifiers, recordings, or regulated data. Use wholly synthetic tasks. Raw evidence stays in an approved, access-controlled system; its approved reference, custodian, permission and retention policy must be supplied before collection. Gitignore is not a privacy control.

## Source register

All local sources were reviewed on 2026-11-30. Their prior authorization limits describe earlier work; this user request authorizes these new design drafts, not raw customer-data access.

* S1: .copilot-tracking/research/2026-11-30/digital-lending-session-context.md, session metadata only. Status observed for artifact contents, not staff behavior.
* S2: .copilot-tracking/research/workshop-input/leancanvas.md, SME synthesis, especially Executive Summary, Findings and Evidence Log C2/C3. Status reported; original user statements were not independently re-observed. No other workshop-input evidence was read.
* S3: .copilot-tracking/ux-artifacts/digital-lending/branch-loan-ocr-review/sketch-structure.md, existing partial UX structure. Status reported for scope; its interface proposals remain assumed. S2 and S3 share lineage and are not independent corroboration.
* S4: Current user request dated 2026-11-30, authorizes design evidence, journeys, workshop planning, accessibility and responsible AI requirements. Status reported direction, not user research.

## Primary user and core job

* U1: Branch staff member assisting a personal-loan applicant. One primary role, selected for this draft from S2/S3; precise role title and representativeness remain open question.
* J1: Prepare accurate, reviewable personal-loan application information from supplied documents so the application can proceed to submission. Status assumed synthesis of S2/S3, to be validated with U1.
* Scope: Reported pilot of one main branch, up to 20 staff, 09:00-18:00, staff-only tablet use (S2/S3). This is an intended pilot, not a participant count or completed deployment.
* Boundary: No customer self-service, creditworthiness scoring, loan approval, pricing, fraud verdict, or autonomous core-system update is authorized by this draft.

## Study goals

Proposed goals, evidence type research plan, date 2026-11-30, source S2/S3 gaps, status assumed:

* G1: Establish how staff read documents and enter fields, including normal and exception paths.
* G2: Measure task duration, correction effort and handoff failures without storing case contents here.
* G3: Understand which source evidence staff need to verify a field and recover from extraction failure.
* G4: Test whether assisted extraction helps J1 compared with a simpler non-AI workflow improvement.
* G5: Discover device, input, language, accessibility and shared-session constraints without assuming which populations are affected.

## Participants

No participants have been recruited or studied. Proposed sample: 4-6 staff performing J1, spanning task experience and normal/exception handling. This is a planning assumption, not a claim of representativeness. Recruitment owner: research lead, assignment pending.

Invite a branch supervisor, lending operations owner, accessibility practitioner, privacy/compliance reviewer and technical representative to the workshop as stakeholders, not substitutes for end users. Ask participants privately about access and communication preferences; keep personal responses outside the repo. Applicants are beneficiaries, not the selected primary user; their experience needs separately approved research.

## Observations

* O1: No observed user behavior is available. Source S1-S3; date 2026-11-30; evidence type evidence-gap review; status open question.
* R1: Staff reportedly read hard-copy lending documents and key information into a system; this is described as time-consuming. Source S2 Findings/C2 and S3 Reported; date 2026-11-30; evidence type secondary stakeholder report; status reported.
* R2: The intended tablet concept extracts fields and may compare them against authorized core banking information. Source S2 Core offering and S3 Reported; date 2026-11-30; evidence type stated concept; status reported, not proof of availability.
* R3: Staff review and correct extracted values before submission. Source S2 Executive Summary and S3 Reported; date 2026-11-30; evidence type stated oversight boundary; status reported.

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

## Assumptions and open questions

Every entry: evidence type research gap or design hypothesis; date 2026-11-30; source S2/S3 unless stated otherwise. Owners are proposed roles, not assigned people. Review before ideation and again before any pilot.

* A1 (assumed): U1/J1 is the right focus. Research lead validates against representative staff work.
* A2 (assumed): A tablet review workbench reduces effort. UX lead compares current, non-AI and assisted alternatives.
* A3 (assumed): Source-linked fields and explicit correction improve verification. UX lead tests field checking, not preference alone.
* A4 (assumed): Assisted extraction or task coordination is useful. Product owner retains the option to choose no AI; validate against G4.
* Q1 (open question): What is the actual sequence, time burden and error/rework baseline? Research lead obtains approved observations.
* Q2 (open question): Which documents, fields, languages and quality conditions are in scope? Operations owner provides a sanitized specification.
* Q3 (open question): Which core comparison data are authorized and reliable; what does a mismatch mean? Data owner and compliance approve rules.
* Q4 (open question): What are escalation, missing-document, partial-result and manual fallback rules? Operations owner agrees them with staff.
* Q5 (open question): Who may submit, and how are uncertain outcomes and duplicate retries handled? Product and integration owners define the boundary.
* Q6 (open question): Which device/input/access needs must be supported? Accessibility lead validates on the target tablet and with end users; affected populations remain unknown.
* Q7 (open question): Where is the approved evidence system; what are access, lawful processing, residency and retention rules? Privacy/data owner supplies approved references, not customer data.
* Q8 (open question): Which quality, fairness, latency and usability thresholds gate a pilot? RAI/operations owners approve them before evaluation.
* Q9 (open question): Who facilitates, attends, decides and records workshop outcomes? Sponsor confirms invitations and decision authority.
* Q10 (open question): Can the facilitator access the official AI Discovery Cards guide and supply the selected card content through an approved channel? Facilitator resolves before card ideation.

## Artifact index

* [Journey notes and future concept](journey-notes.md)
* [Lo-fi review wireframe](wireframes/review-workbench.md)
* [Workshop plan](workshop-plan.md)
* [Accessibility and responsible AI requirements](requirements.md)

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
