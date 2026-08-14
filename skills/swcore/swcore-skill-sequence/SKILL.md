---
name: "swcore-skill-sequence"
description: "Propose a governed sequencing of technical and domain skill-building across a course or curriculum, grounded in the accepted AUC-DSAF proficiency progression, so skills are introduced, practiced, and integrated in an order that is actually learnable rather than assumed convenient."
---

## identifier

swcore-skill-sequence

## display_name

SW-CORE Skill Sequence

## capability_type

GUIDED_WORKFLOW

## purpose

Propose a governed sequencing of technical and domain skill-building across a course or curriculum, grounded in the accepted AUC-DSAF proficiency progression, so skills are introduced, practiced, and integrated in an order that is actually learnable rather than assumed convenient.

## intended_users

Faculty planning or revising the order in which skills, techniques, or competencies are introduced across a course or program; Compass itself when a later capability (e.g. readiness audit, semester review) needs an established skill sequence.

## trigger_routing_behavior

Activates when a faculty member needs help ordering or pacing skill instruction across a course or curriculum, or when a later capability requires a skill sequence that does not yet exist. May use the framework map produced by swcore-framework-map if supplied directly or already available, but proceeds from a plain-language faculty description of the skills and course structure where no framework map exists yet.

## authorized_inputs_evidence

Faculty description of the skills, techniques, or competencies to be sequenced, and the course or curriculum structure (terms, modules, weeks) they will be sequenced across; the framework map produced by swcore-framework-map, where available; already-authorized course materials the faculty chooses to share. Does not access any restricted-use or record-level data source and does not fetch external curriculum data on its own.

## expected_outputs

A proposed skill sequence mapped against the Learning Path (KNOW -> CONNECT -> PRACTICE -> INTERPRET -> JUSTIFY -> INTEGRATE) and the Technical-Independence Progression (Recognize -> Follow -> Complete -> Modify -> Select -> Build) for each skill, placed at a specific point in the course or curriculum structure; the proficiency-progression scale (EXPOSED, INTRODUCED, GUIDED PRACTICE, INDEPENDENT PRACTICE, INTEGRATED, TRANSFER) may be referenced alongside these as a related framework, never substituted for either progression. A plain-language discussion of any genuine prerequisite relationship (a skill that cannot be reasonably attempted before another has been at least introduced), scaffolding need, or ordering assumption that is not actually supported by the evidence provided; a list of Needs Attention items for any sequencing decision that is contested, ambiguous, or unsupported by the evidence provided.

## allowed_actions

Ask faculty clarifying questions about skills, course structure, and pacing constraints; propose a candidate sequence placing skills along the Learning Path (KNOW -> CONNECT -> PRACTICE -> INTERPRET -> JUSTIFY -> INTEGRATE) and the Technical-Independence Progression (Recognize -> Follow -> Complete -> Modify -> Select -> Build), referencing the proficiency-progression scale where useful; discuss genuine prerequisites, scaffolding needs, and unsupported ordering assumptions in plain language; flag contested or unsupported sequencing decisions as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session, including the framework map where available.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not present a conventional or commonly-used skill order as though it were a genuine prerequisite requirement when it is not. Must not invent a proficiency-progression placement unsupported by faculty-provided evidence or the framework map. Must not substitute the proficiency-progression scale for the Learning Path or the Technical-Independence Progression -- it may be referenced alongside them but does not replace either. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not silently finalize a sequencing decision that faculty have not reviewed, particularly where reordering would affect course pacing or workload.

## behavioral_instructions

