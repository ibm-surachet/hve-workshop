<!-- markdownlint-disable-file -->
---
title: Digital lending draft implementation plan
description: Proposed implementation phases grounded in the confirmed requirements and experience draft
date: 2026-11-30
status: Draft for human review
---

## Task Metadata

* Task ID: digital-lending-architecture
* Task slug: digital-lending-architecture
* Plan date: 2026-11-30
* Decision participation: user-owned; standalone drafting requested in conversation
* Output location: user-approved details root, rather than the ordinary RPI plans root

## Executive Summary

Draft a staff-assisted document-review workflow with human correction and explicit
confirmation before submission. No architecture, cloud deployment, performance
target, vendor, publication route, or pilot release is approved.

Planning execution: draft complete. Planning readiness: Not ready for implementation.
The proposed sequence is scope approval, synthetic experience, extraction,
authorized integration, controlled pilot, and conditional distribution planning.

### What You May Not Know

The confirmed requirements and wireframe are assumed proposals, not approved
product requirements or implemented capabilities. No original implementation plan
was identified; the phase identifiers in this plan will be new draft identifiers.

## Phase Checklist

These are proposed phases, not recovered or approved milestones. No application
implementation is claimed. The map describes capability dependencies, not selected
repositories, services, cloud resources or existing deployments.

### After

```mermaid
flowchart LR
    accTitle: Proposed capabilities after the draft phases
    accDescr: A synthetic staff workbench uses extraction and authorized integration, with pilot and publication readiness checked separately.
    ux["`**Staff workbench**
    Supports intake through outcome
    new: P02, P05`"]
    ocr["`**Source-linked extraction**
    Preserves proposed field provenance
    new: P03`"]
    integration["`**Authorized integration**
    Compares and submits approved information
    new: P04`"]
    scope["`**Scope and data-boundary record**
    Constrains permitted processing
    new: P01`"]
    distribution["`**Conditional distribution readiness**
    Assesses an optional publication route
    new: P06`"]
    ux -->|requests extraction from| ocr
    ux -->|requests approved actions from| integration
    scope -.->|constrains| ux
    scope -.->|constrains| ocr
    scope -.->|constrains| integration
    distribution -.->|assesses distribution of| ux
    classDef new stroke-dasharray: 6 4,stroke-width:2px
    class ux,ocr,integration,scope,distribution new
```

Key: solid arrows point from a capability to what it uses; dotted arrows show
documented constraints or assessment; dashed borders and phase tags mark proposals.
P01 establishes the permitted scope. P02's workbench uses P03 extraction and P04
authorized integrations; P05 evaluates the combined workflow. P06 assesses
distribution separately and does not make the internal pilot a public agent.
No Before view is supplied because no implemented baseline was confirmed.

<!-- rpi:phase id=P01 -->
### [ ] P01: Confirm workflow, data and architecture boundaries

Goals:
* Establish reviewable owners, supported conditions and permitted processing before building a real-data workflow.

Dependencies:
* None for synthetic planning; named bank reviewers are required for approval.

Changes in the map: scope and data-boundary record.

<!-- rpi:task id=P01-T01 -->
#### [ ] P01-T01: Resolve implementation prerequisites

Goals:
* Give implementers an approved scope, authority model and evaluation basis.

Requirements:
* `FR-001`, `NFR-001`, `NFR-003`; requirement sources `RA4`, `RA5`, `RA8`.
* Record supported documents, fields, languages, evaluation thresholds, platform, owners, residency, retention, reviewer permissions and integration authority before dependent work is authorized.

Details:
* All supplied safeguards are assumed proposals. Do not collect real records to fill planning gaps. Establish deletion and consent requirements with accountable reviewers.
* Record whether the product is bank-internal or publisher-operated; do not infer tenancy or resource ownership from an Azure service name.

References:
* [.copilot-tracking/dt/digital-lending/requirements.md](../../dt/digital-lending/requirements.md): scope, `RA4`, `RA5`, `RA8` and review gates

Dependencies:
* None

<!-- rpi:phase id=P02 -->
### [ ] P02: Validate the synthetic staff experience

Goals:
* Let staff inspect, correct and understand the six experience states before backend integration.

Dependencies:
* P01 defines the synthetic test scope; live data remains prohibited.

Changes in the map: staff workbench, including all six states.

<!-- rpi:task id=P02-T01 -->
#### [ ] P02-T01: Prototype intake through submission outcome

