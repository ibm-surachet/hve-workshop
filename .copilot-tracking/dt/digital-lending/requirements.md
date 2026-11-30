<!-- markdownlint-disable-file -->
---
title: Digital lending accessibility and responsible AI requirements
description: Proposed concept safeguards and verification gates for staff document review
date: 2026-11-30
evidence_type: Proposed requirements and verification plan
source: .copilot-tracking/research/workshop-input/leancanvas.md; WCAG 2.2 and NIST AI RMF as review references only
status: assumed
review_status: Awaiting human review
---

## Lean Canvas basis

Primary use-case source: [Digital Lending Lean Canvas](../../research/workshop-input/leancanvas.md), reviewed 2026-11-30; human review pending. LC-O grounds the intended intake/extraction/staff-review flow, LC-C raises tablet/accessibility questions, LC-M raises quality measurement gaps and LC-G raises privacy, oversight and exception risks. Trace keys are defined in [user-research.md](user-research.md#lean-canvas-basis).

AX1-AX7 are proposed accessibility responses to LC-C/LC-O, not requirements already specified in the canvas. RA1-RA3 and RA6-RA9 are proposed safeguards for LC-O/LC-G; RA4 responds to the canvas evidence boundary and privacy gaps; RA5 responds to LC-M/LC-G. External standards guide review methods only and cannot establish user needs, available integrations or compliance. Exact gates require human approval. The conditional agent safeguards below support user-requested research, not a canvas-confirmed need for Teams, Outlook or Copilot.

## Scope and authority

All requirements below are proposed, dated 2026-11-30, status assumed, pending qualified approval. They are original project-specific acceptance proposals, not standards quotations, completed tests, legal advice or conformance claims. The operational need remains reported, not observed. Affected populations, exact platform and applicable regulatory obligations are open questions.

Use [WCAG 2.2](https://www.w3.org/TR/WCAG22/) as the proposed web/hybrid UI A/AA baseline, pending platform and scope confirmation. A native tablet app needs platform-specific accessibility review as well. Use [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1) for qualified RAI review; this draft does not determine legal risk classification or authorize financial decision automation.

## Accessibility requirements

AX requirements apply to F1-F6 in [journey-notes.md](journey-notes.md). Proposed owner: accessibility lead with UX and engineering; not yet assigned. References identify criteria rather than reproduce their wording.

* AX1: Staff can choose documents, inspect source, edit, review, escalate and confirm without dragging or touch-only gestures. Preserve a logical focus sequence, visible focus and escape from every overlay. Verify all normal and error paths by keyboard interaction on the implemented UI. Reference WCAG 2.1.1, 2.1.2, 2.4.3, 2.4.7, 2.4.11, 2.5.7. Need R1; risk Q6.
* AX2: Every field has a persistent label and explicit review/error/comparison text. Source relationships and current values are programmatically exposed; color alone never denotes an error or match. Verify computed accessibility semantics plus human screen-reader comprehension of extraction, correction and comparison states. Reference 1.3.1, 1.4.1, 3.3.1, 3.3.2, 4.1.2. Need R3/A3.
* AX3: Processing, failure, review changes and submission outcomes are conveyed without unexpected focus moves. Verify accessibility-tree state and manual screen-reader announcements after each event; static scanning alone is insufficient. Reference 4.1.3. Need A3; unresolved Q4/Q5.
* AX4: Normal text reaches contrast 4.5:1, large text 3:1, and required control/state graphics 3:1 against adjacent colors. Support text at 200% and reflow at 320 CSS pixels without losing actions or information, with source images treated separately where two-dimensional viewing is necessary. Verify rendered states and stacked reading order on the target device. Reference 1.4.3, 1.4.4, 1.4.10, 1.4.11. Risk Q6.
* AX5: Provide touch targets at least 24 by 24 CSS pixels without relying on exceptions in this concept. Do not require a specific orientation absent an essential task reason. Verify sizes, portrait/landscape layouts and non-drag alternatives on the actual tablet. Reference 1.3.4, 2.5.8. Risk Q6.
* AX6: Before financial/application submission, provide an inspectable summary, correction path and explicit confirmation; do not submit on input change. Explain each blocking error and preserve permitted corrections on failure. Verify with synthetic mistaken-value and interrupted-submit tasks. Reference 3.2.2, 3.3.3, 3.3.4. Need R3; owner rules Q5.
* AX7: Authentication must support approved assistive/password-manager paths. Warn before session expiry and provide an accessible extension where policy permits; reconcile privacy with recovery rather than silently discarding work. Verify with security/accessibility reviewers on the actual session implementation. Reference 2.2.1, 3.3.8. Risk Q7; no authentication design yet selected.

Record exact surface/state, environment, method and result when tested. Automated static checks inform interaction and announcement requirements but cannot close them. All requirements are currently untested; neither the text wireframe nor a Figma screenshot establishes accessibility conformance.

## Responsible AI requirements

RA requirements: proposed owners are operations/product plus the named specialist. Source R2/R3 and S2 uncertainty; status assumed controls. NIST references are planning anchors, not a certification claim.

* RA1: Retain staff inspection, correction and explicit approval before submission; no automatic approval, lending decision or silent core-record update. Changed/re-extracted information invalidates affected review completion. Test with a deliberately incorrect synthetic extraction and an edit after review. Owner operations/UX. NIST accountability and human-oversight review.
* RA2: Preserve missing, unreadable and uncertain states; never invent a document value. Show source provenance. Display model confidence only if its meaning is calibrated and tested; do not equate it with correctness. Verify missing-field, poor-quality and unsupported-format cases. Owner model/data lead; NIST Measure validity/reliability.
* RA3: Separate field comparison from document authenticity, fraud conclusions and eligibility. Unavailable/stale comparison data must not appear as a match. Test unavailable, conflicting and stale records in an authorized test environment. Data owner/compliance defines freshness and comparison rules before use (Q3). NIST transparency and explainability.
* RA4: Approve lawful processing, permissions, residency, vendor/model handling, retention and deletion before real-data testing. Minimize access and stored content; do not train models on case data by default. Raw documents, extracted values and personal identifiers must not enter repository artifacts, ordinary logs or unapproved third-party tools. Verify access boundaries and deletion in an approved environment. Owner privacy/security/data custodian; NIST privacy/security review.
* RA5: Evaluate field correctness, missed fields, correction effort and exception behavior against approved ground truth for actual supported document/language/quality conditions. Examine uneven failure rates across permitted evaluation slices without assuming demographic effects or collecting protected data here. Agree per-field and critical-error thresholds before testing; no values are presently established. Owner independent evaluator/RAI lead; NIST Measure reliability and fairness.
* RA6: Offer an approved manual or escalation path when extraction cannot support J1; do not deny access to the loan process merely because automation fails. Give staff a way to report an incorrect result and request review. Test failure recovery and escalation ownership. Owner operations/RAI lead; NIST Manage and feedback review.
* RA7: Clearly distinguish draft, reviewed, pending, failed and confirmed submission. Do not retry an uncertain submission automatically; reconcile with the authorized system to prevent duplicates. Verify interrupted/pending outcomes and review reset after changes. Owner integration/operations (Q5); NIST resilience/accountability.
* RA8: Treat document content as data, not authority to change agent permissions or workflow rules. Any proposed task coordination must be bounded to approved tools and actions, with human confirmation before consequential changes. Assess trust boundaries before implementation using ordinary synthetic documents, not adversarial content in this artifact. Owner security/RAI lead; NIST security and governance.
* RA9: Keep an access-controlled record of approved model/version, review and correction events, authorized submissions and incident disposition under the retention policy. Define a pause/manual fallback procedure and accountable owner before pilot. This is an audit need, not a new logging schema; never include document values in repo evidence. Owner operations/RAI lead; NIST Govern/Manage.

## Review gates and outstanding decisions

* Research lead validates the user/job and current pain points (A1/Q1); workshop agreement alone cannot supply measured improvement.
* Accessibility lead confirms platform, users' access needs, target level and sufficient test methods (Q6); no named population is claimed excluded.
* Privacy/compliance and lending-domain owners assess applicable law, data handling, any credit-related impact and authority boundaries (Q3/Q7). No regulatory sign-off is implied.
* Model/RAI and operations owners approve supported conditions, thresholds, evaluation evidence and fallback before a pilot (Q2/Q4/Q8).
* Product and integration owners define submission authority, duplicate prevention and outcome reconciliation (Q5).

## Conditional agent-experience safeguards

Evidence type proposed evaluation constraints; date 2026-11-30; source LC-O/LC-G gaps and the user's Agent Store discovery request; status assumed. Apply only if the guidance-agent candidate advances beyond need discovery. They do not authorize real-data processing, package creation or publication.

* AG1: Use only approved procedural knowledge that the user is permitted to access. An answer must identify its source and distinguish policy from generated explanation. Unknown, conflicting, outdated or unavailable guidance must result in an explicit limitation and a route to the human owner, not an invented instruction. Validate with synthetic approved-source cases; owner operations/data steward.
* AG2: Do not request applicant documents, income, account information or case identifiers in the guidance conversation. No mailbox access, posting, core-system write, authenticity judgment or credit decision is part of the candidate. Any future data/action expansion requires a separately reviewed scope and permission design; owner privacy/security/RAI.
* AG3: Test discovery, sign-in/consent, conversation navigation, source links, unsupported requests, unavailable knowledge and return-to-workbench using the actual host/client and preferred input/access methods. The HTML workbench does not prove Copilot/Teams accessibility or compatibility. Require keyboard/assistive-technology interaction evidence and rendered zoom/reflow checks, not screenshots alone; owner accessibility/UX.
* AG4: Public names, descriptions, starter concepts, screenshots and privacy/support disclosures must match the implemented version and actual data behavior. Bank-private procedures are not public listing assets. Public eligibility and supported knowledge configuration require route-specific review; never broaden data permissions to make a listing pass; owner publisher/security/legal.
* AG5: Define ownership, approved-source freshness, user feedback, incident pause, updates, withdrawal and offboarding before pilot. Admin approval, package validation, end-user research and external certification are distinct gates; no one result substitutes for the others. Record actual results in the experience draft with review status; owner product/tenant administrator/publisher.

## Domain planning and independent review records

Evidence type AI-assisted document planning and review; date 2026-11-30; source the records below and their cited Lean Canvas/UX inputs; status reported for completed artifact authoring, not implemented controls or human approval.

* [RAI planning draft](../../rai-plans/digital-lending/rai-plan.md): RAI Planner recorded 15 proposed guardrails and eight planning gap candidates. The record is provisional capture; risk tier, statutory classification and hard gates are not confirmed.
* [Independent RAI review](../../rai-reviews/digital-lending/rai-review.md): the user-approved skill-backed RAI Reviewer equivalent recorded nine open findings against the experience draft and proposed requirements, independently of the planner output. Priorities include approved evaluation criteria, recourse/accountable decisions, exception/submission rules and data/knowledge-source approval.
* [Accessibility planning draft](../../accessibility/digital-lending/accessibility-plan.md): the user-approved skill-backed Accessibility Planner equivalent recorded 14 provisional requirements with surface/state traceability and deciding methods. Discovery gates remain unconfirmed.
* [Independent accessibility review](../../accessibility/digital-lending/accessibility-review.md): the user-approved skill-backed Accessibility Reviewer equivalent recorded nine open findings against the experience draft and proposed requirements, independently of the planner output. Priorities include source/focus return, exception announcements, authentication/timeouts, fallback, financial confirmation and actual-host agent acceptance.

All reviews are document-only. They did not inspect or test prototype behavior, measure contrast/reflow, run assistive technology, validate a model, establish observed user benefits or confer compliance. Described controls are proposed requirements, not verified protections. Findings remain open; adding these links does not resolve them.

Planner recovery limitation: the authoritative state schemas were unavailable to the planning agents. RAI state was persisted with manual contract checks but schema validity is unverified; Accessibility Planner did not fabricate a state file. Neither planning pass is a completed six-phase assessment. Restore or identify the authoritative schemas and obtain the outstanding scope/framework/tier decisions before continuing a formal planner workflow. This limitation does not invalidate the existence of the provisional Markdown requirements or independent review records.

Next action: product/operations and qualified RAI/accessibility reviewers must triage findings, assign accountable owners and agree evidence/acceptance criteria. Runtime or live prototype testing requires a separate explicit scope; none was authorized or performed in this pass.

## Human Review

The full Design Thinking caution is in [user-research.md](user-research.md#human-review). These are AI-assisted proposals and require independent accessibility, RAI, privacy and domain review; they do not constitute conformance certification or legal, regulatory or launch approval.

- [ ] Reviewed and validated by a qualified human reviewer
