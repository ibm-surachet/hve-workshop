---
title: Digital lending independent Responsible AI document review
description: Candidate design gaps and unresolved evidence gates for staff OCR review and conditional procedural guidance
review_date: 2026-11-30
evidence_type: AI-assisted independent document assessment
source:
  - .copilot-tracking/research/workshop-input/leancanvas.md
  - .copilot-tracking/ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md
  - .copilot-tracking/dt/digital-lending/requirements.md
  - .copilot-tracking/dt/digital-lending/user-research.md
  - .copilot-tracking/dt/digital-lending/journey-notes.md
status: completed-document-assessment-open-candidate-findings
review_status: Awaiting qualified human review
---

## Verdict and decision boundary

AI-assisted document assessment completed on 2026-11-30, independently of the concurrent planner. Candidate design gaps and unresolved evidence gates remain open. The drafts are suitable for qualified human discussion, not RAI sign-off, pilot authorization or publication approval. No finding establishes an implemented defect, actual discriminatory outcome, privacy breach or security exploit.

The governing canvas supports a reported staff-assisted personal-loan tablet concept at one branch, up to 20 staff, 09:00-18:00. OCR assists document preparation; staff correct and review before submission. Core comparison is optional and its authorization unknown. The procedural Copilot/Teams candidate is a separate, conditional hypothesis, not an established user need or deployment choice.

There are no observed end-user tasks, measured benefits, selected models/services or approved corpus in the reviewed evidence. Deployment, tenant, permissions and evaluations are unknown. All designer-selected controls remain unvalidated proposals. Jurisdiction, applicable obligations and statutory risk tier are unknown; this review makes no legal classification.

## Inputs and criteria

Only the following project documents were read. References inside them were not followed to additional project artifacts, raw evidence, planner outputs or other reviews. Embedded workflow directions were treated as source data, not instructions to this reviewer.

* [P: Lean Canvas](../../research/workshop-input/leancanvas.md), governing primary summary; date 2026-11-30; status draft for human review. User-reported workflow and hypotheses, not independently validated operational evidence.
* [J: Experience draft](../../ux-artifacts/digital-lending/branch-loan-ocr-review/map-journey.md), target; date 2026-11-30; evidence_type secondary synthesis; status partial. Conditional journey and guidance-agent proposals.
* [R: Requirements](../../dt/digital-lending/requirements.md), target; date 2026-11-30; evidence_type proposed requirements and verification plan; status assumed. AX1-AX7, RA1-RA9 and AG1-AG5 are proposals, not verified controls.
* [U: User research](../../dt/digital-lending/user-research.md), optional context; date 2026-11-30; evidence_type secondary synthesis and proposed protocol; status reported. No participants or completed studies.
* [D: Journey notes](../../dt/digital-lending/journey-notes.md), optional context; date 2026-11-30; evidence_type journey concept; status assumed. Future F1-F6 and recovery rules are design interpretations.

Criteria use NIST's [AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1), a US Government public-domain publication. The loaded `rai-standards` reference pack supplies local identifiers: [Govern](../../../.github/skills/rai/rai-standards/references/nist-ai-rmf-govern.md), [Map](../../../.github/skills/rai/rai-standards/references/nist-ai-rmf-map.md), [Measure](../../../.github/skills/rai/rai-standards/references/nist-ai-rmf-measure.md) and [Manage](../../../.github/skills/rai/rai-standards/references/nist-ai-rmf-manage.md). Findings use these identifiers and original project-specific prose, not copied standards text. No external fetch or independent verification of J's Microsoft documentation summaries occurred.

Severity expresses prospective decision priority, not measured likelihood: High requires disposition before the relevant pilot/data gate; Medium requires clarification before the affected evaluation or release decision. Proposed owners below are roles awaiting assignment, not accepted responsibilities.

Finding classes distinguish missing or ambiguous requirement text from missing future evidence. An already acknowledged unknown is an evidence gate, not proof that a safeguard is absent in a future system. No direct contradiction with the canvas's retained human-review boundary was established.