Goals:
* Demonstrate intake, processing, review, exception, summary and distinct pending/failed/confirmed outcome states with synthetic content.

Requirements:
* `FR-001`, `FR-002`, `FR-004`, `NFR-001`, `NFR-002`; sources `AX1-AX7`, `RA1`, `RA2`, `RA6`, `RA7`.
* A changed value or source resets its review state; summary navigation does not submit; exceptions have an explicit recovery route.

Details:
* Preserve source context, text-labelled comparison states and per-item review. Manual/escalation paths are proposals until operations approves them.
* Test keyboard, assistive technology, zoom/reflow and touch interactions on the selected platform. Screenshots and static wireframes do not prove conformance.

References:
* [.copilot-tracking/dt/digital-lending/wireframes/review-workbench.md](../../dt/digital-lending/wireframes/review-workbench.md): annotations and six proposed states
* [.copilot-tracking/dt/digital-lending/requirements.md](../../dt/digital-lending/requirements.md): `AX1-AX7`, `RA1`, `RA6`, `RA7`

Dependencies:
* `P01-T01` for approved prototype scope; synthetic exploration may precede unresolved live-deployment choices.

<!-- rpi:phase id=P03 -->
### [ ] P03: Evaluate extraction and normalization

Goals:
* Produce source-linked proposed fields without treating uncertain extraction as fact.

Dependencies:
* P01 data permissions and supported conditions; P02 review-state model.

Changes in the map: source-linked extraction.

<!-- rpi:task id=P03-T01 -->
#### [ ] P03-T01: Establish the document-to-field evidence contract

Goals:
* Preserve missing/unreadable states, source document/page, model version and review invalidation through extraction and normalization.

Requirements:
* `FR-002`, `NFR-001`, `NFR-003`; sources `RA1`, `RA2`, `RA4`, `RA5`, `RA8`, `RA9`.
* Meet owner-approved per-field thresholds on approved ground truth before pilot; no threshold or OCR vendor is selected in this draft.

Details:
* Evaluate the user-requested document candidates and bank-format variation; universal bank/layout support is not established. Do not infer authenticity or loan eligibility.
* Compare a managed OCR service with the bank-approved alternative for quality, handling terms, residency, cost and exception workload. Fail explicitly for unsupported formats.

References:
* [.copilot-tracking/dt/digital-lending/requirements.md](../../dt/digital-lending/requirements.md): `RA1`, `RA2`, `RA4`, `RA5`, `RA8`, `RA9`

Dependencies:
* `P01-T01`, `P02-T01`

<!-- rpi:phase id=P04 -->
### [ ] P04: Validate authorized comparison and submission

Goals:
* Compare only authorized reference data and submit only explicitly reviewed information, with reconcilable outcomes.

Dependencies:
* P01 integration approval, P02 confirmation experience, P03 provenance contract.

Changes in the map: authorized comparison and submission.

<!-- rpi:task id=P04-T01 -->
#### [ ] P04-T01: Establish integration and outcome contracts

Goals:
* Distinguish unavailable/stale/conflicting comparisons and pending/failed/confirmed submissions without duplicate consequential actions.

Requirements:
* `FR-003`, `FR-004`, `NFR-001`, `NFR-003`; sources `AX6`, `RA1`, `RA3`, `RA7`, `RA9`.
* Define caller authorization, comparison freshness, confirmation binding, duplicate prevention and outcome reconciliation in an approved test environment before enabling writes.

Details:
* An adapter/API is a candidate implementation, not an existing bank interface. The destination, protocols and authoritative transaction identifiers require owner confirmation.
* Do not blindly retry an unknown submission outcome. Return a pending state and reconcile against the authorized system. A read-only comparison must not silently update core records.

References:
* [.copilot-tracking/dt/digital-lending/requirements.md](../../dt/digital-lending/requirements.md): `RA1`, `RA3`, `RA7`, `RA9`

Dependencies:
* `P01-T01`, `P02-T01`, `P03-T01`

<!-- rpi:phase id=P05 -->
### [ ] P05: Prepare a controlled deployment and pilot

Goals:
* Make the approved workflow supportable, recoverable and measurable before a limited pilot.

Dependencies:
* P01-P04 and qualified privacy, security, accessibility, RAI and operations review.

Changes in the map: staff workbench evaluated as an integrated pilot capability.

<!-- rpi:task id=P05-T01 -->
#### [ ] P05-T01: Demonstrate readiness without weakening human review

Goals:
* Provide environment-specific release, rollback, retention/deletion, monitoring, support and incident evidence.

