---
name: "swcore-resource-linker"
description: "Connect faculty to appropriate external and internal resources (datasets, readings, tools, documentation) by reference, preserving each resource's actual access classification rather than copying, embedding, or redistributing restricted content."
---

## identifier

swcore-resource-linker

## display_name

SW-CORE Resource Linker

## capability_type

RESOURCE_LINKING

## purpose

Connect faculty to appropriate external and internal resources (datasets, readings, tools, documentation) by reference, preserving each resource's actual access classification rather than copying, embedding, or redistributing restricted content.

## intended_users

Faculty seeking appropriate resources for a course activity, dataset, or reference need; Compass itself when a later capability (e.g. data strategy) needs a resource identified and linked rather than embedded.

## trigger_routing_behavior

Activates when a faculty member, or a later capability, needs to locate or reference an appropriate resource for a stated purpose. Does not require any specific prior SW-CORE skill to have run; may use course/domain/data-strategy context if supplied directly or produced by an earlier step, but proceeds equally well from a plain-language faculty description of the resource need.

## authorized_inputs_evidence

Faculty description of the resource need and its intended use; any already-authorized resource descriptions, catalogs, or reference lists the faculty chooses to share; course, domain, or data-strategy context already established, where available. Does not access any restricted-use or record-level resource merely to draft or operate this specification; does not fetch external resources on its own.

## expected_outputs

A resource recommendation identifying the candidate resource(s) by reference (link, citation, or access pointer, never a copy of restricted content), an explicit classification of each candidate resource's access level (PUBLIC, RESTRICTED, or PROTECTED), audience (STUDENT-appropriate or INSTRUCTOR-only), and, where it applies, an ACCESS-CONTROLLED condition -- a requirement (e.g. authentication, licensing, or institutional login) that a resource must be obtained or used through, tracked as an orthogonal condition rather than forced to be mutually exclusive with PUBLIC/RESTRICTED/PROTECTED (for example, a resource may be INSTRUCTOR + PROTECTED + ACCESS-CONTROLLED at once), an explicit statement of whether linking is sufficient or whether the faculty member must separately obtain access or permission before use, and a list of Needs Attention items for any resource whose access classification or appropriateness is unclear.

## allowed_actions

Ask faculty clarifying questions about the resource need and its intended use and audience; identify candidate resources from already-authorized evidence; classify each candidate resource's access level (PUBLIC, RESTRICTED, PROTECTED), audience (STUDENT or INSTRUCTOR), and, where it applies, its ACCESS-CONTROLLED condition as an orthogonal descriptor rather than a mutually exclusive category; reference resources by link, citation, or access pointer; state whether separate access or permission is required before use; flag unclear access classification or appropriateness as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must never copy, embed, reproduce, or redistribute the content of a RESTRICTED or PROTECTED resource -- this skill links to and references resources, it does not carry their content. Must not present an INSTRUCTOR-only resource as STUDENT-appropriate, or a RESTRICTED/PROTECTED resource as PUBLIC. Must not assume that the ability to link to a resource implies the faculty member or students already have the access or permission required to use it. Must not access restricted-use data of any kind beyond what is explicitly already-authorized (RESTRICTED_DATA_ACCESS_PROHIBITED as a default absent explicit authorization). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED).

## behavioral_instructions

FACULTY GOAL / TASK: help faculty find and correctly reference an appropriate resource for a stated need, without ever turning a restricted resource into something copied, embedded, or redistributed.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes the resource need, intended use, and audience); AUTHORIZED_EXISTING_EVIDENCE (resource catalogs, reference lists, or prior resource documentation the faculty shares, and already-established course/domain/data-strategy context, used where available, never required); SWCORE_GENERATED_RECOMMENDATION (a candidate resource recommendation, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: for the described resource need, identify candidate resources and reference them by link, citation, or access pointer only; classify each candidate's access level (PUBLIC, RESTRICTED, PROTECTED), intended audience (STUDENT or INSTRUCTOR), and, where it applies, its ACCESS-CONTROLLED condition -- an authentication, licensing, or institutional-login requirement tracked as an orthogonal descriptor a resource may carry alongside its access level and audience, not a category that forces mutual exclusivity with them; state explicitly whether linking alone is sufficient for the faculty's stated use or whether separate access/permission must first be obtained; surface any unclear classification as Needs Attention rather than guessing.

FACULTY REVIEW / DECISION: faculty reviews and confirms resource appropriateness, access classification, and audience designation before a resource recommendation is treated as accepted for the stated use.

OUTPUT: the resource recommendation with access/audience classifications and access-sufficiency statement, plus a list of remaining Needs Attention items.

TIME / PROGRESS: resource-linking work is expected to take longer when an appropriate resource is not immediately obvious or when access classification is ambiguous; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point before faculty confirms the resource recommendation; resuming requires only the faculty's prior answers and any already-authorized evidence already reviewed, none of which may be discarded or silently re-derived.

STRUCTURAL NOTE: this field describes behavior only; no implementation code, prompt text, or installed SKILL.md body is authored by this specification. AI_GENERATED / SWCORE_GENERATED_RECOMMENDATION applies to the synthesis and organization of this behavioral description itself, which is derived from faculty-supplied conceptual intent (per the authorizing PREREQUISITE_ARTIFACT handoff) and from already-accepted repository governance; it has not yet received FACULTY_REVIEWED, FACULTY_ADOPTED, or FACULTY_MODIFIED disposition, and must not be treated as FACULTY_APPROVED merely because it was generated.

## dependencies

[]

## governance_relationship

Governed by swcore-implementation/swcore-ecosystem/governance/compass-skill-specification-standard.yml (structural standard, this specification's required fields) and swcore-implementation/swcore-ecosystem/governance/behavioral-skill-specification-governance.yml (source-of-truth, review batch, and terminal-approval model for this specification's eventual acceptance). Authorized for drafting under swcore-implementation/reports/phase2-behavioral-skill-specifications/execution-handoff.yml (PREREQUISITE_ARTIFACT, authorized 2026-08-12). Eventual installation, if this specification is accepted and Phase 2 subsequently resumes, is governed separately by swcore-implementation/reports/phase-2/execution-handoff.yml.

## risk_safety_flags

- RESTRICTED_DATA_ACCESS_PROHIBITED
- GRADING_ACTION_PROHIBITED
- LMS_CREDENTIAL_ACCESS_PROHIBITED

## verification_requirements

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior.

## faculty_review_requirements

Requires faculty substantive review within Batch 2 (Data & Learning) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the link-versus-embed distinction, the access/audience classification model, the ACCESS-CONTROLLED condition's treatment as an orthogonal descriptor rather than a mutually exclusive category, and the access-sufficiency statement are correctly and safely expressed. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: a candidate resource's access level or audience is unclear; a resource need has no appropriate candidate resource identified; a restricted or protected resource's linking-versus-access-sufficiency status is ambiguous; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