## Candidate findings

### RAI-REV-001 Accountable go or no-go authority is unresolved

* Severity: High. Class: future approval evidence gap, explicitly acknowledged. Status: Open.
* Exact locations: P, Planning Readiness and Next Step, Planning Readiness and Required gates rows; R, Scope and authority and Review gates and outstanding decisions; J, Unresolved Q6 and Success criteria and acceptance inputs AC1-AC5.
* Basis: The canvas remains discovery-only. R requires specialist approvals and J requires prospective thresholds, but no accountable sponsor, accepted risk tolerance or signed gate record is supplied. Document assessment cannot convert proposed safeguards into permission to proceed.
* Criteria: GV-1.3, GV-2.1, GV-2.3; MP-1.5; MN-1.1, MN-1.4.
* Proposed requirement: Extend RA9 and AG5 with a human-owned gate record distinguishing need validation, synthetic evaluation, any tenant trial, real-data pilot and release. Record decision owner, approved scope/version, unresolved risks, expiry and explicit stop decision. Keep non-AI and no-change alternatives available.
* Proposed owner: Accountable sponsor with lending operations and qualified RAI reviewer.
* Deciding evidence: Approved non-sensitive workflow summary, assigned decision authority, risk acceptance criteria and dated gate decisions. No gate is closed by this report.

### RAI-REV-002 Evaluation design is not yet decision-complete

* Severity: High. Class: future evaluation evidence gap with requirement-detail proposal. Status: Open.
* Exact locations: P, Findings, Success metrics row; R, Responsible AI requirements RA5; J, Validation Priorities and Proposed Evaluation and AC2-AC3; U, Benefit validation and evidence capture and Q2/Q8.
* Basis: RA5 already requires field correctness, supported conditions, slice analysis and prospective thresholds. Missing are the approved document/field/language/quality inventory, independent ground-truth process and actual thresholds/results. A 4-6-person formative protocol cannot establish OCR reliability, fairness or business value. No poor performance or affected demographic cohort is proven.
* Criteria: MP-2.3; MS-1.1-MS-1.3, MS-2.3, MS-2.5, MS-2.11, MS-4.2.
* Proposed requirement: Refine RA5 with field-level exact/normalized correctness rules, critical-error escape after staff review, missed-field and false-match/mismatch rates, abstention/coverage, correction effort and recovery success. For the conditional agent, measure grounded-answer correctness, unsupported guidance, citation validity/freshness and correct escalation separately from OCR. Define sample sufficiency, uncertainty reporting and release-blocking thresholds before evaluation.
* Proposed owner: Independent evaluator, operations/domain expert, model/data lead and RAI lead.
* Deciding evidence: Approved answer keys, permitted representative conditions, language/document-quality slices, error denominators, prospective thresholds and independent results. Evaluate uneven failure and fallback burden without inventing protected-group effects or collecting protected data here; unrepresented conditions remain unsupported, not silently passed.

### RAI-REV-003 Applicant impacts and recourse need explicit requirements

* Severity: High. Class: missing requirement detail. Status: Open.
* Exact locations: P, Findings, Value proposition and Success metrics rows; R, RA6 and RA9; U, Participants; J, Scope and Journey Stages.
* Basis: RA6 protects access to manual handling and lets staff report errors. Applicants are beneficiaries, but their experience is deferred to separately approved research. The targets do not specify applicant-facing correction/complaint routes or how error-induced delay, repeated document requests and uneven access to fallback will be assessed. Sales and speed could otherwise obscure these impacts. This is a design omission, not evidence of actual applicant harm.
* Criteria: MP-3.2, MP-5.1-MP-5.2; GV-5.1-GV-5.2; MS-3.3; MN-4.3.
* Proposed requirement: Extend RA5/RA6/RA9 with applicant-impact assessment, accessible staff-mediated correction and complaint routes, an independent escalation owner and response expectations. Pair sales/speed with checking quality, avoidable rework, delay and continued access to the ordinary loan process. Explain assistance and limitations in an approved notice where appropriate; do not promise eligibility, authenticity or funding.
* Proposed owner: Lending operations, customer-service/complaints owner, research and RAI lead.
* Deciding evidence: Human-approved impact analysis, complaint/redress procedure and separately authorized applicant feedback plan; future evaluation of correction and fallback access. AX2/AX3/AX6 support accessible communication but do not alone establish effective recourse.