Requirements:
* `FR-004`, `NFR-001`, `NFR-002`, `NFR-003`; sources `RA4-RA9`, `AX1-AX7`.
* Approve recovery and latency targets, capacity, evaluation thresholds and on-call ownership; test failed extraction, access denial, deletion and interrupted submission before real-data pilot.

Details:
* Cloud deployment is conditional on D1. No subscription, region, network layout, availability target, resource count or service SKU is inferred.
* Use non-sensitive operational evidence. Model provenance and corrections need controlled audit access, not raw document values in general logs. Provide a pause/manual fallback runbook.

References:
* [architecture-design-plan.md](./architecture-design-plan.md): per-phase cloud and Well-Architected considerations
* [.copilot-tracking/dt/digital-lending/requirements.md](../../dt/digital-lending/requirements.md): `RA4-RA9` and review gates

Dependencies:
* `P01-T01`, `P02-T01`, `P03-T01`, `P04-T01`

<!-- rpi:phase id=P06 -->
### [ ] P06: Assess optional Marketplace and Agent Store distribution

Goals:
* Establish a route-specific publication decision without converting the staff tablet scope into an assumed public agent.

Dependencies:
* Product decision D3; validated capability and audience before publication readiness can pass.

Changes in the map: conditional distribution readiness.

<!-- rpi:task id=P06-T01 -->
#### [ ] P06-T01: Resolve packaging, integration and support obligations

Goals:
* Produce an approved distribution route, package boundary, customer setup, support and lifecycle handoff if a companion agent is justified.

Requirements:
* `FR-005`, `NFR-001`, `NFR-003`.
* Verify the exact supported package/experience, permissions, publishing eligibility, entitlement model and tenant onboarding; absent decisions remain Not ready.

Details:
* Public distribution, organization sharing and development installation are distinct. Hosting is not an offer type. Do not add an agent, Microsoft 365 data access or Microsoft IQ dependency merely for discoverability.
* This phase assesses publication only. Uploads, authentication, publisher configuration and submissions need separate authorization. No pricing or commercialization decision is made.

References:
* [architecture-design-plan.md](./architecture-design-plan.md): publication and Microsoft IQ sections, with dated Microsoft evidence

Dependencies:
* `P01-T01` for commercial scope; `P05-T01` for a release candidate if publication is selected.

## User Decisions and Requirements

### Confirmed User Direction

* Use the digital-lending session dated 2026-11-30.
* Use the confirmed requirements and review-workbench experience draft.
* Create new draft implementation phases and architecture notes for human review.
* Save architecture deliverables under the approved details root and link the diagram from the notes.
* Include phase-linked security, deployment, Well-Architected, publication and Microsoft IQ considerations without inventing requirements.
* Do not authenticate to Atlassian. No external publication or deployment is authorized.

### Planning Decisions and Feedback

| Group | Decision | Status | Owner | Evidence | Impact |
|-------|----------|--------|-------|----------|--------|
| D1 | Approve platform, ownership, hosting and data boundaries | Unresolved | Bank architecture and security owners | Requirements AX7, RA4; wireframe concept boundary | Blocks deployment design and real-data implementation |
| D2 | Approve supported documents, comparison sources and submission authority | Unresolved | Operations and integration owners | Requirements RA2, RA3, RA7 | Blocks extraction acceptance and live integration |
| D3 | Select commercial audience, agent need and intended Microsoft IQ product | Unresolved | Product and tenant administrators | User requested assessment, not adoption | Blocks publication and IQ integration decisions |

## Planning Readiness and Next Step

* Readiness: Not ready; D1-D3 remain unresolved.
* Current delivered scope: documentation and a draft logical architecture only.
* Evidence boundary: no sensitive workshop input, real documents, credentials or personal data.
* Sources: confirmed session context, requirements, wireframe and public Microsoft guidance.
* Next action: qualified human review of D1-D3 and the draft phase order; no implementation handoff.

## Goals

* Preserve human review, source provenance, clear exceptions and explicit submission outcomes.
* Expose prerequisite decisions before implementation, deployment or distribution.

## Scope and Non-Goals

* In scope: planning, logical diagrams, conditional cloud options and phase-linked review actions.
* Out of scope: real documents, autonomous lending decisions, claimed authenticity verification, live bank connections, application code, deployment, prices, certification and external publication.

## Functional Requirements

