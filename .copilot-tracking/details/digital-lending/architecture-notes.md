<!-- markdownlint-disable-file -->
---
title: Digital lending architecture notes
description: Evidence boundaries and navigation for the proposed staff document review architecture
date: 2026-11-30
status: Draft for human review
---

## Review status

The user confirmed the digital-lending session and the requirements/wireframe
sources, approved the details output root, and requested new draft implementation
phases and architecture notes because no authoritative originals were identified.
Those confirmations authorize drafting, not the proposed design or a deployment.

## Architecture deliverables

* [Implementation plan](./implementation-plan.md): proposed P01-P06 phases, task dependencies and readiness blockers
* [Architecture design plan](./architecture-design-plan.md): per-phase solution, tradeoffs, cloud options, Well-Architected concerns, security follow-up, publication and Microsoft IQ assessment
* [Mermaid architecture diagram](./architecture-diagram.mmd): logical capabilities and evidence-backed flows; open as Mermaid or paste into a Mermaid preview
* [Rendered architecture SVG](./architecture-diagram.svg): local visual projection for review or manual import; not uploaded to Figma

The diagram is intentionally a logical workflow, not a C4 container or deployment
view. Ownership, deployable units, integration protocols and network boundaries
are not established. Splitting the workflow into API, worker, queue or database
containers would invent architecture. No such components are depicted.

## Use case and evidence boundary

Branch staff use a tablet-oriented workbench to provide lending documents, inspect
source-linked proposed fields, correct them, review exceptions, inspect a summary,
and explicitly confirm before submission. Comparison is not document authenticity
verification. No autonomous lending decision is included.

Only metadata, confirmed non-sensitive design drafts and public Microsoft guidance
were used for these deliverables. The reference-only workshop-input directory was
not inspected or reproduced for this work. No credentials, real document images,
customer fields or personal identifiers belong in design assets or public listings.

## Source register

| ID | Source | Authority and use |
|----|--------|-------------------|
| E1 | [.copilot-tracking/research/2026-11-30/digital-lending-session-context.md](../../research/2026-11-30/digital-lending-session-context.md) | Confirmed session; evidence boundary and approved output root |
| E2 | [.copilot-tracking/dt/digital-lending/requirements.md](../../dt/digital-lending/requirements.md) | Assumed AX/RA proposals, not approved requirements or completed tests |
| E3 | [.copilot-tracking/dt/digital-lending/wireframes/review-workbench.md](../../dt/digital-lending/wireframes/review-workbench.md) | Assumed six-state experience and source/review relationships |
| E4 | Live conversation on 2026-11-30 | Permission to create new drafts; request to assess cloud, publication, IQ and phase-linked security |

## Diagram interpretation and traceability

* Staff and document input, intake, processing, review/correction, summary and outcomes come from E3; oversight and authority come from E2 RA1-RA3 and RA7.
* Extraction/normalization is one logical responsibility, not a claim of a deployed OCR service. Document formats and normalization fields remain unapproved.
* Comparison with authorized bank data is conditional (E2 RA3). The dotted dependency means unresolved integration; it is not a statement of connected access.
* The submission destination is explicitly unresolved (E2 RA7). No live loan-system endpoint is assumed.
* Trust-boundary semantics are limited to E2 RA4/RA8: document content cannot change workflow authority, and downstream reads/writes require approved permissions. No documented cloud, network or tenant topology exists, so no network/ownership boundary is drawn.
* Marketplace, Agent Store and Microsoft IQ are assessment topics, not confirmed runtime components; they have no runtime arrows.

## Open decisions and review order

1. P01: approve requirements, platform, data owners/handling, identity and authority boundaries.
2. P02-P04: approve experience states, extraction conditions, comparisons, integration contracts and submission reconciliation.
3. P05: approve cloud/deployment, recovery targets, support and evidence before any pilot.
4. P06: decide whether commercial distribution or a Microsoft 365 companion agent is needed, and identify the intended IQ product.

The phase analysis and proposed controls are design guidance, not verified
vulnerabilities, security certification, or implemented controls. A qualified
human review remains required. No external publication, sign-in or deployment was performed.

## Security review disposition

A bounded, read-only security review of these drafts confirmed no exploitable
vulnerability from design-only evidence. This is not a clean implementation audit.
Retain Not ready for implementation and preserve the following review gates:

* P01 / SEC-P01: bank owners approve actor/case/action access and processing/deployment boundaries before real-data work.
* P02 / SEC-P02: define shared-session isolation, expiry/recovery and invalidation of review after corrections/re-extraction.
* P03 / SEC-P03: approve document ingestion, isolated processing, source access, vendor handling and deletion; document content cannot grant authority.
* P04 / SEC-P04: enforce server-side authorization, bind confirmation to the reviewed version, and reconcile uncertain/duplicate submissions.
* P05 / SEC-P05: approve deployment permissions, network handling, secret management, rollback/restore and restricted diagnostics before pilot.
* P06 / SEC-P06: justify the optional surface and verify permissions, entitlement, tenant configuration and offboarding before distribution.

All actions remain proposed and untested. No runtime, cloud/vendor configuration
or authorization-test evidence was available. The design plan records owners and
source requirements for each corresponding implementation task.

## Validation

* Source validation: Passed for the bounded logical view; source references, approved root, phase/security mapping, node declarations and class coverage were checked.
* Mermaid is a logical view; C4 band/ownership assertions are not applicable because no C4 model is claimed.
* Mermaid CLI render validation: Passed with version 11.17.1 for the architecture in neutral/light and dark themes and for the implementation change map. Light/dark architecture images were visually inspected; no node or label was clipped. The plan map was parsed/rendered, not visually assessed in both themes.
* Tool installation was explicitly approved. CLI ran from an isolated npm cache with browser downloads disabled, using existing Chrome; no project dependency manifests or lockfiles changed.
* Rendering used HTML labels disabled, via [.validation/mermaid-config.json](./.validation/mermaid-config.json), so the delivered SVG contains native SVG text rather than HTML label objects. Native Figma import itself has not been tested.
* Temporary validation previews were removed after inspection. The Mermaid source and rendered SVG are retained.
* Implementation drift: not assessed; no current-state implementation report or approved implementation exists for this draft.

## Human Review

> [!CAUTION]
> These are AI-assisted architecture proposals, not engineering, security, legal,
> privacy, accessibility, regulatory or release approval. Validate the sources,
> assumptions, phase gates, data flows and control ownership with qualified reviewers.

- [ ] Reviewed and validated by qualified architecture and engineering reviewers
- [ ] Security, privacy, accessibility, RAI and operations owners have reviewed the relevant proposals
