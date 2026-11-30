---
title: Digital lending provisional accessibility requirements
description: Document-only discovery draft with proposed requirements and undecided verification gates
evidence_type: Secondary source synthesis and provisional requirements draft
date: 2026-11-30
source: Supplied Lean Canvas, session metadata, UX journey and DT supporting summaries
status: assumed
review_status: Awaiting qualified human review
---

## Planning status and resume boundary

Document-only draft planning, not a runtime audit, legal assessment, completed six-phase plan or conformance statement. Current phase remains `discovery`; discovery, framework selection, standards mapping, plan-risk assessment, impact/evidence and backlog-handoff gates are all unconfirmed. Drafting authorization is not confirmation of any of those gates. No Phase 6 work or backlog items were generated.

The required authoritative schema, scripts/linting/schemas/accessibility-state.schema.json, is absent from this workspace. Exact-path read, workspace file discovery and local Git tree/history checks did not locate it. A subsequent attempt to check other local artifact roots was denied and was not retried. No schema was fetched, recreated or substituted. Consequently state.json was **not written**: a resumable state conforming to the actual schema cannot be established or validated here. This is a planning-tooling blocker, not an accessibility failure.

Intended state path: .copilot-tracking/accessibility/digital-lending/state.json. Restore access to the authoritative schema before creating state. Preserve `phase: discovery`, all six gates unconfirmed, no assessment tier, no escalations and no official control coverage. Initialize all five framework entries as unselected (`enabled: false`, without an exclusion/disabled bundle) according to the identity protocol and actual schema. Do not mistake that scaffold for framework exclusion. Keep the proposals below outside confirmed selections/mappings until their gates are met.

The parent reports that the full canonical Accessibility Planning disclaimer was displayed at launch. This pass did not independently observe its display timestamp. No user acknowledgement or notice timestamp is invented, and no noticeLog was written. The actual UTC clock was checked during this pass; the check is not evidence of when the parent displayed the notice. The canonical disclaimer is retained below for review.

## Scope and evidence classification

Primary user: branch staff assisting personal-loan applicants. Applicants are beneficiaries, not confirmed direct users of a customer-facing app. The intended staff-only branch tablet/workbench is reported; operating system, browser versus native delivery, keyboard/input support, deployment and exact client versions remain unknown. One main branch/up to 20 staff is intended pilot scope, not observed users or a research sample.

The optional procedural-guidance conversation in Copilot/Teams remains a conditional research candidate. It is not an established channel, implemented integration or authorization to process case data. AI-assisted artifact authoring and OCR extraction do not establish AI-generated UI. Generated conversational guidance is distinct from dynamically generated interface controls; dynamic UI, alt-text and caption generation remain discovery questions, not positive screening findings.

No disabilities, demographic groups, functional access needs, accommodations or supported assistive-technology stacks have been confirmed. No staff behavior was observed and no WCAG tests, human validation or conformance assessment were performed. Absence of evidence does not establish absence of need.

Evidence taxonomy used throughout:

* `observed`: inspected document contents only, never user behavior in this pass
* `reported`: source-attributed workflow, pilot or intent; not independently validated
* `assumed`: proposed interface, requirement, owner, verification method or design response
* `open question`: unresolved information or decision requiring human input

Source statuses are not conformance verdicts. A plan gap is an undecided design/ownership item. Implementation evidence is `untested`, not FAIL, PASS, covered or not-applicable. Static documentation establishes at most that a proposed topic is represented in the plan; it cannot decide interaction, announcements or adaptive rendering.

## Source register

All entries were reviewed as supplied safe summaries on 2026-11-30; review status for each is awaiting human review. No raw workshop evidence, prototype source/runtime or paired RAI output was read. The current request authorizes this bounded draft despite older research-only restrictions recorded as historical source content; it does not validate the underlying research.