* `FR-001`: Support staff document intake and all six experience states (wireframe).
* `FR-002`: Present source-linked proposed fields, correction and per-item review (`RA1`, `RA2`).
* `FR-003`: Distinguish unavailable, stale and conflicting comparisons (`RA3`).
* `FR-004`: Require explicit confirmation and preserve pending/failed/confirmed outcomes (`AX6`, `RA7`).
* `FR-005`: Assess publication options only when audience and route are approved (user-requested planning scope, not a new runtime requirement).

## Non-Functional Requirements

* `NFR-001`: Enforce owner-approved access and handling; demonstrate no unauthorized case access and no document values in repository/general logs (`RA4`, `RA8`).
* `NFR-002`: Evaluate the selected UI against `AX1-AX7` on the target platform. Those requirements hold the proposed measurable thresholds; none has passed testing.
* `NFR-003`: Meet approved field-quality, comparison-freshness, latency and recovery criteria, with controlled evidence of model/review/submission events (`RA3-RA5`, `RA7`, `RA9`). Unset thresholds block implementation readiness rather than defaulting to zero.

## Risks and Open Questions

| Priority | Item | Affected task | Owner | Smallest next evidence |
|----------|------|---------------|-------|------------------------|
| High | D1: platform, hosting, ownership and data boundaries unresolved | P01-T01, P05-T01 | Bank architecture, security and privacy owners | Approved boundary/handling record |
| High | D2: supported documents, quality thresholds and authority unresolved | P03-T01, P04-T01 | Model, operations and integration owners | Approved scope and authorized interface contracts |
| High | Pilot evidence, support and rollback not established | P05-T01 | Operations and qualified reviewers | Approved non-production test and runbook evidence |
| Medium | D3: publication audience, agent surface and IQ meaning unresolved | P06-T01 | Product and tenant administrators | Explicit business need and route decision |
| Low | Confirmed requirements and wireframe have status assumed, not approved BRD/PRD | All tasks | Product and UX reviewers | Validate proposals; do not infer business sign-off |

## Dependencies

* Named review owners and bank-approved environments; no account access is requested here.
* Supported document samples and ground truth may be handled only in an explicitly approved environment, never this repository.

## Sources

* [.copilot-tracking/research/2026-11-30/digital-lending-session-context.md](../../research/2026-11-30/digital-lending-session-context.md): session, evidence boundary and approved output root
* [.copilot-tracking/dt/digital-lending/requirements.md](../../dt/digital-lending/requirements.md): proposed AX1-AX7 and RA1-RA9 safeguards
* [.copilot-tracking/dt/digital-lending/wireframes/review-workbench.md](../../dt/digital-lending/wireframes/review-workbench.md): six proposed experience states
* Live user confirmation on 2026-11-30: approved sources, output root and creation of new drafts, not approval of the proposed design
* Quick business-source search: ADR/BRD/PRD identifiers under `docs/planning/` and tracking BRD/PRD/ADR roots; no relevant business sources found. No committed business-source identifiers are asserted.

## Critique Disposition

* Setting: standard, default
* Status: not run; the plan is not implementation-ready
* Verdict: unavailable, not Pass

## Artifact Self-Check

* Phase/task IDs, dependency order, source links and requirements mapping are recorded.
* Production code/test removals: none. Additions in this request: four hand-authored design artifacts, a generated architecture SVG, a render configuration and the directly related session authorization record; no application files or runtime tests.
* Future test ownership: UX/accessibility for P02, model/data for P03, integration for P04, operations/security for P05, publishing/tenant admins for P06. Exact suites and test-count limits require the selected implementation; no tests are prescribed against nonexistent modules.
* Semantic checks are source/phase/link consistency. Runtime, regression, accessibility and cloud checks have not run and cannot be inferred from documentation.
* Canonical inputs are unchanged; diagrams are non-authoritative projections. No human-review checkbox is checked.
* Mermaid CLI 11.17.1 was obtained with user consent through an isolated npm execution cache, without changing repository dependencies. The architecture rendered in light/dark themes and was visually inspected; the plan map rendered successfully. Existing Chrome was used; no browser was installed.
* Source links, phase/security-action mapping and diagram node/class coverage passed static checks. Runtime and infrastructure validation are not applicable to these documentation-only changes.
* Standard critique remains pending until the plan is implementation-ready; it is not skipped or passed.

## Follow-Up Items

* None

## Handoff

No implementation or publishing handoff is authorized.

## Human Review

- [ ] Reviewed and validated by qualified product, architecture, security, privacy, accessibility, RAI and operations reviewers