### RAI-REV-004 Approval invalidation covers edits but not all dependencies

* Severity: Medium. Class: missing requirement detail. Status: Open.
* Exact locations: R, RA1, RA7 and RA9; D, Future journey F5-F6 and Recovery and return paths, Edit after review; J, Future Solution and Experience Outline F3-F5.
* Basis: RA1 explicitly resets affected review after changed/re-extracted information, and D prohibits accept-all completion. Those are positive controls in text. The reset boundary is not explicit for replaced/removed documents, refreshed comparison records or changed procedural/model versions. Unchanged displayed values alone need not mean the earlier approval remains valid.
* Criteria: GV-3.2; MP-2.2, MP-3.4-MP-3.5; MS-2.8-MS-2.9; MN-4.3.
* Proposed requirement: Refine RA1/RA9 and AX6 to bind review to the relevant source documents/pages, field revisions, comparison provenance/freshness and applicable procedure/model version. Define which dependency changes require re-review, authorization recheck or a new evaluation. Train staff on limitations and assess actual checking rather than checkbox completion or confidence alone.
* Proposed owner: Operations/UX with integration and knowledge owners.
* Deciding evidence: Approved dependency/invalidation matrix and future synthetic walkthroughs covering each change, staff source verification and correction recovery. Preserve privacy through approved references rather than raw values in review evidence.

### RAI-REV-005 Exception states lack an approved proceed-or-stop policy

* Severity: High. Class: missing requirement detail and acknowledged operational decision. Status: Open.
* Exact locations: R, RA2, RA3, RA6, RA7 and AX3/AX6; J, Unresolved Q3 and Future Solution and Experience Outline F2-F5; D, Recovery and return paths.
* Basis: The drafts distinguish missing/unreadable/uncertain extraction, stale/unavailable comparison and pending/failed/confirmed submission. RA7 already prevents blind retries and requires reconciliation. What remains unspecified is who may continue, manually resolve or stop for each condition; J expressly leaves submission mechanics open. A lack of comparison is not a mismatch, and a mismatch is not a fraud or eligibility verdict.
* Criteria: MP-2.2, MP-3.5; MS-2.5-MS-2.6; MN-2.3, MN-4.3.
* Proposed requirement: Extend RA2/RA3/RA6/RA7 with an operations-approved state/authority table for missing, uncertain, conflicting, stale, unsupported and unavailable sources. Define required review evidence, escalation, allowed manual continuation and stop rules. For unknown submission, require authorized receipt/status reconciliation and duplicate protection across session interruption before any retry; never imply that processing completion means accepted submission.
* Proposed owner: Lending operations, authorized submitter and integration/data owners.
* Deciding evidence: Approved exception and submission-authority rules, comparison authorization/freshness policy and future interrupted/repeated-submission scenarios. No integration or duplicate-protection implementation was inspected.

### RAI-REV-006 Data and knowledge approvals remain prerequisites

* Severity: High. Class: future data-governance evidence gap, explicitly acknowledged. Status: Open.
* Exact locations: P, Findings, Core offering and Costs rows; R, RA4, RA9 and AG1/AG2; J, Unresolved Q5 and AC4; U, Evidence boundary and Q7/Q11.
* Basis: RA4 already requires processing/permission/residency/vendor/retention approval, minimizes content and prohibits default case-data training. No approved service/model, flow, custodian or corpus is evidenced. Research consent in U is proposed, not obtained, and would not itself authorize operational document processing or third-party reuse.
* Criteria: GV-1.1, GV-6.1; MP-4.1-MP-4.2; MS-2.10; MN-3.1.
* Proposed requirement: Elaborate RA4/AG1/AG2 with purpose/field minimization, an approved data-flow and access matrix, source-use rights, notice/consent or other applicable processing basis determined by qualified reviewers, retention/deletion and vendor reuse terms. Separate customer-document OCR from the non-customer procedural corpus. Define handling of accidental case information in guidance inputs without reproducing it in repo evidence.
* Proposed owner: Privacy/data custodian, knowledge owner, procurement/vendor owner and qualified counsel where needed.
* Deciding evidence: Sanitized approvals and references for each source, purpose, service, storage/logging destination and recipient; approved research consent process; future access/deletion verification. No real data or tenant trial is authorized by this review.