* E-DL-001: .copilot-tracking/research/workshop-input/leancanvas.md. Evidence type: primary non-sensitive secondary summary. Source: Executive Summary; Findings rows Problem, Target customer segments, Core offering, Channels, Success metrics; Decisions D3; Risks and Open Questions. Status: reported for attributed scope and oversight, assumed for benefit hypotheses, open question for unresolved feasibility and needs. No measured accessibility evidence.
* E-DL-002: .copilot-tracking/research/2026-11-30/digital-lending-session-context.md. Evidence type: session metadata. Source: Session Metadata and Evidence Boundary. Status: observed document metadata only. Not workflow evidence or production approval.
* E-DL-003: .copilot-tracking/ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md. Evidence type: downstream experience target and research draft. Source: Future Solution and Experience Outline F1-F5, Unresolved Q2-Q5, conditional guidance candidate and validation priorities. Status: assumed future journey; reported current reading/entry account shares E-DL-001 lineage. Not independent corroboration or implemented route inventory.
* E-DL-004: .copilot-tracking/dt/digital-lending/requirements.md. Evidence type: proposed safeguards. Source: AX1-AX7, AG1-AG5 and RA1-RA7. Status: assumed requirements, not adopted controls or test results. WCAG 2.2 A/AA is already proposed here, not newly user-selected in this pass.
* E-DL-005: .copilot-tracking/dt/digital-lending/user-research.md. Evidence type: secondary synthesis and proposed study. Source: U1/J1, R1-R3, G5/G6, Q2-Q8 and Q11-Q13. Status: reported intent; assumed study; open question for access needs, devices, knowledge and accommodations. Zero documented observed staff behaviors.
* E-DL-006: .copilot-tracking/dt/digital-lending/journey-notes.md. Evidence type: downstream journey concept. Source: Future journey F1-F6 and Recovery and return paths. Status: assumed interface/recovery detail; reported human-review boundary shares primary source lineage.

Local accessibility skill references supply criterion identifiers, canonical links and method-adequacy guidance only. They do not establish local law, supported platforms or user needs. External citations below were not fetched in this pass; paraphrases are project-specific proposals, not standards quotations.

## Proposed framework posture

WCAG 2.2 A/AA is a **proposed baseline** carried from E-DL-004, pending platform and explicit framework confirmation. ARIA APG implementation guidance is proposed for actual selected web widgets; no widget pattern is imposed merely to satisfy a checklist. COGA informative guidance is proposed for clarity, sequencing and error recovery, without inferring any affected population. Neither APG nor COGA independently establishes WCAG conformance.

Section 508 and EN 301 549 remain unselected with regulatory applicability undetermined. They are neither assumed legal obligations nor officially disabled/excluded. The planner's generic selection defaults are not evidence that this branch product has US federal procurement or European obligations. A qualified owner must establish jurisdiction, contracts, version, scope and sign-off requirements. No clause mapping or legal determination is attempted.

