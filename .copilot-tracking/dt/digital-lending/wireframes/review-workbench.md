<!-- markdownlint-disable-file -->
---
title: Branch review workbench lo-fi sketch
description: Synthetic-only staff tablet concept for testing document review
date: 2026-11-30
evidence_type: Annotated low-fidelity text wireframe
source: .copilot-tracking/research/workshop-input/leancanvas.md
status: assumed
review_status: Awaiting human review
---

## Lean Canvas basis

Primary source: [Digital Lending Lean Canvas](../../../research/workshop-input/leancanvas.md), reviewed 2026-11-30; human review pending. LC-U/LC-C establish intended staff-only tablet scope; LC-O supports intake, extraction, possible comparison and staff correction before submission. LC-G identifies exception and oversight gaps. Trace keys are defined in [user-research.md](../user-research.md#lean-canvas-basis).

The layout, source navigation, per-field reviewed indicator, recovery buttons and summary gate are assumed design responses to these gaps, not canvas-approved features. Fields/documents are placeholders, not an approved specification. No observed behavior or measured benefit supports the sketch yet. Microsoft 365 collaboration is not in its canvas-grounded scope.

## Concept boundary

One staff-only tablet workbench for U1/J1, not a validated UI, real case, executable prototype or implemented accessibility claim. Layout, labels, tablet size and orientation need staff testing (Q6). Only placeholders are shown; never insert real documents or extracted data.

```text
+------------------------------------------------------------------+
| Document review                         Staff session [End session]|
| Step: Review information                  Draft / not submitted    |
+------------------------------------------------------------------+
| 1. Documents                                                     |
| [Choose documents]   [Remove selected]                            |
| Synthetic packet A                  Ready / Needs attention       |
+-------------------------------+----------------------------------+
| 2. Source                     | 3. Proposed information           |
| [Previous page] [Next page]    | Field label: [value placeholder]  |
| [Zoom in] [Zoom out]           | State: Not yet reviewed           |
| [Source context]              | Source: document and page         |
|                               | [Inspect source] [Edit]           |
| No customer image             | [Mark reviewed]                   |
| included in this sketch       |                                  |
|                               | Comparison: Unavailable           |
|                               | Not a document authenticity check |
+-------------------------------+----------------------------------+
| 4. Attention needed: missing / unreadable / conflicting items      |
| [Return to item] [Retry extraction] [Use manual process] [Escalate] |
+------------------------------------------------------------------+
| Review progress: [count placeholder]                              |
| [Back to documents]                   [Review submission summary] |
+------------------------------------------------------------------+
```

## Annotations and evidence

* Region 1 supports F2/R1. Choose documents is an alternative to drag-only intake (AX1/AX5). Actual file types and limits await Q2.
* Regions 2-3 support F3-F5/A3. Source context is reachable without relying on a visual side-by-side layout. Reflow can stack regions; reading/focus order remains document, field, state, source, edit, review.
* Proposed values are explicitly not staff-confirmed values. Mark reviewed is per item, not an accept-all shortcut; changing a value or source invalidates the affected review state (RA1).
* Comparison distinguishes unavailable, disagreement and available result with text, not only color (AX2/RA3). No green success badge implies legitimacy.
* Region 4 supports F3-F5/Q4. User actions are proposed; manual and escalation routes require operations approval before testing as real capabilities.
* The bottom action opens a summary, not immediate submission. Show unresolved blockers and the reason progression is blocked. Final confirmation belongs to a separate summary state (AX6/RA7).

## States to prototype

Evidence type interaction hypotheses; date 2026-11-30; source S3 unresolved states and A2/A3; status assumed:

* Empty intake: labelled picker and requirements, no invented document list.
* Processing: progress description, cancellation where safe, and an announced status without stealing focus (AX3).
* Ready for review: source-linked fields, unknown values explicit, review incomplete by default.
* Exception: readable error plus correction or escalation route, no silent fallback.
* Summary: corrections and unresolved issues visible; explicit confirmation only when owner-defined review gates are met.
* Pending outcome: prevent duplicate action; distinguish pending, failed and confirmed submission (RA7).

## Test prompts

Ask staff to find a synthetic extraction mistake, explain an unavailable comparison, correct a field and return to source, recover from unreadable input, and explain what the final action will do. Observe errors and recovery, not only stated preference. Run keyboard, assistive-technology and zoom/reflow tests on an interactive prototype later; this text sketch cannot establish conformance.

## Companion guidance concept boundary

Evidence type annotation for research; date 2026-11-30; source LC-O/LC-G and the user's Agent Store discovery request; status assumed. The workbench sketch is the core tablet concept; it does not depict or implement a Store agent. If staff demonstrate a procedural-guidance need at review time, test a separate human-invoked guidance interaction and return to field checking. Do not add an always-on assistant, auto-correction or customer-data chat by inference.

The [UX UI Designer experience draft](../../../ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md) records the candidate benefit, host/channel assumptions and validation questions. Test a static checklist and existing approved tools as alternatives. A new screenshot or visual mockup is not evidence of public readiness or validated user benefit.

## Figma wireframes and user flow

Evidence type editable lo-fi design projection; date 2026-11-30; primary source Digital Lending Lean Canvas LC-P/LC-U/LC-O/LC-C/LC-G and the cited UX/review drafts; status assumed. Human review is awaiting. The user explicitly authorized this Figma projection; no customer or regulated data was uploaded.

Destination: [Digital lending - Wireframes and flow](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6320), a new page in the existing Hypervelocity Design file. The page uses editable text, native shapes and subscribed Carbon library instances, not flattened UI screenshots. It is a visual storyboard and flow diagram, not a functional or click-through application.

* [Current and intended user flow](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6320): reported paper-reading/entry sequence, proposed preparation/review/handoff flow, manual recovery, optional guidance and unknown-outcome reconciliation with return arrows
* [WF01 Add documents](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6379): staff-only synthetic intake; format/field rules unresolved
* [WF02 Extraction](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6433): illustrative processing and cancellation, not measured performance
* [WF03 Field review](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6481): source context, a deliberate synthetic transcription error, per-field review and unavailable comparison
* [WF04 Exceptions](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6580): missing value, disagreement, correction/manual route and a blocked continue action
* [WF05 Summary](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6652): inspectable sample summary, unchecked explicit confirmation and disabled handoff
* [WF06 Unknown outcome](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6694): authorized status reconciliation before any retry; no duplicate submission
* [WF07 Manual route](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6739): pause, return to draft, unresolved ownership and applicant recourse
* [WF08 Guidance candidate](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6784): separately labelled research hypothesis, no approved corpus or case-processing capability
* [Open review decisions](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6830): evidence limits, accessibility proposals and RAI decisions still needing humans

Design verification on 2026-11-30 confirmed eight 960 by 820 frames, 168 editable text nodes, component instances, no detected text outside the screen-frame bounds, disabled unchecked confirmation and 44-pixel-high checkbox instance targets. Flow and representative review/summary renders were visually inspected. These checks do not establish interaction, screen-reader, responsive-layout or WCAG conformance, and do not close any RAI/accessibility finding.

Local render previews are derived evidence, not the source of truth:

* [User-flow preview](figma-flow-preview.png), evidence type rendered projection, date 2026-11-30, source the Figma flow above, status assumed design
* [Field-review preview](figma-review-preview.png), evidence type rendered projection, date 2026-11-30, source WF03, status assumed design
* [Summary preview](figma-summary-preview.png), evidence type rendered projection, date 2026-11-30, source WF05, status assumed design

The Lean Canvas and written UX evidence govern scope; the projection does not validate its hypotheses. The user directed that the earlier Page 1 be left as it is when its circle was not returned during verification; no restoration was performed.

## High-fidelity desktop browser projection

Evidence type editable high-fidelity visual projection; date 2026-11-30; source Lean Canvas LC-P/LC-U/LC-O/LC-C/LC-G and the written UX/RAI/accessibility drafts; status assumed. Awaiting human review. The user's browser-format and UI-fix requests authorize this separate visual exploration, not a new validated production channel. The canvas still reports a staff-tablet pilot.

Destination: [Digital lending - Browser hi-fi](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6228), page 22:398. Eight editable 1440 by 1060 screens use browser chrome, a shared application header/sidebar, Carbon controls, IBM Plex Sans and concept color tokens. The low-fi page and HTML prototype are unchanged by the hi-fi UI correction pass. The visual brand and layout are proposals, not approved bank identity or tested usability.

* [HF01 Document intake](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-5980)
* [HF02 Extraction](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6113)
* [HF03 Three-field source review](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6228)
* [HF04 Exception handling](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6425)
* [HF05 Confirmation summary](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6568)
* [HF06 Unknown handoff outcome](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6705)
* [HF07 Manual support](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6826)
* [HF08 Conditional guidance concept](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6940)
* [Browser concept and evidence notes](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-7059)

UI correction findings and delivered changes:

* Separated title/badge text bounds and corrected the outcome timeline label that extended beyond its card.
* Added the third synthetic review field so the displayed fields, review count and summary agree. The example field set remains unapproved, not inferred pilot scope.
* Set each screen's active workflow stage rather than highlighting review everywhere.
* Standardized secondary-action colors, field/check spacing and the upload-zone/document-row padding.
* Repositioned supporting component masters so they no longer overlap in the component area.
* Preserved disabled unresolved-exception, unchecked-confirmation and duplicate-submission actions, along with explicit uncertainty and synthetic-content notices.

Verification: a geometry audit across all eight frames found zero visible text overflow against immediate parent bounds and zero sibling-text bounding-box overlaps after correction. Intake, field-review and summary renders were visually inspected; screenshots informed spacing changes. The original eight low-fi frames were confirmed present. These are visual/document checks, not live interactions, responsive behavior, screen-reader tests or accessibility/RAI sign-off. No prototype navigation or processing behavior is implemented by these Figma screens.

Derived local previews, each dated 2026-11-30, evidence type rendered projection, status assumed design, source the corresponding high-fi frame above:

* [Browser intake preview](figma-browser-intake-preview.png)
* [Browser field-review preview](figma-browser-review-preview.png)
* [Browser summary preview](figma-browser-summary-preview.png)

Screenshot-specific intake refinement on 2026-11-30: centered the upload icon, heading, helper text and picker button on the dropzone's shared axis; centered the count badge and set consistent document-row spacing. Figma geometry confirmed every upload element centers at local x=406 and remains inside the padded dropzone. The [corrected intake detail](figma-browser-intake-detail.png) is a rendered projection of HF01, evidence type visual verification, source Figma frame 23:6069, status assumed design; it was visually inspected. No workflow or evidence status changed.

Button refinement on 2026-11-30: standardized all 16 high-fi button instances, including disabled states, to 48-pixel height with symmetric content padding of 24 pixels horizontally and 12 pixels vertically. Removed the inherited asymmetric 16/64-pixel content padding and the intake button's double outer gutter. All visible labels are centered horizontally and vertically, fit the padded content width, and retain the original button widths and enabled/disabled states. Figma geometry verified zero label-center offset for every button. The [disabled-button preview](figma-browser-button-padding.png), evidence type rendered projection, source HF01 Start extraction button 23:6105, date 2026-11-30, status assumed design, records this pass. Earlier full-screen previews record the prior layout checks and are not authoritative for the final button alignment; the linked editable Figma screens are current. No low-fi or HTML controls were changed.

## Human Review

See the full caution in [user-research.md](../user-research.md#human-review). The authoritative current surface structure remains [sketch-structure.md](../../../ux-artifacts/digital-lending/branch-loan-ocr-review/sketch-structure.md); this separate lo-fi concept is unvalidated and does not amend that artifact.

- [ ] Reviewed and validated by a qualified human reviewer
