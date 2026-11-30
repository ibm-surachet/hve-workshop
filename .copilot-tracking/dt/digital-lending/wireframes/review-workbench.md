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

## Human Review

See the full caution in [user-research.md](../user-research.md#human-review). The authoritative current surface structure remains [sketch-structure.md](../../../ux-artifacts/digital-lending/branch-loan-ocr-review/sketch-structure.md); this separate lo-fi concept is unvalidated and does not amend that artifact.

- [ ] Reviewed and validated by a qualified human reviewer
