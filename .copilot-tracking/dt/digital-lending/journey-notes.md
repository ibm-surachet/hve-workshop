<!-- markdownlint-disable-file -->
---
title: Digital lending journey decisions
description: Current evidence pointer and intended future journey for staff review
date: 2026-11-30
evidence_type: Journey concept and decision draft
source: user-research.md S2/S3 and current map-journey artifact
status: assumed
---

## Current journey and pain points

The authoritative current-journey synthesis is [map-journey.md](../../ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md), mode map-journey, status partial. It contains two reported stages, reading paper documents then entering data. Time burden is reported; duration, errors, emotions and remaining stages are unknown. No observed user needs were supplied.

Primary user U1 and core job J1, source definitions, A1-A4 and Q1-Q10 live in [user-research.md](user-research.md). This draft does not reclassify them as validated.

## Future journey

Evidence type intended solution; date 2026-11-30; status assumed except where a reported source boundary is identified. These are testable design proposals, not user observations or an implementation commitment.

1. F1: Staff begin an authorized tablet session and choose a synthetic test packet. Protect the previous user's session; actual authentication and intake controls await Q2/Q7.
2. F2: Staff add documents through a labelled picker, with any drag interaction optional. Show document readiness and allow correction/removal before extraction. Need link R1; design A2; requirements AX1/AX5.
3. F3: The system proposes extracted values with source-page context and explicit unknowns. Missing/unreadable values remain missing, never guessed. If processing fails, offer retry or approved manual handling, not a completed result. Need link R1; design A3; requirements RA1/RA2.
4. F4: Where authorized, show comparison information separately from document extraction. If unavailable, show unavailable, not matched. A match is not authenticity or eligibility. R2 is reported intent; integration is unconfirmed (Q3). Requirement RA3.
5. F5: Staff inspect sources, correct values and resolve or escalate exceptions. No preselected review completion or accept-all control. Human review is the reported R3 boundary; exact gates need Q4/Q5. Requirements AX2/AX6/RA1.
6. F6: Present a review summary and require an explicit staff confirmation before submission. Rechecking after an edit or re-extraction prevents stale approval. Submission outcome, receipt and any safe retry must be unambiguous; uncertain outcomes require reconciliation, not blind resubmission. Requirement AX6/RA7; authority unresolved in Q5.

The applicant remains staff-assisted. This journey neither automates lending decisions nor guarantees funding, sales, accuracy or reduced time.

## Recovery and return paths

* Intake problem: explain which item needs attention; retain only permitted work and return to F2.
* Unreadable or missing field: link source context; allow manual handling or escalation at F5; never substitute an invented value.
* Comparison failure: distinguish unavailable from disagreement; follow owner-approved policy before F6.
* Edit after review: mark affected review items incomplete and return to F5.
* Session interruption: require appropriate reauthentication and protect retained drafts under the policy still to be defined in Q7.
* Submission uncertainty: surface pending/unknown status; do not claim success or send another application without reconciliation (Q5).

## Decision log

All entries dated 2026-11-30. Human adoption remains pending.

* D1: Focus the draft on U1/J1. Basis S2/S3; status assumed selection; validate A1 before ideation.
* D2: Preserve staff review/correction before submission. Basis R3; status reported boundary; detailed control design assumed.
* D3: Keep OCR assistance, non-AI workflow improvement and no-change alternatives open. Basis S2 alternatives and absence of measured need; status assumed exploration rule.
* D4: Keep core-system comparison optional pending authorization, never imply authenticity. Basis S2 gaps/Q3; status open question.
* D5: Use local lo-fi sketches and synthetic placeholders only. Basis current data boundary; status assumed design choice. No new Figma publication or external upload is authorized by this artifact request.

## Validation and release boundary

Have staff walk through F1-F6 using synthetic packets, including unreadable fields, mismatches, unavailable comparison and unknown submission outcome. Compare checking accuracy and task effort against the current and non-AI paths. Approve definitions and numeric thresholds before evaluation (Q8); no study results exist yet.

This is document-level concept work, not a functional service or production telemetry design. No instrumentation or telemetry vocabulary is introduced. Qualified review and the unresolved privacy, accessibility and RAI gates in [requirements.md](requirements.md) precede any implementation or pilot.

## Human Review

The full Design Thinking caution and evidence boundary are in [user-research.md](user-research.md#human-review). This concept is not validated research or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