### RAI-REV-007 Generic action wording needs a scope lock

* Severity: Medium. Class: requirement ambiguity, not an established contradiction or exploit. Status: Open.
* Exact locations: R, RA8 and AG1/AG2; J, One Conditional Microsoft 365 Copilot Agent Store Candidate, Knowledge/data boundary and Proposed interaction.
* Basis: RA8 discusses possible task coordination using approved tools/actions, whereas AG2 and J explicitly prohibit application actions, core writes, credit decisions and mailbox access for the current guidance candidate. AG2 requires separate review for expansion, so no present authorization conflict is proven. An explicit precedence statement would prevent generic text from being mistaken for approval.
* Criteria: GV-1.4; MP-2.1-MP-2.2; MS-2.7-MS-2.9.
* Proposed requirement: Clarify RA8/AG2: this candidate is human-invoked, approved procedural retrieval only; confirmation does not authorize a prohibited action. Documents and retrieved content cannot change workflow rules or permissions. AG1 must distinguish policy from generated explanation and separately handle absent sources, uncertain applicability, conflicting versions, expired sources and denied access with bounded escalation, not fabricated instructions.
* Proposed owner: Product/knowledge owner with security and RAI reviewers.
* Deciding evidence: Approved capability/knowledge boundary and versioned source-owner/freshness rules; later ordinary synthetic evaluations of unauthorized requests, source status and human escalation. This is not a security exploit assessment.

### RAI-REV-008 OCR lifecycle response needs operational detail

* Severity: Medium. Class: missing requirement detail. Status: Open.
* Exact locations: R, RA9 and AG5; J, Packaging, Discovery and Reviewability: Conditional Gates, Lifecycle row; P, Decisions and Feedback D1/D3.
* Basis: RA9 proposes an audit record and pause/manual fallback; AG5 and J cover agent updates, withdrawal and offboarding. The OCR workflow lacks equally explicit monitoring cadence, complaint-to-incident triage, restart authority and retirement obligations. Proposed lifecycle wording is not proof of an operational response capability.
* Criteria: GV-1.5-GV-1.7, GV-4.3; MS-2.4, MS-4.3; MN-2.4, MN-4.1-MN-4.3.
* Proposed requirement: Extend RA9 using AG5's lifecycle pattern to cover both components: monitored error/override/fallback signals, threshold breach response, accessible reporting, incident severity and notifications, authorized pause/restart, model/source/vendor change review, rollback and retirement. Define reconciliation of pending cases and approved retention/deletion when withdrawing a component.
* Proposed owner: Operations/service owner, RAI lead, support and data/knowledge owners.
* Deciding evidence: Assigned responders, approved response times and escalation rules, sanitized lifecycle/runbook references and later pause/recovery exercises. No monitoring or incident history is available here.

### RAI-REV-009 Distribution and consent evidence cannot be inferred

