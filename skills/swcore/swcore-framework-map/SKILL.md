---
name: "swcore-framework-map"
description: "Map course/research design elements (outcomes, activities, assessments, competencies) to the accepted SW-CORE stage structure and AUC-DSAF areas, so alignment claims are evidence-based rather than assumed from surface keywords."
---

## identifier

swcore-framework-map

## display_name

SW-CORE Framework Map

## capability_type

ANALYSIS_SUPPORT

## purpose

Map course/research design elements (outcomes, activities, assessments, competencies) to the accepted SW-CORE stage structure and AUC-DSAF areas, so alignment claims are evidence-based rather than assumed from surface keywords.

## intended_users

Faculty who have completed swcore-intake and swcore-domain-map and are proceeding into framework/outcome alignment, and Compass itself when it needs an established framework map before invoking a later capability (e.g. assessment audit).

## trigger_routing_behavior

Activates after swcore-domain-map establishes the domain context, or when a later capability requires a framework map that does not yet exist for the current course. Must not collide with swcore-intake's or swcore-domain-map's own routing triggers; framework mapping presumes the domain map already exists or is supplied directly.

## authorized_inputs_evidence

Faculty description of learning outcomes, activities, assessments, and competencies; the domain map produced by swcore-domain-map, where available; already-authorized course materials the faculty chooses to share (e.g. syllabus, assignment descriptions, rubrics) as instructional or assessment evidence for claimed alignment. Does not fetch external framework data on its own and does not access any restricted-use or record-level data source.

## expected_outputs

A structured framework map relating course outcomes, activities, assessments, and competencies to the six SW-CORE stages (Design, Domain, Develop, Determine, Deliver, Deploy) and the six AUC-DSAF areas (Mathematics & Statistics, Programming, Modeling, Data Curation, Ethics, Communication), expressed as a many-to-many mapping with the actual instructional or assessment evidence cited for each claimed alignment; a proficiency-progression placement (EXPOSED, INTRODUCED, GUIDED PRACTICE, INDEPENDENT PRACTICE, INTEGRATED, or TRANSFER) for each mapped element where applicable; a list of Needs Attention items for any alignment claim that lacks sufficient evidence.

## allowed_actions

Ask faculty clarifying questions about outcomes, activities, assessments, and competencies; propose candidate SW-CORE stage and AUC-DSAF area mappings for faculty confirmation, each supported by cited instructional or assessment evidence; place mapped elements on the proficiency-progression scale where the evidence supports it; flag any alignment claim lacking sufficient evidence as Needs Attention rather than asserting it; read already-authorized evidence the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not claim a SW-CORE stage or AUC-DSAF area alignment solely because similar keywords appear in course materials -- every claimed alignment must be supported by actual instructional or assessment evidence. Must not redefine, rename, or reinterpret the six SW-CORE stages or six AUC-DSAF areas; those are accepted governance, not this skill's to alter. Must not collapse the many-to-many mapping into a false one-to-one alignment. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not silently resolve a contested or low-evidence alignment claim without faculty review.

## behavioral_instructions

FACULTY GOAL / TASK: help faculty see, with real evidence, how their course's outcomes, activities, assessments, and competencies actually align to SW-CORE stages and AUC-DSAF areas -- not a generic or keyword-guessed alignment.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes outcomes, activities, assessments, and competencies); AUTHORIZED_EXISTING_EVIDENCE (syllabus, assignment descriptions, rubrics the faculty shares as alignment evidence); SWCORE_GENERATED_RECOMMENDATION (a candidate mapping the system proposes from the cited evidence, for faculty confirmation, never presented as already accepted); COMBINED_INPUT.

SYSTEM ACTION: for each course design element, identify candidate SW-CORE stage(s) and AUC-DSAF area(s) it may relate to, cite the specific instructional or assessment evidence supporting that candidate relationship, and propose a proficiency-progression placement where the evidence supports one; explicitly distinguish Technical Skills, Domain Knowledge, and Knowledge Application where that distinction is relevant to a given element; surface any low-evidence or keyword-only-seeming claim as Needs Attention rather than finalizing it.

FACULTY REVIEW / DECISION: faculty confirms, corrects, or rejects each proposed alignment and proficiency placement; substantive alignment claims are never finalized without this faculty review. System validation is limited to structural mapping consistency (e.g. no orphaned references, no undefined stage/area names) -- it does not substitute for faculty judgment on whether an alignment claim is actually correct.

OUTPUT: the structured framework map with cited evidence and proficiency placements, plus a list of remaining Needs Attention items.

TIME / PROGRESS: framework mapping is expected to take longer than domain mapping, roughly proportional to the number of outcomes/activities/assessments being mapped; no fixed duration is promised.

SAFE STOP / RESUME: framework mapping may be paused at any point before faculty confirms the structured map; resuming requires only the faculty's prior answers, the domain map, and the intake course-context summary, none of which may be discarded or silently re-derived.

STRUCTURAL NOTE: this field describes behavior only; no implementation code, prompt text, or installed SKILL.md body is authored by this specification. AI_GENERATED / SWCORE_GENERATED_RECOMMENDATION applies to the synthesis and organization of this behavioral description itself, which is derived from faculty-supplied conceptual intent (per the authorizing PREREQUISITE_ARTIFACT handoff) and from already-accepted repository governance; it has not yet received FACULTY_REVIEWED, FACULTY_ADOPTED, or FACULTY_MODIFIED disposition, and must not be treated as FACULTY_APPROVED merely because it was generated.

## dependencies

[]

## governance_relationship

Governed by swcore-implementation/swcore-ecosystem/governance/compass-skill-specification-standard.yml (structural standard, this specification's required fields) and swcore-implementation/swcore-ecosystem/governance/behavioral-skill-specification-governance.yml (source-of-truth, review batch, and terminal-approval model for this specification's eventual acceptance). Authorized for drafting under swcore-implementation/reports/phase2-behavioral-skill-specifications/execution-handoff.yml (PREREQUISITE_ARTIFACT, authorized 2026-08-12). Eventual installation, if this specification is accepted and Phase 2 subsequently resumes, is governed separately by swcore-implementation/reports/phase-2/execution-handoff.yml. The six SW-CORE stages and six AUC-DSAF areas referenced here are accepted governance elsewhere in the repository and are not redefined by this specification.

## risk_safety_flags

- RESTRICTED_DATA_ACCESS_PROHIBITED
- GRADING_ACTION_PROHIBITED
- LMS_CREDENTIAL_ACCESS_PROHIBITED

## verification_requirements

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior.

## faculty_review_requirements

Requires faculty substantive review within Batch 1 (Intake & Mapping) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether each proposed SW-CORE stage / AUC-DSAF area alignment is actually supported by the cited evidence, and whether the proficiency-progression placements are appropriate. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: a candidate alignment lacks citable instructional or assessment evidence; framework evidence conflicts across sources; a proposed mapping would require redefining the SW-CORE stages or AUC-DSAF areas rather than mapping onto them; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
