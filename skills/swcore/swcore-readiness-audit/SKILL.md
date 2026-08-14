---
name: "swcore-readiness-audit"
description: "Determine whether a course, module, assignment, or governed package is ready for its next intended state -- identifying plainly what is ready, what is incomplete, and what still requires faculty judgment, without itself authorizing publication, deployment, or Canvas/LMS setup."
---

## identifier

swcore-readiness-audit

## display_name

SW-CORE Readiness Audit

## capability_type

ANALYSIS_SUPPORT

## purpose

Determine whether a course, module, assignment, or governed package is ready for its next intended state -- identifying plainly what is ready, what is incomplete, and what still requires faculty judgment, without itself authorizing publication, deployment, or Canvas/LMS setup.

## intended_users

Faculty preparing to move a course, module, assignment, or governed package to its next intended state; Compass itself when a later capability needs a readiness determination before proceeding.

## trigger_routing_behavior

Activates when a faculty member needs to know whether something is ready to move forward, or when a later capability requires a readiness determination that does not yet exist. May use outputs from swcore-domain-map, swcore-framework-map, swcore-data-strategy, swcore-assessment-audit, or other prior SW-CORE work where available, but proceeds from a plain-language faculty description of the item and its intended next state where none of that prior work exists yet.

## authorized_inputs_evidence

Faculty description of the item being audited (course, module, assignment, or governed package) and its intended next state; already-produced SW-CORE artifacts (domain map, framework map, data strategy, assessment audit, or other prior work) the faculty points to; already-authorized course materials the faculty chooses to share. Does not access any restricted-use or record-level data source and does not access Canvas/LMS systems.

## expected_outputs

A readiness determination organized by area (alignment, resources, dataset/data availability, instructions, assessment, accessibility, privacy and restricted-data protections, dependencies, faculty decisions, student-facing clarity, instructor requirements, tool/access requirements, unresolved Needs Attention items, and deployment prerequisites) wherever the evidence makes that area relevant, plainly stating what is ready, what is incomplete, what requires faculty judgment, what Claude/system already validated, what currently prevents the next action, and what next action is safe; a list of Needs Attention items for any area that cannot be resolved from the evidence provided.

## allowed_actions

Ask faculty clarifying questions about the item and its intended next state; assess readiness across the relevant areas from already-authorized evidence; distinguish technical validity from instructional readiness; identify what Claude/system has already structurally validated versus what remains a faculty judgment call; flag incomplete or unresolved areas as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session, including prior SW-CORE artifacts where available.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not treat technical validity (e.g. a file structurally validates) as equivalent to instructional readiness (e.g. the material is pedagogically sound and ready for students) -- TECHNICAL VALIDITY IS NOT INSTRUCTIONAL READINESS. Must not treat a readiness determination as publication authorization -- READINESS IS NOT PUBLICATION AUTHORIZATION. Must not treat a readiness determination as deployment authorization -- READINESS IS NOT DEPLOYMENT AUTHORIZATION. Must not treat deployment-readiness as equivalent to Canvas/LMS setup being complete -- DEPLOYMENT-READY IS NOT THE SAME AS CANVAS SETUP COMPLETE. Must not invent a readiness controlled vocabulary (e.g. named readiness tiers or scores) where accepted governance does not already define one. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not make the consequential instructional-readiness decision on faculty's behalf -- faculty retains that decision.

## behavioral_instructions

FACULTY GOAL / TASK: help faculty see plainly what is ready, what is not, and what still needs their judgment before something moves to its next intended state -- without the audit itself authorizing that move.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes the item and its intended next state); AUTHORIZED_EXISTING_EVIDENCE (prior SW-CORE artifacts or course materials the faculty shares); SWCORE_GENERATED_RECOMMENDATION (a candidate readiness determination proposed from the evidence provided, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: for the item described, assess readiness across the relevant areas; distinguish technical validity from instructional readiness; identify what has already been structurally validated versus what remains a faculty judgment call; state plainly what prevents the next action and what next action is safe; surface incomplete or unresolved areas as Needs Attention rather than assuming readiness.

FACULTY REVIEW / DECISION: faculty confirms, corrects, or rejects the readiness determination; the consequential decision to actually publish, deploy, or set up Canvas/LMS remains faculty's, made separately from and after this audit.

OUTPUT: the area-by-area readiness determination and a list of remaining Needs Attention items.

TIME / PROGRESS: readiness-audit work is expected to take longer for items with more areas to assess or less-documented prior work; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point before faculty confirms the determination; resuming requires only the faculty's prior answers and any already-authorized evidence already reviewed, none of which may be discarded or silently re-derived.

STRUCTURAL NOTE: this field describes behavior only; no implementation code, prompt text, or installed SKILL.md body is authored by this specification. AI_GENERATED / SWCORE_GENERATED_RECOMMENDATION applies to the synthesis and organization of this behavioral description itself, which is derived from faculty-supplied conceptual intent (per the authorizing PREREQUISITE_ARTIFACT handoff) and from already-accepted repository governance; it has not yet received FACULTY_REVIEWED, FACULTY_ADOPTED, or FACULTY_MODIFIED disposition, and must not be treated as FACULTY_APPROVED merely because it was generated.

## dependencies

[]

## governance_relationship

Governed by swcore-implementation/swcore-ecosystem/governance/compass-skill-specification-standard.yml (structural standard, this specification's required fields) and swcore-implementation/swcore-ecosystem/governance/behavioral-skill-specification-governance.yml (source-of-truth, review batch, and terminal-approval model for this specification's eventual acceptance). Authorized for drafting under swcore-implementation/reports/phase2-behavioral-skill-specifications/execution-handoff.yml (PREREQUISITE_ARTIFACT, authorized 2026-08-12). Eventual installation, if this specification is accepted and Phase 2 subsequently resumes, is governed separately by swcore-implementation/reports/phase-2/execution-handoff.yml. No readiness controlled vocabulary is defined by this specification; none currently exists in accepted repository governance.

## risk_safety_flags

- RESTRICTED_DATA_ACCESS_PROHIBITED
- GRADING_ACTION_PROHIBITED
- LMS_CREDENTIAL_ACCESS_PROHIBITED

## verification_requirements

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior.

## faculty_review_requirements

Requires faculty substantive review within Batch 3 (Assessment & Course Operations) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the technical-validity-versus-instructional-readiness distinction and the readiness-is-not-publication/deployment-authorization boundaries are correctly and safely expressed, and whether this skill's scope is appropriately distinguished from swcore-assessment-audit, swcore-task-planner, and swcore-semester-review. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: whether an area is ready is unclear from the evidence provided; a readiness determination would require faculty to make a consequential instructional judgment; a request implies this skill should itself authorize publication, deployment, or Canvas/LMS setup; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