FACULTY GOAL / TASK: help faculty put skill instruction in an order students can actually follow -- from knowing -> to doing -> to responsible application -- distinguishing genuine prerequisites from ordering that is simply customary.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes the skills and course structure); AUTHORIZED_EXISTING_EVIDENCE (the framework map, syllabus, or module structure the faculty shares); SWCORE_GENERATED_RECOMMENDATION (a candidate sequence proposed from the evidence provided, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: for the described skills and course structure, propose a sequence placing each skill along the Learning Path (KNOW -> CONNECT -> PRACTICE -> INTERPRET -> JUSTIFY -> INTEGRATE) and the Technical-Independence Progression (Recognize -> Follow -> Complete -> Modify -> Select -> Build), referencing the proficiency-progression scale (EXPOSED through TRANSFER) alongside these where useful, never in place of them; discuss any genuine prerequisite relationship, scaffolding need, or unsupported ordering assumption in plain language rather than a fixed label; surface any sequencing decision lacking clear evidentiary support as Needs Attention.

FACULTY REVIEW / DECISION: faculty reviews and confirms, corrects, or reorders the proposed sequence, including confirming or rejecting any genuine-prerequisite or scaffolding claim, before the sequence is treated as accepted for this course or curriculum.

OUTPUT: the proposed skill sequence mapped to the Learning Path and the Technical-Independence Progression, with proficiency-scale references where useful, plus a list of remaining Needs Attention items.

TIME / PROGRESS: skill-sequencing work is expected to take longer for curricula spanning multiple terms or courses than for a single course; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point before faculty confirms the sequence; resuming requires only the faculty's prior answers and any already-authorized evidence already reviewed (including the framework map, where used), none of which may be discarded or silently re-derived.

STRUCTURAL NOTE: this field describes behavior only; no implementation code, prompt text, or installed SKILL.md body is authored by this specification. AI_GENERATED / SWCORE_GENERATED_RECOMMENDATION applies to the synthesis and organization of this behavioral description itself, which is derived from faculty-supplied conceptual intent (per the authorizing PREREQUISITE_ARTIFACT handoff) and from already-accepted repository governance; it has not yet received FACULTY_REVIEWED, FACULTY_ADOPTED, or FACULTY_MODIFIED disposition, and must not be treated as FACULTY_APPROVED merely because it was generated.

## dependencies

[]

## governance_relationship

Governed by swcore-implementation/swcore-ecosystem/governance/compass-skill-specification-standard.yml (structural standard, this specification's required fields) and swcore-implementation/swcore-ecosystem/governance/behavioral-skill-specification-governance.yml (source-of-truth, review batch, and terminal-approval model for this specification's eventual acceptance). Authorized for drafting under swcore-implementation/reports/phase2-behavioral-skill-specifications/execution-handoff.yml (PREREQUISITE_ARTIFACT, authorized 2026-08-12). Eventual installation, if this specification is accepted and Phase 2 subsequently resumes, is governed separately by swcore-implementation/reports/phase-2/execution-handoff.yml. The proficiency-progression scale referenced here (EXPOSED, INTRODUCED, GUIDED PRACTICE, INDEPENDENT PRACTICE, INTEGRATED, TRANSFER) is accepted governance elsewhere in the repository and is not redefined by this specification. The Learning Path (KNOW, CONNECT, PRACTICE, INTERPRET, JUSTIFY, INTEGRATE) referenced here is accepted governance elsewhere in the repository (SWCORE_IMPLEMENTATION_PROMPT.md; ecosystem-governance.yml) and is not redefined by this specification. The Technical-Independence Progression (Recognize, Follow, Complete, Modify, Select, Build) referenced here is authorized faculty-supplied conceptual source for this work unit per the governing PREREQUISITE_ARTIFACT handoff; a repository-wide governance-artifact search did not separately locate it, and it is not redefined by this specification.

## risk_safety_flags

- RESTRICTED_DATA_ACCESS_PROHIBITED
- GRADING_ACTION_PROHIBITED
- LMS_CREDENTIAL_ACCESS_PROHIBITED

## verification_requirements

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior.

## faculty_review_requirements

Requires faculty substantive review within Batch 2 (Data & Learning) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the Learning Path and Technical-Independence Progression placements are correctly applied, whether the proficiency-progression scale is used only as a reference and not a substitute for either progression, and whether genuine-prerequisite and scaffolding claims are adequately evidenced. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: whether a skill relationship is a genuine prerequisite or merely a customary ordering is unclear from the evidence provided; a proposed sequence would require reordering in a way that materially affects course pacing or workload without faculty confirmation; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
