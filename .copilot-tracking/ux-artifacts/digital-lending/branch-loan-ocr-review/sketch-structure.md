<!-- markdownlint-disable-file -->

# UX Artifact: Branch personal-loan OCR review structure

## Artifact Context

* Project: digital-lending
* Subject: Branch personal-loan OCR review wireframe structure
* Mode: sketch-structure
* Status: partial
* Sources: User-provided details in conversation; no workshop evidence or canvas file was read

## Observed

* None. No staff workflow was directly observed and no prototype was tested.

## Reported

* The intended pilot is one main branch, up to 20 staff, during 9 a.m.-6 p.m., for personal loans.
* Staff currently read paper lending documents and key information into a system.
* The proposed staff-only tablet flow accepts documents, extracts fields, may compare them with core banking information, and presents results for staff review and correction before submission.

## Assumed

* The first low-fidelity concept can be represented as a staff tablet workbench with a document intake area and a review area. This is a sketching aid, not a confirmed screen design; validate it with branch staff.

## Unresolved

* Which documents and fields are in the first pilot, and how are they ordered or grouped?
* Which core banking fields are available for comparison, and how should a mismatch, missing value, or unreadable field be represented?
* What feedback, correction, retry, and exception states should staff see?
* What conditions allow staff to proceed to submission, and what does the tablet do after submission?
* What authentication, privacy, retention, and shared-device requirements constrain the screen content?
* Which tablet size, orientation, and any existing design system should the prototype use?

## Surface Scope

| Surface | Intended user outcome | Entry context | Source boundary |
|---|---|---|---|
| Staff personal-loan document workbench | Add loan documents and review extracted information before submission | Branch staff assist a customer applying for a personal loan | Covers the staff tablet concept only; excludes customer self-service, underwriting decisions, and backend design |

## Surface Composition

| Surface | Region | Order | Content purpose | Control or content element | Visible label or affordance | Applies in state | Basis and source |
|---|---|---|---|---|---|---|
| Staff workbench | Main | 1 | Add loan documents for processing | Document intake | Not specified | Intake | Reported: user describes staff dropping documents into the tablet app |
| Staff workbench | Main | 2 | Show extracted document information | Extracted fields | Not specified | Review | Reported: user requests fields extracted from payslips, ID cards, and other documents; pilot document set is unresolved |
| Staff workbench | Main | 3 | Show comparison results when available | Core banking comparison | Not specified | Review | Reported: user says comparison with core banking information may be needed |
| Staff workbench | Main | 4 | Let staff review and correct information before submission | Review and correction | Not specified | Review | Reported: user explicitly requires human review and correction before submission |

## Interaction States

| Surface | State | Entry condition | Available controls | Information conveyed | Exit condition | Basis and source |
|---|---|---|---|---|---|---|
| Staff workbench | Intake | Staff begins document handling | Document intake; exact controls unresolved | Documents are being provided for extraction | Documents are available for processing; detailed condition unresolved | Reported: user describes staff dropping documents into the app |
| Staff workbench | Review | Extracted fields and any comparison results are presented | Review and correction; exact controls unresolved | Extracted information and comparison results, if available | Staff has reviewed/corrected information and is ready to proceed; precise gate unresolved | Reported: user requires review and correction before submission |

## State Transitions

| Surface | From state | User action or event | To state | Surface change or feedback | Unresolved behavior | Basis and source |
|---|---|---|---|---|---|---|
| Staff workbench | Intake | Staff provides documents | Review | Present extracted fields and comparison results when available | Processing progress, failure, partial results, and retry behavior are undecided | Reported: user describes document intake followed by extracted results and comparison |
| Staff workbench | Review | Staff reviews or corrects extracted information | Ready to submit | Corrected/reviewed information proceeds toward the submission process | Validation rules, confirmation, and final submission screen are undecided | Reported: user requires staff review/correction before starting submission; the ready state is an assumed modeling step |

## Existing Design Intent References

| Surface | Existing record or intent identifier | Relationship to this structure |
|---|---|---|
| Staff workbench | None supplied | No existing design-intent record was provided |

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