Canonical references: [WCAG 2.2, W3C](https://www.w3.org/TR/WCAG22/), [ARIA APG, W3C](https://www.w3.org/WAI/ARIA/apg/), [COGA, W3C](https://www.w3.org/TR/coga-usable/), [US Access Board ICT standards](https://www.access-board.gov/ict/) and [ETSI EN 301 549 portal](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/). W3C material is referenced under its Document License and paraphrased; restricted EN text is not reproduced. Repository method-adequacy guidance is attributed to Microsoft HVE Core, CC BY 4.0, through the loaded accessibility skill.

## Provisional surface and state inventory

These stable inventory IDs are conceptual views, not observed URL routes or discovered components. Actual routes, entry points and authored/overridden/upstream ownership must be confirmed. Default, keyboard-focus and open-overlay states are cross-cutting additions to each relevant view. No surface is presumed accessible because it uses a dependency; any project override must retain full project accountability.

* S-DL-01, authorized session: sign-in, consent where required, timeout warning, expired session and reauthentication. UX F1 entry prerequisite; DT F1. Product/identity team proposed accountable owner; native/host responsibility unresolved.
* S-DL-02, document intake: empty, selected, processing and errors. UX F1; DT F2-F3. Proposed product intake view; exact implementation and dependency ownership unknown.
* S-DL-03, extraction/comparison review and source viewer: unreviewed, corrected, missing, mismatch and unavailable; open source context and field-error states. UX F2-F3; DT F3-F5. Proposed workbench/source-viewer ownership unknown; comparison is conditional on authorization.
* S-DL-04, resolve/pause/recovery: paused, interrupted, recovery, manual fallback and escalation. UX F4; DT F5 and recovery notes. Proposed operations/engineering ownership; persistence policy undecided.
* S-DL-05, summary/handoff: summary, pending, failed and confirmed. UX F5; DT F6. Proposed summary and outcome views; submission authority/integration undecided. Confirmed is a proposed UI state, not a claim that any submission occurred.
* S-DL-06, conditional procedural guidance: discovery, sign-in/consent, conversation, citation/source view, source unavailable, unknown, out of scope and return-to-workbench. Optional beside UX F4/review correction; DT F5 extension. App/agent publisher and host/client responsibilities must be separated; no agent runtime was inspected.

The UX artifact's F1-F5 numbering differs from DT F1-F6. Every requirement below uses **UX stage IDs** unless explicitly prefixed DT; this avoids treating distinct F2/F5 definitions as equivalent. E-DL-003 is the experience target; E-DL-006 supplies supporting detail only.

## Provisional requirements drafts

All DL-A11Y IDs are stable proposals, dated 2026-11-30, evidence status `assumed`, review awaiting. Owners are proposed roles, not assignments. Each requirement's implementation evidence status is **untested**. Listed methods are future deciding methods for the specified claim, not tests run or whole-product conformance guarantees. Criterion scope and exceptions require qualified confirmation after discovery.

### DL-A11Y-001 Keyboard and focus continuity

Allow keyboard completion of intake, review/edit, pause, summary and guidance exit without trapping focus. Use logical focus order and visible indicators; focused controls must not be entirely obscured by author content. On opening/closing overlays or replacing views, define purposeful focus placement and return to the initiating control or a logical surviving destination. Do not move focus on routine background status changes.

Rationale/source: preserve independent staff review rather than touch-only access; E-DL-001 Core offering/Channels, E-DL-003 UX F1-F5, E-DL-004 AX1/AX3. Surface/state: S-DL-01 through S-DL-06, especially focus/open/error/recovery. Owner: frontend lead with accessibility reviewer. Criteria: [2.1.1](https://www.w3.org/TR/WCAG22/#keyboard), [2.1.2](https://www.w3.org/TR/WCAG22/#no-keyboard-trap), [2.4.3](https://www.w3.org/TR/WCAG22/#focus-order), [2.4.7](https://www.w3.org/TR/WCAG22/#focus-visible), [2.4.11](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum).

Deciding verification: manual keyboard journeys across every listed transition on the selected client, including overlays and sticky UI. Gap: routes, modal behavior, focus destinations and keyboard hardware support undecided; implementation untested. Static design text only informs.

### DL-A11Y-002 Source navigation and equivalent review information

Provide named field-to-source/page links and an explicit return to the originating field without losing correction/review context. Support keyboard navigation and equivalent task-relevant text when a source image alone cannot convey the information to assistive technology. Label extraction uncertainty; OCR text is not automatically an accurate alternative or verification of the original image. Define an approved human/manual alternative for inaccessible or unreadable source content.

Rationale/source: staff must inspect supporting information before review; E-DL-003 UX F2-F3/A2, E-DL-004 AX1/AX2/RA2, E-DL-005 A3. Surface/state: S-DL-03 unreviewed/corrected/missing/open-source; S-DL-04 manual fallback. Owner: document-viewer and UX leads with operations. Criteria: [1.1.1](https://www.w3.org/TR/WCAG22/#non-text-content), [1.3.1](https://www.w3.org/TR/WCAG22/#info-and-relationships), [2.4.4](https://www.w3.org/TR/WCAG22/#link-purpose-in-context), [2.4.3](https://www.w3.org/TR/WCAG22/#focus-order).

Deciding verification: keyboard and manual AT task using synthetic source pages, qualified comparison of alternative information with source purpose, and correct field return. Gap: viewer format, text alternative quality and manual assistance policy undecided; implementation untested. A text-layer presence check cannot decide equivalence or usability.

### DL-A11Y-003 Labels and programmatic relationships

Expose persistent field labels, instructions, current values, source relationships, group headings and review state through appropriate semantics. Accessible control names include visible label text. Distinguish original/extracted/corrected/comparison information rather than presenting an unlabeled grid of values. Use native controls where appropriate; selected custom widgets need their actual APG pattern contract.

Rationale/source: avoid ambiguous review/correction; E-DL-003 UX F2-F3, E-DL-004 AX2, E-DL-005 A3. Surface/state: S-DL-02 selected/errors, S-DL-03 all states, S-DL-05 summary and S-DL-06 conversation/citations. Owner: frontend/UX lead. Criteria: [1.3.1](https://www.w3.org/TR/WCAG22/#info-and-relationships), [2.4.6](https://www.w3.org/TR/WCAG22/#headings-and-labels), [2.5.3](https://www.w3.org/TR/WCAG22/#label-in-name), [3.3.2](https://www.w3.org/TR/WCAG22/#labels-or-instructions), [4.1.2](https://www.w3.org/TR/WCAG22/#name-role-value); proposed [APG](https://www.w3.org/WAI/ARIA/apg/) guidance.

Deciding verification: computed accessibility-tree assertions for names/roles/values/relationships plus manual AT traversal and speech-input task where supported. Gap: component choices and semantic contract unspecified; implementation untested. Attribute presence alone cannot close computed-semantic or faux-structure claims.

### DL-A11Y-004 Uncertainty, error and progress announcements

Convey processing, missing/unreadable information, comparison unavailable versus mismatch, review changes and pending/failed/confirmed outcomes in accessible status updates without unwanted focus shifts. Define event timing, meaningful message content and urgency; avoid repeated background chatter. Announce invalidated review state after correction/re-extraction. Never announce unavailable as matched or pending as successful.

Rationale/source: asynchronous assistance must not hide uncertainty; E-DL-003 UX F2-F5, E-DL-004 AX3/RA2/RA3/RA7. Surface/state: S-DL-02 processing/errors, S-DL-03 all review states, S-DL-04 recovery, S-DL-05 outcomes, S-DL-06 unavailable/unknown. Owner: frontend accessibility lead and operations content owner. Criteria: [4.1.3](https://www.w3.org/TR/WCAG22/#status-messages), [4.1.2](https://www.w3.org/TR/WCAG22/#name-role-value), [3.3.1](https://www.w3.org/TR/WCAG22/#error-identification).

Deciding verification: actual state-transition triggers with computed tree/live-update evidence and manual screen-reader confirmation of meaningful timing and content on each supported host. Gap: event/message policy, supported AT and announcement expectations unapproved; implementation untested. A live-region attribute or screenshot is not announcement evidence.

### DL-A11Y-005 Non-color review and outcome states

Pair color with explicit text and programmatic state for unreviewed, corrected, missing, mismatch, unavailable, error, pending and confirmed information. Instructions must identify controls by name rather than color or spatial position alone. A match label must not imply authenticity or credit eligibility.

Rationale/source: staff need the same distinctions without color cues; E-DL-003 UX F2-F5, E-DL-004 AX2/RA3/RA7. Surface/state: S-DL-02 through S-DL-06 relevant states. Owner: UX/content and frontend leads. Criteria: [1.4.1](https://www.w3.org/TR/WCAG22/#use-of-color), [1.3.3](https://www.w3.org/TR/WCAG22/#sensory-characteristics), [4.1.2](https://www.w3.org/TR/WCAG22/#name-role-value).

Deciding verification: qualified rendered inspection without color distinctions, state-change tasks and computed-semantic/manual AT checks. Gap: state vocabulary and visual encodings undecided; implementation untested.

### DL-A11Y-006 Contrast across interaction states

Propose at least 4.5:1 normal text contrast, 3:1 large text contrast and 3:1 contrast for required control/state graphics against adjacent colors, subject to criterion applicability. Include errors, uncertainty messages, source controls and focus/selected states; do not treat informative status as exempt merely because it looks disabled.

Rationale/source: review information must remain perceivable; E-DL-001 Channels, E-DL-003 UX F1-F5, E-DL-004 AX4. Surface/state: all relevant S-DL views, including conditional host boundaries. Owner: design-system/frontend lead; host liaison for upstream UI. Criteria: [1.4.3](https://www.w3.org/TR/WCAG22/#contrast-minimum), [1.4.11](https://www.w3.org/TR/WCAG22/#non-text-contrast).

Deciding verification: rendered foreground/background contrast measurement and qualified review of required non-text information in each state. Gap: palettes, rendered assets/themes and actual host appearance unknown; implementation untested. A token list alone cannot decide rendered contrast.

### DL-A11Y-007 Resize, reflow and reading sequence

Support 200% text resize and 320 CSS-pixel-wide reflow without losing information/actions; preserve a meaningful reading sequence when panes stack. Verify WCAG text-spacing overrides. Any essential two-dimensional source-image region needs a narrowly justified exception, not a whole-workbench exemption; fields, instructions and actions still need usable reflow.

Rationale/source: a tablet is not evidence that fixed small text/panes are usable; E-DL-003 UX F1-F5/Q2, E-DL-004 AX4/AG3. Surface/state: S-DL-01 through S-DL-06, including open/error/summary/citation views. Owner: responsive UI lead and host/client owner. Criteria: [1.4.4](https://www.w3.org/TR/WCAG22/#resize-text), [1.4.10](https://www.w3.org/TR/WCAG22/#reflow), [1.4.12](https://www.w3.org/TR/WCAG22/#text-spacing), [1.3.2](https://www.w3.org/TR/WCAG22/#meaningful-sequence).

Deciding verification: rendered interaction at 200% text resize, 320 CSS-pixel width and text-spacing states with reading-order/AT checks; separately determine native platform equivalents after client selection. Gap: target rendering platform and pane behavior unknown; implementation untested. Documentation/CSS inference cannot decide adaptive rendering.

### DL-A11Y-008 No drag-only intake or source operation

Offer a labelled picker and single-pointer non-drag alternatives for adding, removing, ordering or inspecting documents wherever such actions are included. Provide keyboard equivalents independently; a keyboard shortcut alone does not establish the single-pointer alternative. Avoid gesture-only source zoom/navigation.

Rationale/source: document handling should not require precise dragging; E-DL-001 Core offering, E-DL-003 UX F1-F2, E-DL-004 AX1, E-DL-006 DT F2. Surface/state: S-DL-02 empty/selected/error, S-DL-03 source view. Owner: intake/viewer engineering lead. Criteria: [2.5.7](https://www.w3.org/TR/WCAG22/#dragging-movements), [2.5.1](https://www.w3.org/TR/WCAG22/#pointer-gestures), [2.1.1](https://www.w3.org/TR/WCAG22/#keyboard).

Deciding verification: complete each action with a single pointer without dragging and separately by keyboard. Gap: intake/viewer controls not designed; implementation untested.

### DL-A11Y-009 Target dimensions and orientation

Carry forward the stricter concept proposal of targets at least 24 by 24 CSS pixels without relying on minimum-target exceptions; distinguish this project proposal from the criterion's allowed exceptions. Support portrait and landscape absent an essential task reason, preserving context through rotation. Native dimensions and platform guidance need confirmation rather than an unsupported CSS-to-device conversion.

Rationale/source: staff-only tablet intent warrants explicit touch/layout decisions, not assumptions about dexterity; E-DL-001 Channels, E-DL-003 UX F1-F5/Q2, E-DL-004 AX5. Surface/state: all relevant views and conditional guidance entry/citations/exit. Owner: interaction designer and client engineering lead. Criteria: [2.5.8](https://www.w3.org/TR/WCAG22/#target-size-minimum), [1.3.4](https://www.w3.org/TR/WCAG22/#orientation).

Deciding verification: rendered target bounds and spacing measurements, actual touch tasks, rotation checks in normal/error/open states. Gap: hardware, density, OS and orientation behavior unknown; implementation untested.

### DL-A11Y-010 Error identification, correction and review reset

Identify the specific invalid/missing field in text; provide known correction suggestions and an accessible error summary linked to fields. Preserve permitted corrections through ordinary failure; make the return to correction predictable. Keep extraction missing/uncertain separate from invalid user input. Changing reviewed information must reset affected review completion and explain why.

Rationale/source: OCR assistance must support human correction, not conceal stale review; E-DL-001 Core offering, E-DL-003 UX F2-F4, E-DL-004 AX6/RA1/RA2, E-DL-006 recovery notes. Surface/state: S-DL-02 errors, S-DL-03 missing/mismatch/corrected, S-DL-04 recovery, S-DL-05 failed. Owner: UX/frontend and lending operations. Criteria: [3.3.1](https://www.w3.org/TR/WCAG22/#error-identification), [3.3.3](https://www.w3.org/TR/WCAG22/#error-suggestion), [2.4.3](https://www.w3.org/TR/WCAG22/#focus-order), [4.1.3](https://www.w3.org/TR/WCAG22/#status-messages).

Deciding verification: synthetic mistaken/missing-field and failure-recovery tasks by keyboard and manual AT, verifying summary navigation, correction retention and review-reset announcements. Gap: validation rules, error text, retention permissions and affected-review rules undecided; implementation untested.

### DL-A11Y-011 Summary, prevention and explicit human confirmation

Before an authorized consequential handoff, provide an inspectable summary with correction links and explicit staff confirmation; never submit on field change or preselect review completion. Distinguish pending, failed and confirmed results. After an uncertain response, reconcile through the authorized process before retrying; do not claim successful submission or trigger duplicates silently. This is a stronger project workflow proposal, not an assertion that WCAG mandates this exact implementation.

Rationale/source: retain reported human review and prevent consequential errors; E-DL-001 Core offering/D3, E-DL-003 UX F3-F5, E-DL-004 AX6/RA1/RA7, E-DL-006 DT F6. Surface/state: S-DL-03 corrected/unreviewed and S-DL-05 summary/pending/failed/confirmed. Owner: product/integration leads with operations. Criteria: [3.3.4](https://www.w3.org/TR/WCAG22/#error-prevention-legal-financial-data), [3.2.2](https://www.w3.org/TR/WCAG22/#on-input), [4.1.3](https://www.w3.org/TR/WCAG22/#status-messages).

Deciding verification: complete synthetic correction/confirmation and interrupted-handoff scenarios, inspect actual outcome reconciliation, keyboard path and AT output. Gap: submission authority, reversibility/checking/confirmation design and duplicate policy unapproved; implementation untested. Business-control correctness also needs domain review beyond accessibility.

### DL-A11Y-012 Accessible authentication, timing and recovery

Specify authentication paths compatible with assistive technology and password-manager/paste or other approved assistance where relevant, without unsupported memory/puzzle-only barriers. Define accessible pre-expiry warnings and time adjustment/extension consistent with SC 2.2.1; any exception needs qualified justification, not merely a security-policy assertion. Explain recovery and retain only policy-permitted drafts through reauthentication; do not expose a previous staff member's work.

Rationale/source: shared staff sessions must not trade accessibility for silent data loss; E-DL-003 UX F1 entry/F4/Q5, E-DL-004 AX7, E-DL-005 Q7, E-DL-006 recovery. Surface/state: S-DL-01 all session states, S-DL-04 paused/recovery, conditional S-DL-06 host consent/sign-in. Owner: identity/security lead with accessibility and privacy reviewers. Criteria: [3.3.8](https://www.w3.org/TR/WCAG22/#accessible-authentication-minimum), [2.2.1](https://www.w3.org/TR/WCAG22/#timing-adjustable), [3.3.7](https://www.w3.org/TR/WCAG22/#redundant-entry) where applicable. Draft preservation is also a project safeguard, not a claim that AAA 2.2.5/2.2.6 was selected.

Deciding verification: authorized synthetic sign-in, timeout extension, expiration, reauthentication and staff-change tasks on actual supported clients with keyboard/AT. Gap: identity provider, timeout duration, security constraints and retention policy unknown; implementation untested.

### DL-A11Y-013 Conditional guidance discovery, citations and return

If the guidance candidate advances, make its purpose/limits, entry and invocation discoverable; support conversation navigation, sign-in/consent, meaningful citation links and accessible source inspection. Mark unavailable, unknown and out-of-scope guidance explicitly with an approved human/checklist route. Preserve a usable return to the originating workbench context. No applicant data is needed in conversation; procedural guidance must not become a prerequisite for loan processing.

Rationale/source: avoid a disconnected assistance channel that undermines source checking; E-DL-003 conditional candidate/UX F4/Q4-Q5, E-DL-004 AG1-AG3/AG5, E-DL-005 Q11-Q13. Surface/state: S-DL-06 all states; return to S-DL-03/S-DL-04. Owner: agent publisher/knowledge owner, host administrator and accessibility lead. Criteria: [2.1.1](https://www.w3.org/TR/WCAG22/#keyboard), [2.4.4](https://www.w3.org/TR/WCAG22/#link-purpose-in-context), [2.4.3](https://www.w3.org/TR/WCAG22/#focus-order), [4.1.2](https://www.w3.org/TR/WCAG22/#name-role-value), [4.1.3](https://www.w3.org/TR/WCAG22/#status-messages); [COGA](https://www.w3.org/TR/coga-usable/) informative findability/recovery guidance. Also apply DL-A11Y-006/007/009/012 to the selected host path.

Deciding verification: end-to-end discovery, sign-in, supported conversation navigation, citation opening, unavailable/unknown/out-of-scope response and return tasks on each exact supported host/client with intended keyboard/AT and rendered adaptations. Gap: need, approved source, host/client/version, tenant access, knowledge freshness and ownership unconfirmed; implementation untested. A workbench screenshot, vendor capability statement or host attestation does not decide this integrated journey.

### DL-A11Y-014 Clear instructions, limits and content language

Use short, sequenced instructions, stable terminology and descriptive headings. Explain extracted versus reviewed information, mismatch versus unavailable, and guidance versus approved policy. Make the next action/escalation clear without implying funding, authenticity or eligibility. Define language metadata for content and language changes where applicable; confirm task languages with staff rather than guessing. Keep human help consistently located.

Rationale/source: reduce ambiguity in review and exception handling without inventing a cognitive-needs cohort; E-DL-003 UX F2-F5/Q2, E-DL-004 AX2/AG1, E-DL-005 G5/G6/Q4. Surface/state: S-DL-02 through S-DL-06, especially errors/unknown/summary. Owner: content designer, operations/knowledge owner and UX researcher. Criteria: [3.1.1](https://www.w3.org/TR/WCAG22/#language-of-page), [3.1.2](https://www.w3.org/TR/WCAG22/#language-of-parts), [2.4.6](https://www.w3.org/TR/WCAG22/#headings-and-labels), [3.3.2](https://www.w3.org/TR/WCAG22/#labels-or-instructions), [3.2.6](https://www.w3.org/TR/WCAG22/#consistent-help); proposed [COGA clear meaning and recovery guidance](https://www.w3.org/TR/coga-usable/), informative, not an additional conformance level.

Deciding verification: qualified content/domain review and inclusive synthetic-task comprehension study; computed language/structure checks and manual AT reading for semantics. Gap: supported languages, approved terms/help path, participants and accommodations unknown; implementation untested. Readability scores or documentation presence do not establish comprehension.

## Planning gaps and retained questions

These are unresolved prompts for the parent/qualified owners, not interactive questions asked in this pass. All are `open question`, dated 2026-11-30, review awaiting; none is a runtime failure or accepted risk.

* G-DL-001: What exact tablet, OS, browser/native client, input accessories, AT versions and managed-device restrictions must be supported? Which views are project-authored, overridden or upstream-owned? Source E-DL-001 Channels; E-DL-003 Q2/Q5; owner product/platform/accessibility lead. Needed before final scope and deciding test matrix.
* G-DL-002: How do staff actually perform review, and which functional access, language, communication and accommodation preferences should evaluation support? Source E-DL-003 Q2; E-DL-005 G5/Q6. Owner research/accessibility lead; privately recruit with informed consent and accommodations, without storing disability/participant details here. No population is presumed represented or excluded.
* G-DL-003: Which jurisdiction, organizational accessibility policies, contracts/procurement and regulatory regimes apply; who can approve framework scope and sign off? Source E-DL-001 Risks; E-DL-004 review gates. Owner qualified compliance/accessibility sponsor. Section 508/EN applicability and versions remain undetermined; no public commitment inferred.
* G-DL-004: Confirm or revise discovery, proposed WCAG 2.2 A/AA baseline, APG/COGA guidance, surface/state inventory and later assessment tier. Source E-DL-004 AX1-AX7 plus planner protocol. Owner accountable product/accessibility sponsor. No explicit framework exclusions, risk acceptance, tier, escalation or phase gate may be inferred from drafting authorization.
* G-DL-005: Who owns source alternatives, review resets, missing/mismatch rules, manual fallback, submission reconciliation, identity/timeout recovery and permitted persistence? Source E-DL-003 Q3; E-DL-004 AX6/AX7/RA1-RA7; E-DL-006 recovery. Owner operations/integration/identity/privacy leads. Needed before exception acceptance conditions.
* G-DL-006: Is procedural guidance needed, and what approved source, client/host/version, tenant access and app/host ownership would apply? Source E-DL-003 Q4-Q5; E-DL-004 AG1-AG5. Owner research, knowledge steward and host administrator. Keep conditional; no permission expansion or deployment selection.
* G-DL-007: Who funds/executes keyboard, rendered adaptation, manual AT and inclusive task evaluation; which accommodations, review specialty, evidence system, retention and release authority apply? Source E-DL-005 study/Q6-Q8; E-DL-003 validation priorities. Owner accessibility/research/test leads and accountable sponsor. No test owner or acceptance sign-off assigned yet.
* G-DL-008: Are AI-generated interface controls, alternative text or captions actually proposed, distinct from OCR and conversational text? Source E-DL-001 Core offering; E-DL-003 candidate. Owner product/RAI liaison. Evidence does not establish generative UI, so no required generative-UI escalation is claimed.
* G-DL-009: Supply the authoritative accessibility state schema within the authorized workspace, or separately authorize access to its actual location. Source local schema read/discovery failure. Owner repository custodian/parent. Blocks state creation and schema validation; no substitute schema or state format approved.

Proposed assessment depth is deliberately **unset**, not a default `standard` adoption. Review dependency, cognitive load and financial-error concerns with qualified owners after scope/mapping confirmation; no severity score, escalation or accepted tradeoff is recorded. Approval to draft is not approval of a plan-risk assessment.

Paired RAI reference, pending only: .copilot-tracking/rai-plans/digital-lending/state.json. This is the user-supplied pairing pointer, not evidence that dynamic AI UI was found or that an escalation was accepted. No RAI file was read, changed, imported or presumed complete. Add schema-supported linkage only once state creation is possible, preserving the pending boundary.

## Proposed evidence and verification protocol

Use synthetic documents, values and procedural tasks only after separate approval for execution. For each future requirement/state decision retain requirement ID, surface/actual route, precondition/trigger, app revision, hardware/OS/client/AT versions, method, adequacy (`decides` versus `informs`), expected user-facing outcome, actual result, date, sanitized evidence reference, reviewer role and limitations. No results exist yet. Consent, accommodations, evidence custodian and retention must precede participant work.

Use keyboard interaction to decide operability/focus; computed accessibility-tree checks plus manual AT to decide actual semantics/announcements; rendered measurements for contrast/target size; and rendered resize/reflow/text-spacing/rotation tasks for adaptations. Use qualified source-equivalence/content review and inclusive task studies for information accuracy and comprehension. A method decides only its scoped claim/state. Static document review may establish plan coverage but never interaction, announcement or adaptive-rendering completion; synthetic driver assertions are not human conformance approval.

Consult the shared [real screen reader testing runbook](https://github.com/microsoft/hve-core/blob/main/docs/planning/runbooks/accessibility/real-screen-reader-testing.md) when execution is separately authorized. Select supported AT according to the confirmed target platform, not this workstation. Unsupported/unavailable stacks remain untested, not passes or fabricated failures. Record exact client boundaries for any host-managed controls and escalate inaccessible dependencies to the accountable owner rather than silently exempting them.

No production behavior or instrumentation is implemented by these documents. Telemetry overlay decision-tree step 1 stops here: no new production telemetry is specified. Later service-boundary, duration/error and privacy decisions need their own reviewed OpenTelemetry-aligned design; no event names or measurement baselines are invented. Keep case values, identifiers, applicant documents, prompts, raw AT transcripts and private participant access details out of repository artifacts and ordinary logs.

## Own-file validation and next step

Validation scope is limited to this planning file: UTF-8/frontmatter presence, headings, no trailing whitespace, stable requirement IDs, required rationale/source/owner/surface/criterion/method/gap fields, canonical criterion links, supplied-source path existence and unchecked human-review status. No remote link fetch, accessibility scanner, browser, runtime test, installation, agent delegation or tracker action was performed. Document checks do not establish WCAG conformance, source truth or human approval.

Local Python standard-library assertions passed for document structure, all 14 unique requirement blocks and required fields, six supplied source paths, exact canonical disclaimer reproduction and unchecked human review. Link checks established citation presence only, not network availability. Any independently present companion review was not authored or modified by this pass.

Schema validation is **blocked** because scripts/linting/schemas/accessibility-state.schema.json is missing. No state.json or companion files were fabricated. Restore the schema, validate a discovery-only scaffold against it, then obtain discovery confirmation and explicit framework decisions before promoting any provisional content. Remaining phases and sign-offs stay pending. The bounded draft stops here.

## Human Review

- [ ] Reviewed and validated by a qualified human reviewer

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide legal, regulatory, accessibility conformance, or compliance advice and does not replace accessibility specialists, accessibility review boards, VPAT auditors, ACR signers, or EAA conformance assessors. The output consists of suggested actions and considerations to support a user's own internal accessibility review and decision-making. All accessibility assessments, framework selections, control mappings, evidence registers, tradeoff records, conformance summaries, and backlog items generated by this tool must be independently reviewed and validated by appropriate accessibility and compliance reviewers before use. Outputs from this tool do not constitute accessibility conformance approval, compliance certification, VPAT attestation, EAA conformance, or regulatory sign-off. This AI-assisted plan requires qualified human review before any external publication, customer disclosure, procurement response, or regulatory submission.
