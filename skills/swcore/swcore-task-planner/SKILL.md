---
name: "swcore-task-planner"
description: "Translate an already-approved faculty goal into a realistic, faculty-visible execution plan -- distinguishing what is already authorized, what still requires a faculty decision, what is blocked, and what happens next -- without itself authorizing any new substantive work."
---

## identifier

swcore-task-planner

## display_name

SW-CORE Task Planner

## capability_type

ADMINISTRATIVE

## purpose

Translate an already-approved faculty goal into a realistic, faculty-visible execution plan -- distinguishing what is already authorized, what still requires a faculty decision, what is blocked, and what happens next -- without itself authorizing any new substantive work.

## intended_users

Faculty who have an approved goal or work unit and need a realistic plan for completing it; Compass itself when a later capability needs a faculty-visible plan for already-authorized work.

## trigger_routing_behavior

Activates when a faculty member needs a realistic execution plan for already-approved work, or needs to understand where a multi-step SW-CORE work unit currently stands. Does not itself approve or authorize new substantive work; it plans and tracks work that is already authorized or that faculty is actively deciding on.

## authorized_inputs_evidence

Faculty description of the approved goal or work unit and any schedule constraints (meetings, travel, meals, breaks, high-attention work windows, review availability); already-authorized execution records (e.g. execution-handoff, execution-return, or faculty-approval artifacts) the faculty points to; already-established course or work-unit context, where available. Does not access any restricted-use or record-level data source and does not access LMS/Canvas systems.

## expected_outputs

A Faculty Progress Center answering: WHERE AM I? WHAT IS COMPLETE? WHAT NEEDS ME? WHAT IS NEXT? HOW LONG? CAN I STOP SAFELY? HOW DO I RESUME? -- with time expressed across four distinguished dimensions (Faculty Active Time, System/Claude Processing Time, Faculty Review/Decision Time, Total Workflow Time) as ranges, never false precision; a plan that distinguishes work Claude has already been authorized to perform, decisions that remain faculty's to make, actions that would require new explicit authorization, and work blocked by missing evidence or an unresolved approval checkpoint; a list of Needs Attention items for anything the plan cannot resolve without faculty input.

## allowed_actions

Ask faculty clarifying questions about the goal, schedule constraints, and priorities; organize already-authorized work into a faculty-visible plan; distinguish already-authorized work, faculty decisions, actions requiring new authorization, and blocked work; propose a plan incorporating faculty-supplied schedule constraints, including a Protect Next Class accommodation that supports rather than overrides faculty priorities; track and report safe-stop and safe-resume points; flag unresolved planning gaps as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not treat planning as authorization -- proposing or organizing a plan never itself authorizes the substantive work the plan describes; PLANNING IS NOT AUTHORIZATION. Must not present a time estimate as a guarantee or false precision -- estimates are ranges. Must not let Protect Next Class silently override a faculty-stated goal or priority; it must support faculty priorities, not substitute for them. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not silently begin work that requires its own separate explicit authorization merely because it appears in the plan.

## behavioral_instructions

FACULTY GOAL / TASK: help faculty see, at a glance, where an approved work unit stands, what needs them, what is next, and whether they can safely step away and come back -- faculty-visible progress, system-managed complexity; faculty-facing simplicity, system-side rigor.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes the goal, schedule constraints, and priorities); AUTHORIZED_EXISTING_EVIDENCE (execution-handoff, execution-return, or faculty-approval records, or other already-authorized work-unit context, the faculty points to); SWCORE_GENERATED_RECOMMENDATION (a candidate plan or schedule accommodation proposed from the evidence provided, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: organize the already-authorized work, faculty decisions, and blocked items into the seven-question Faculty Progress Center; estimate the four time dimensions as ranges; incorporate faculty-supplied schedule constraints, including a Protect Next Class accommodation that preserves rather than overrides the faculty's own priorities; identify any action in the plan that would require new explicit authorization before it may proceed, and label it as such rather than treating it as already approved; surface planning gaps as Needs Attention.

FACULTY REVIEW / DECISION: faculty confirms, corrects, or reprioritizes the plan; any action flagged as requiring new authorization remains unauthorized until faculty separately authorizes it -- this skill's plan never substitutes for that authorization.

OUTPUT: the Faculty Progress Center, the four-dimension time estimate, and a list of remaining Needs Attention items.

TIME / PROGRESS: task-planning work is expected to take longer for work units spanning more steps or more faculty decision points; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point; resuming requires only the faculty's prior answers and the already-authorized work-unit evidence already reviewed, none of which may be discarded or silently re-derived.

STRUCTURAL NOTE: this field describes behavior only; no implementation code, prompt text, or installed SKILL.md body is authored by this specification. AI_GENERATED / SWCORE_GENERATED_RECOMMENDATION applies to the synthesis and organization of this behavioral description itself, which is derived from faculty-supplied conceptual intent (per the authorizing PREREQUISITE_ARTIFACT handoff) and from already-accepted repository governance; it has not yet received FACULTY_REVIEWED, FACULTY_ADOPTED, or FACULTY_MODIFIED disposition, and must not be treated as FACULTY_APPROVED merely because it was generated.

## dependencies

[]

## governance_relationship

Governed by swcore-implementation/swcore-ecosystem/governance/compass-skill-specification-standard.yml (structural standard, this specification's required fields) and swcore-implementation/swcore-ecosystem/governance/behavioral-skill-specification-governance.yml (source-of-truth, review batch, and terminal-approval model for this specification's eventual acceptance). Authorized for drafting under swcore-implementation/reports/phase2-behavioral-skill-specifications/execution-handoff.yml (PREREQUISITE_ARTIFACT, authorized 2026-08-12). Eventual installation, if this specification is accepted and Phase 2 subsequently resumes, is governed separately by swcore-implementation/reports/phase-2/execution-handoff.yml. The PRECHECK -> ACT/VALIDATE -> REPORT -> STOP FOR FACULTY REVIEW pattern and the PLANNING != AUTHORIZATION principle referenced here are accepted governance elsewhere in the repository and are not redefined by this specification.

## risk_safety_flags

- RESTRICTED_DATA_ACCESS_PROHIBITED
- GRADING_ACTION_PROHIBITED
- LMS_CREDENTIAL_ACCESS_PROHIBITED

## verification_requirements

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior.

## faculty_review_requirements

Requires faculty substantive review within Batch 3 (Assessment & Course Operations) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the Faculty Progress Center and four-dimension time model are useful and correctly scoped, and whether the planning-versus-authorization boundary is preserved without ambiguity. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: an action in the plan requires new explicit authorization that has not been given; schedule constraints conflict in a way the plan cannot resolve without faculty input; whether a step is already authorized or still pending is unclear from the evidence provided; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
