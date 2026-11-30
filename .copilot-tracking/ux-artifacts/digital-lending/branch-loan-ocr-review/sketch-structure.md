<!-- markdownlint-disable-file -->
---
title: Branch personal-loan OCR review structure
description: Lean Canvas-grounded surface structure with unvalidated interaction hypotheses
date: 2026-11-30
source: .copilot-tracking/research/workshop-input/leancanvas.md
evidence_type: Secondary UX structure synthesis
status: reported
review_status: Draft for human review
---

## Lean Canvas basis

Primary source: [Digital Lending Lean Canvas](../../../research/workshop-input/leancanvas.md), reviewed 2026-11-30. LC-P grounds reported paper-reading/data-entry effort; LC-U/LC-C ground the primary role, pilot and staff-only tablet channel; LC-O grounds document extraction, possible comparison and human review/correction before submission; LC-G keeps exceptions and safeguards unresolved. Trace keys are defined in [user-research.md](../../../dt/digital-lending/user-research.md#lean-canvas-basis).

The structure below interprets that canvas, not earlier prototypes or inferred staff behavior. All detailed controls, processing/review indicators, layout and recovery choices remain assumed. No usability observations or measurable benefit are established. Teams/Outlook/Copilot are outside the canvas-backed surface scope.

## Artifact Context

* Project: digital-lending
* Subject: Branch personal-loan OCR review wireframe structure
* Mode: sketch-structure
* Status: partial
* Sources: .copilot-tracking/research/workshop-input/leancanvas.md, Executive Summary, Findings and Risks and Open Questions; no raw workshop evidence was read

## Observed

* None. No staff workflow was directly observed and no prototype was tested.

## Reported

* The intended pilot is for personal loans at one main branch, for up to 20 staff, during 9 a.m.-6 p.m. The intended staff-only tablet channel is reported in the canvas (LC-U/LC-C); staff's prior tablet use and familiarity with OCR are not established there.
* Staff reportedly read paper documents and enter information into the lending system (LC-P). The canvas does not quantify the proportion of human intervention.
* The proposed staff-only tablet workflow accepts documents such as payslips and ID cards, extracts fields, may compare them with core banking information, and presents results for staff review and correction before submission. Customers do not use this app directly.
* The canvas reports that no independent customer research was reviewed; no staff observation or usability evidence supports this structure. This is not a claim that no study exists elsewhere.

## Assumed

* A staged structure of document intake, extraction progress, staff review/correction, and submission handoff is a useful concept because it follows the reported workflow. Validate the sequence and terminology with branch staff before treating it as a design decision.
* A processing status and an explicit reviewed state may help staff understand OCR-assisted work. These are proposed concepts, not confirmed requirements; staff familiarity is unknown and must not be inferred.
* Accessibility needs are unknown, not absent. Review the concept with staff and assess accessibility separately before implementation.

## Unresolved

* Which documents and fields are in the pilot, and how should staff organize them?
* What tablet size and orientation are used, and does the bank have an existing design system?
* Which core banking fields are available for comparison? How should mismatches, missing values, and unreadable results be shown?
* What OCR progress, confidence, retry, correction, and exception behaviors are needed?
* What review conditions must be met before submission, and what does the tablet show after handoff?
* What authentication, privacy, retention, shared-device, and accessibility requirements constrain the screen?
* What guidance or training, if any, is needed for the reported tablet/extraction concept? Staff familiarity is not established in the canvas.

## Surface Scope

| Surface | Intended user outcome | Entry context | Source boundary |
|---|---|---|---|
| Staff personal-loan document workbench | Add loan documents and review extracted information before submission | Branch staff assist a customer applying for a personal loan | Covers the staff tablet concept only; excludes customer self-service, underwriting decisions, and backend design |

## Surface Composition

Order describes the reading and interaction sequence, not pixel placement. The physical layout, exact labels, and controls remain undecided.

| Surface | Region | Order | Content purpose | Control or content element | Visible label or affordance | Applies in state | Basis and source |
|---|---|---:|---|---|---|---|---|
| Staff workbench | Main | 1 | Provide a place to add documents for the personal-loan workflow | Document intake area | Exact control and label unresolved | Intake | Reported: user says staff add or drop loan documents in the tablet app |
| Staff workbench | Main | 2 | Make OCR activity and outcome understandable | Processing and completion feedback | Proposed status; wording unresolved | Processing | Assumed: a visible status may help staff adapt to OCR; validate with staff |
| Staff workbench | Main | 3 | Present extracted information for staff verification | Extracted fields, grouped by source document | Exact grouping and field list unresolved | Review and correction | Reported: user wants fields extracted from payslips, ID cards, and other documents; pilot document set is unresolved |
| Staff workbench | Main | 4 | Show comparison results where a core banking comparison is available | Comparison result associated with relevant extracted information | Exact presentation unresolved | Review and correction | Reported: user says comparison with core banking information may be needed |
| Staff workbench | Main | 5 | Let staff review and correct information before submission | Review and correction interaction | Exact controls and reviewed indicator unresolved | Review and correction | Reported: user requires human review and correction before submission; a separate reviewed indicator is only a proposal |
| Staff workbench | Main | 6 | Hand reviewed information to the existing submission process | Continue-to-submission action | Exact label, validation, and destination unresolved | Post-review handoff | Reported: staff review/correction happens before the submission process |

## Interaction States

| Surface | State | Entry condition | Available controls | Information conveyed | Exit condition | Basis and source |
|---|---|---|---|---|---|---|
| Staff workbench | Intake | Staff begins document handling | Document intake; exact control unresolved | Documents are being provided for extraction | Documents are available for processing; exact condition unresolved | Reported: user describes staff adding documents to the app |
| Staff workbench | Processing | Documents have been provided for extraction | Status and recovery controls are unresolved | OCR is processing or has completed; exact progress detail unresolved | Results are ready for staff review; error and retry conditions unresolved | Assumed: a distinct processing state may help staff adapt to OCR; validate with staff |
| Staff workbench | Review and correction | Extracted fields and any available comparison results are presented | Review and correction; exact controls unresolved | Extracted information and comparison results, when available | Staff has reviewed and corrected information before submission; precise gate unresolved | Reported: user requires staff review and correction before submission |
| Staff workbench | Post-review handoff | Staff has completed the required review | Continue-to-submission action; exact control unresolved | Information is ready to continue into submission | Destination and system response unresolved | Reported: user says human review precedes submission |

## State Transitions

| Surface | From state | User action or event | To state | Surface change or feedback | Unresolved behavior | Basis and source |
|---|---|---|---|---|---|---|
| Staff workbench | Intake | Staff provides documents | Processing | Begin OCR and show processing feedback | Exact supported file types, progress, partial results, and failure recovery are undecided | Reported: user describes document intake followed by extraction; visible processing feedback is assumed |
| Staff workbench | Processing | Extraction results become available | Review and correction | Present extracted fields and comparison results when available | Missing, unreadable, or mismatched information behavior is undecided | Reported: user wants extracted fields and possible comparison results presented for review |
| Staff workbench | Review and correction | Staff reviews or corrects information | Post-review handoff | Make the reviewed information available to continue toward submission | Required review checks, validation, confirmation, and final submission screen are undecided | Reported: user requires human review/correction before submission; the handoff state is a structural proposal |

## Existing Design Intent References

| Surface | Existing record or intent identifier | Relationship to this structure |
|---|---|---|
| Staff workbench | None supplied | No existing design-intent record was provided |

## Visual Prototype Projection

A local interactive visual draft is available in [prototype.html](./prototype.html). It is a non-authoritative projection for discussion; this structure remains the evidence-labelled source of truth. The prototype uses sample placeholders and does not implement OCR, core-system comparison, document storage, or submission.

The Figma projection below includes per-field review and recovery hypotheses from the [lo-fi sketch](../../../dt/digital-lending/wireframes/review-workbench.md). All visual projections remain downstream of the Lean Canvas, which governs scope and claims. Exact sample fields, gates and controls remain assumptions pending human review.

## Figma projection

Evidence type editable lo-fi wireframes and flow; date 2026-11-30; source Lean Canvas and the written UX/RAI/accessibility drafts; status assumed, awaiting human review. The user's current request explicitly authorized creation in the existing Hypervelocity Design file.

The new [Digital lending wireframes and flow page](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=17-6320) contains eight editable screens, a current/intended user-flow diagram with recovery returns, and open-decision annotations. The [wireframe record](../../../dt/digital-lending/wireframes/review-workbench.md#figma-wireframes-and-user-flow) lists every frame, source, local preview and verification limit.

This is a visual storyboard, not implemented processing or a clickable prototype. Optional procedural guidance is explicitly separated as an unvalidated research candidate rather than a canvas-established channel or user need. No finding is closed and no conformance or approval is claimed by producing these designs.

## High-fidelity browser version

Evidence type visual projection; date 2026-11-30; source Lean Canvas and this structure's proposed interactions; status assumed, awaiting human review. The user's requested [desktop browser hi-fi page](https://www.figma.com/design/bovjY6xDx5X9ayiPNAoXzo/Hypervelocity?node-id=23-6228) contains eight editable 1440 by 1060 screens with browser chrome, consistent navigation and refined visual styling. The [high-fi design record](../../../dt/digital-lending/wireframes/review-workbench.md#high-fidelity-desktop-browser-projection) records screen links, spacing/overlap/state corrections and verification limits.

Desktop delivery and concept branding remain unvalidated design choices; the canvas's reported tablet scope has not changed. Existing low-fi wireframes, source evidence and HTML behavior are not superseded or modified by this visual refinement.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
