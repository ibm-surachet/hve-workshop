<!-- markdownlint-disable-file -->
---
title: Digital lending journey decisions
description: Current evidence pointer and intended future journey for staff review
date: 2026-11-30
evidence_type: Journey concept and decision draft
source: .copilot-tracking/research/workshop-input/leancanvas.md
status: assumed
review_status: Awaiting human review
---

## Lean Canvas basis

Primary source: [Digital Lending Lean Canvas](../../research/workshop-input/leancanvas.md), reviewed 2026-11-30; human review pending. LC-P grounds current reading/entry effort; LC-U/LC-C ground staff-only personal-loan tablet scope; LC-O grounds extraction, possible comparison and human correction; LC-M/LC-G ground outcome and safety questions. Trace keys are defined in [user-research.md](user-research.md#lean-canvas-basis).

Current staff behavior remains reported, not observed. F1-F6 are proposed interpretations of LC-O/LC-C/LC-G, not an approved workflow. Exact controls, recovery and confirmation rules remain assumed. The canvas does not establish Teams, Outlook or Copilot as current journey steps; the latest request authorizes one conditional guidance-agent research extension, not a new validated channel.

## Current journey and pain points

The authoritative current-journey synthesis is [map-journey.md](../../ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md), mode map-journey, status partial. It contains two reported stages, reading paper documents then entering data. Time burden is reported; duration, errors, emotions and remaining stages are unknown. No observed user needs were supplied.

Primary user U1 and core job J1, source definitions, A1-A4 and Q1-Q10 live in [user-research.md](user-research.md). This draft does not reclassify them as validated.

The simple current sequence, evidence type secondary report, date 2026-11-30, source LC-P, status reported:

1. Staff read the applicant's hard-copy lending documents. Reading is reported to take too much time; actual duration, triggers, frequency and staff thoughts remain unknown.
2. Staff key information into the lending system. Manual entry is reported; error/rework rates and its share of total effort are unknown.

Pain point P1 is the reported reading/entry time burden. Potential repeated work or missed steps are assumptions to investigate, not observed failures. Document collection, current checking, exceptions, submission and post-submission steps have insufficient evidence and must be mapped with staff rather than filled from a generic lifecycle.

Provisional design decisions: focus on one staff role and one preparation/review job (LC-U/LC-O), retain human correction (LC-O), and compare assisted extraction with a non-AI alternative (LC-G). Benefits remain hypotheses until the research register has source-backed task evidence.

## Future journey

Evidence type intended solution; date 2026-11-30; status assumed except where a reported source boundary is identified. These are testable design proposals, not user observations or an implementation commitment.

1. F1: Staff begin an authorized tablet session and choose a synthetic test packet. Protect the previous user's session; actual authentication and intake controls await Q2/Q7.
2. F2: Staff add documents through a labelled picker, with any drag interaction optional. Show document readiness and allow correction/removal before extraction. Need link R1; design A2; requirements AX1/AX5.
3. F3: The system proposes extracted values with source-page context and explicit unknowns. Missing/unreadable values remain missing, never guessed. If processing fails, offer retry or approved manual handling, not a completed result. Need link R1; design A3; requirements RA1/RA2.
4. F4: Where authorized, show comparison information separately from document extraction. If unavailable, show unavailable, not matched. A match is not authenticity or eligibility. R2 is reported intent; integration is unconfirmed (Q3). Requirement RA3.
5. F5: Staff inspect sources, correct values and resolve or escalate exceptions. No preselected review completion or accept-all control. Human review is the reported R3 boundary; exact gates need Q4/Q5. Requirements AX2/AX6/RA1.
6. F6: Present a review summary and require an explicit staff confirmation before submission. Rechecking after an edit or re-extraction prevents stale approval. Submission outcome, receipt and any safe retry must be unambiguous; uncertain outcomes require reconciliation, not blind resubmission. Requirement AX6/RA7; authority unresolved in Q5.

The applicant remains staff-assisted. This journey neither automates lending decisions nor guarantees funding, sales, accuracy or reduced time.

## Conditional guidance-agent extension

Evidence type research concept; date 2026-11-30; source LC-O/LC-G and the latest user request; status assumed. At F5, a staff member might request approved procedural guidance, inspect its source, then return to source-document checking and make the decision themselves. This is not an automated case assessment or a replacement for F5/F6.

The [UX UI Designer experience draft](../../ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md) owns the candidate benefit, conditional Teams fit, validation plan and Marketplace/Agent Store assessment. Before adding it to a real workflow, confirm a guidance need, an approved non-customer knowledge source, actual use of the target host, and superior task value against native Copilot or a static checklist. Existing tablet prototypes are not implementations of the agent and are not store-listing evidence.

## Recovery and return paths

* Intake problem: explain which item needs attention; retain only permitted work and return to F2.
* Unreadable or missing field: link source context; allow manual handling or escalation at F5; never substitute an invented value.
* Comparison failure: distinguish unavailable from disagreement; follow owner-approved policy before F6.
* Edit after review: mark affected review items incomplete and return to F5.
* Session interruption: require appropriate reauthentication and protect retained drafts under the policy still to be defined in Q7.
* Submission uncertainty: surface pending/unknown status; do not claim success or send another application without reconciliation (Q5).

## Decision log

All entries dated 2026-11-30. Human adoption remains pending.

* D1: Focus the draft on U1/J1. Basis Lean Canvas LC-U/LC-P/LC-O; status assumed synthesis; validate A1 before ideation.
* D2: Preserve staff review/correction before submission. Basis R3; status reported boundary; detailed control design assumed.
* D3: Keep OCR assistance, non-AI workflow improvement and no-change alternatives open. Basis S2 alternatives and absence of measured need; status assumed exploration rule.
* D4: Keep core-system comparison optional pending authorization, never imply authenticity. Basis S2 gaps/Q3; status open question.
* D5: Use local lo-fi sketches and synthetic placeholders only. Basis Lean Canvas evidence boundary and LC-G; status assumed design choice. No new Figma publication or external upload is authorized by this artifact request.
* D6: Keep generic Microsoft 365 collaboration ideas outside the active journey because they have no Lean Canvas need/channel evidence. Evaluate only the user-requested conditional guidance-agent candidate as research. No observed benefit, tenant availability or public eligibility is implied.
* D7: The user's later request explicitly authorized a Figma projection. The [wireframe and flow record](wireframes/review-workbench.md#figma-wireframes-and-user-flow) links the eight editable screens, recovery branches and design-verification evidence. This supersedes D5's earlier no-publication boundary only for the requested synthetic design projection; it does not authorize real customer data, new external integrations or implementation.

## Validation and release boundary

Have staff walk through F1-F6 using synthetic packets, including unreadable fields, mismatches, unavailable comparison and unknown submission outcome. Compare checking accuracy and task effort against the current and non-AI paths. Approve definitions and numeric thresholds before evaluation (Q8); no study results exist yet.

This is document-level concept work, not a functional service or production telemetry design. No instrumentation or telemetry vocabulary is introduced. Qualified review and the unresolved privacy, accessibility and RAI gates in [requirements.md](requirements.md) precede any implementation or pilot.

## Human Review

The full Design Thinking caution and evidence boundary are in [user-research.md](user-research.md#human-review). This concept is not validated research or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
