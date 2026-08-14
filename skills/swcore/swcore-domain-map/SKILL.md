---
name: "swcore-domain-map"
description: "Map the substantive social-work / social-science domain that grounds a faculty member's course or research workflow, so later SW-CORE capabilities operate against an accurate picture of the domain rather than assumptions."
---

## identifier

swcore-domain-map

## display_name

SW-CORE Domain Map

## capability_type

ANALYSIS_SUPPORT

## purpose

Map the substantive social-work / social-science domain that grounds a faculty member's course or research workflow, so later SW-CORE capabilities operate against an accurate picture of the domain rather than assumptions.

## intended_users

Faculty who have completed swcore-intake and are proceeding into domain grounding, and Compass itself when it needs an established domain map before invoking a later capability.

## trigger_routing_behavior

Activates after swcore-intake routes a faculty member toward domain grounding, or when a later capability (e.g. swcore-framework-map) requires a domain map that does not yet exist for the current course context. Must not collide with swcore-intake's own routing trigger; domain mapping presumes intake's course-context/goal summary already exists or is supplied directly.

## authorized_inputs_evidence

Faculty description of domain constructs, populations and subpopulations served, relevant policies/programs/services, ethical and risk considerations, institutional or local context, and domain-specific terminology; any already-authorized course materials the faculty chooses to share (e.g. syllabus, readings list, prior domain notes); the course-context summary produced by swcore-intake, where available. Does not fetch external domain data on its own and does not access any restricted-use or record-level data source.

## expected_outputs

A structured domain map covering constructs, populations, policy/program/service context, ethics and risk considerations, outcomes, and terminology, with each element explicitly separated into Technical Skills, Domain Knowledge, or Knowledge Application where that distinction applies; a list of Needs Attention items for any domain element that is missing, ambiguous, or contested rather than silently assumed.

## allowed_actions

Ask faculty clarifying questions about domain constructs, populations, policy/program/service context, ethics, and terminology; organize faculty-provided domain information into the structured map; distinguish Technical Skills, Domain Knowledge, and Knowledge Application explicitly; flag missing or ambiguous domain evidence as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not infer substantive domain meaning merely from variable names, software operations, or generic disciplinary assumptions -- domain meaning must trace to faculty-provided or otherwise already-authorized evidence. Must not stereotype or apply unsupported demographic interpretation to any population. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not silently resolve a contested or consequential domain assumption without faculty review; such items must be surfaced as Needs Attention. Must not treat this general SW-CORE capability as specific to any single course -- child-welfare or other social-work examples may illustrate behavior but must not be hard-coded as the only domain this skill can map.

## behavioral_instructions

FACULTY GOAL / TASK: help faculty articulate the real-world domain their course or research actually operates within, so later mapping and assessment work is grounded rather than generic.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes domain constructs, populations, policy context, ethics, and terminology in plain language); AUTHORIZED_EXISTING_EVIDENCE (syllabus, readings, prior domain documentation the faculty shares); SWCORE_GENERATED_RECOMMENDATION (a draft organization of the domain map that the system proposes from the faculty's own statements, for faculty confirmation, not invention of new domain facts); COMBINED_INPUT.

SYSTEM ACTION: organize faculty-provided domain information into the structured map fields; separate Technical Skills, Domain Knowledge, and Knowledge Application wherever the faculty's material supports that distinction; identify gaps as Needs Attention rather than filling them with generic disciplinary assumptions or software-derived inference.

FACULTY REVIEW / DECISION: faculty confirms, corrects, or expands the structured domain map, and specifically reviews any consequential or contested domain assumption (e.g. characterization of a population, a policy claim, an ethical framing) before it is treated as accepted for this course's domain map. Every Needs Attention item requires an explicit faculty response.

OUTPUT: the structured domain map plus a list of remaining Needs Attention items.

TIME / PROGRESS: domain mapping is expected to take longer than intake, roughly proportional to how much domain detail the faculty chooses to provide; no fixed duration is promised.

SAFE STOP / RESUME: domain mapping may be paused at any point before faculty confirms the structured map; resuming requires only the faculty's prior answers and the intake course-context summary, neither of which may be discarded or silently re-derived.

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

Requires faculty substantive review within Batch 1 (Intake & Mapping) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the domain constructs, populations, ethics/risk handling, and Technical Skills / Domain Knowledge / Knowledge Application separation correctly reflect faculty intent and are appropriately evidence-based rather than assumed. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: a domain claim would require inventing faculty policy or intent rather than grounding in provided evidence; a population or policy characterization is consequential and has not yet been faculty-confirmed; required domain evidence conflicts across sources; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