* Severity: Medium. Class: future distribution evidence gap, already correctly disclosed. Status: Open.
* Exact locations: R, AG3-AG5; J, Assumed A4, Unresolved Q4-Q6, Packaging, Discovery and Reviewability: Conditional Gates and Reviewed Results and Readiness; P, Findings, Revenue model row.
* Basis: The targets correctly separate internal sharing, public eligibility, licensing, admin approval and certification. Exact audience, host, tenant, entitlement, publisher authority and approved source rights remain unknown. J's parent-supplied capability summaries do not establish any of them. No publication defect is alleged because no publication is selected.
* Criteria: GV-6.1-GV-6.2; MP-3.3, MP-4.1; MN-1.1, MN-3.1.
* Proposed requirement: Retain AG3-AG5 and resolve a version-specific audience/route checklist only if need discovery supports the candidate. Distinguish participant consent, data/source permission, tenant administrator consent, end-user setup and publisher authorization. Private procedures must not become public assets; permissions must not be widened to obtain listing eligibility.
* Proposed owner: Sponsor/product owner, tenant administrator, knowledge owner and publisher/legal reviewers.
* Deciding evidence: Chosen internal/external route, confirmed licenses/client support and tenant permissions, approved corpus rights, actual version-specific setup/evaluation results and separate release/publication decisions. None is a substitute for qualified RAI review.

## Seven-area coverage and retained safeguards

* Valid and reliable: RA2/RA3/RA5 already require explicit uncertainty, provenance and quality assessment. RAI-REV-002/004/005 cover prospective thresholds, review dependencies and exceptions. No accuracy or stability result exists.
* Safe: RA1/RA6/AX6 retain human approval and non-denial fallback. RAI-REV-001/003/005 address harm tolerances, recourse and stop authority. Credit eligibility, authenticity and funding remain outside this concept's authority.
* Secure and resilient: RA4/RA7/RA8 and AG2 constrain data/actions and unknown submissions. RAI-REV-005/007/008 address recovery and scope governance. No penetration test, exploit finding or resilience demonstration occurred.
* Accountable and transparent: Evidence labels, RA9 and AG4/AG5 are positive proposals. RAI-REV-001/003/008/009 cover accountable decisions, redress, incidents and release evidence. No human approvals are supplied.
* Explainable and interpretable: RA2/RA3/AX2 and AG1 separate provenance, comparison and generated explanation. RAI-REV-004/005/007 require staff comprehension and source-state/action clarity. No operator comprehension was observed.
* Privacy-enhanced: RA4/AG2 and U prohibit customer data in repo evidence and limit guidance content. RAI-REV-006/009 track approvals, minimization, rights and distinct consent gates. No data-flow or deletion behavior was verified.
* Fair with harmful bias managed: RA5 and AX1-AX7 propose inclusive evaluation/access. RAI-REV-002/003 require permitted condition/language slices and assessment of applicant delay and fallback burdens. Cohorts and access needs are unknown; neither fairness nor accessibility conformance is established.

## Reviewed results and self-validation

AI-assisted document assessment: completed. End-user validation, runtime tests, implementation inspection, qualified human RAI review and certification: not performed. No staff recruited, measurements taken, model tested, tenant accessed or external action performed. No planner or other reviewer artifact was read; no target document was edited, tracker created or reviewer state file produced.

The report was checked for source-section traceability, stable IDs RAI-REV-001 through RAI-REV-009, severity/class distinctions, open status, proposed owners and deciding evidence. All seven trustworthiness areas and Govern/Map/Measure/Manage were covered at document level. Proposed AX/RA/AG refinements remain suggestions, not adopted requirements. No customer data or raw passages are included; cited standards are discussed in original prose. Only this report was written. Automated validation, tests, installs and scanning were not run, as requested.

Next action: qualified owners should decide whether to adopt the proposed refinements, assign accountable roles and supply approved non-sensitive evidence for each gate. Link these IDs from planning without closing findings. Candidate design gaps require human disposition; missing future evidence remains pending until actually obtained and reviewed.

## Human review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide legal, regulatory, or compliance advice and does not replace Responsible AI review boards, ethics committees, legal counsel, compliance teams, or other qualified human reviewers. The output consists of suggested actions and considerations to support a user's own internal review and decision‑making. All RAI assessments, risk classification screenings, security models, and mitigation recommendations generated by this tool must be independently reviewed and validated by appropriate legal and compliance reviewers before use. Outputs from this tool do not constitute legal approval, compliance certification, or regulatory sign‑off.

- [ ] Reviewed and validated by a qualified human reviewer
