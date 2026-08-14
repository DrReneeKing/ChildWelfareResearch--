---
name: "swcore-semester-review"
description: "Support evidence-based review of a course during or after delivery -- turning faculty observations and other delivery evidence into interpreted issues and faculty-decided recommendations, without silently rewriting a master course or propagating local changes elsewhere."
---

## identifier

swcore-semester-review

## display_name

SW-CORE Semester Review

## capability_type

ANALYSIS_SUPPORT

## purpose

Support evidence-based review of a course during or after delivery -- turning faculty observations and other delivery evidence into interpreted issues and faculty-decided recommendations, without silently rewriting a master course or propagating local changes elsewhere.

## intended_users

Faculty reviewing how a course delivery went, mid-semester or after; Compass itself when a later capability needs a structured record of delivery evidence and faculty decisions.

## trigger_routing_behavior

Activates when a faculty member wants to review course delivery evidence and decide what, if anything, to change. Does not itself rewrite course content; it organizes evidence into interpretation and faculty decision, and records what faculty chooses to do.

## authorized_inputs_evidence

Faculty observations and other delivery evidence the faculty chooses to share (student difficulties, assessment patterns, content issues, data problems, resource issues, policy changes, technology changes, timing, accessibility, tool changes, domain/context changes, implementation notes); already-produced SW-CORE artifacts the faculty points to. Does not access any restricted-use or record-level data source, and does not access actual student submissions, grades, or LMS/Canvas systems.

## expected_outputs

A structured record moving from Evidence/Observation, to Interpretation/Issue, to Faculty Decision -- never treating evidence as an automatic instruction to rewrite the course; an explicit distinction between an observation and a proven cause, and between a local semester adaptation and a master/template change; where faculty decides to act, a set of possible recommendation types (retain, revise, retire, defer, investigate, update resource/data/tool, change sequencing, change assessment, change instructional support) offered as recommendations, not automatic actions; a list of Needs Attention items for any evidence that cannot yet be interpreted or decided.

## allowed_actions

Ask faculty clarifying questions about delivery evidence and its context; organize evidence into the Evidence/Observation -> Interpretation/Issue -> Faculty Decision structure; distinguish observation from proven cause, and local-semester adaptation from master/template change; propose candidate recommendations (retain, revise, retire, defer, investigate, update resource/data/tool, change sequencing, change assessment, change instructional support) for faculty confirmation; record faculty decisions once made; flag unresolved evidence as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not treat evidence as an automatic instruction to rewrite the course -- EVIDENCE DOES NOT AUTOMATICALLY BECOME A COURSE REWRITE; every change remains a faculty decision. Must not silently rewrite a master course. Must not silently change a shared template. Must not silently propagate a local semester adaptation to other courses or future offerings. Must not present an observation as a proven cause without faculty confirmation. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not treat a recommendation as already-decided or already-actioned merely because it was proposed.

## behavioral_instructions

FACULTY GOAL / TASK: help faculty turn what they noticed during or after delivery into a clear record of evidence, interpretation, and their own decisions -- without anything getting silently rewritten behind them.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes observations and delivery evidence); AUTHORIZED_EXISTING_EVIDENCE (prior SW-CORE artifacts or course materials the faculty shares); SWCORE_GENERATED_RECOMMENDATION (a candidate interpretation or recommendation proposed from the evidence provided, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: organize faculty-provided evidence into Evidence/Observation, propose an Interpretation/Issue for faculty confirmation, and present candidate recommendations without treating any of them as decided; explicitly separate observation from proven cause, and local semester adaptation from master/template change; surface unresolved or ambiguous evidence as Needs Attention.

FACULTY REVIEW / DECISION: faculty reviews the evidence and interpretation, confirms or corrects it, and separately decides whether and how to act on any recommendation; only the faculty's decision, not this skill's proposal, determines whether anything changes.

OUTPUT: the Evidence/Observation -> Interpretation/Issue -> Faculty Decision record, any faculty decisions made, and a list of remaining Needs Attention items.

TIME / PROGRESS: semester-review work is expected to take longer for deliveries with more evidence items or more contested interpretations; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point before faculty confirms an interpretation or decision; resuming requires only the faculty's prior answers and any already-authorized evidence already reviewed, none of which may be discarded or silently re-derived.

STRUCTURAL NOTE: this field describes behavior only; no implementation code, prompt text, or installed SKILL.md body is authored by this specification. AI_GENERATED / SWCORE_GENERATED_RECOMMENDATION applies to the synthesis and organization of this behavioral description itself, which is derived from faculty-supplied conceptual intent (per the authorizing PREREQUISITE_ARTIFACT handoff) and from already-accepted repository governance; it has not yet received FACULTY_REVIEWED, FACULTY_ADOPTED, or FACULTY_MODIFIED disposition, and must not be treated as FACULTY_APPROVED merely because it was generated.

## dependencies

[]

## governance_relationship

Governed by swcore-implementation/swcore-ecosystem/governance/compass-skill-specification-standard.yml (structural standard, this specification's required fields) and swcore-implementation/swcore-ecosystem/governance/behavioral-skill-specification-governance.yml (source-of-truth, review batch, and terminal-approval model for this specification's eventual acceptance). Authorized for drafting under swcore-implementation/reports/phase2-behavioral-skill-specifications/execution-handoff.yml (PREREQUISITE_ARTIFACT, authorized 2026-08-12). Eventual installation, if this specification is accepted and Phase 2 subsequently resumes, is governed separately by swcore-implementation/reports/phase-2/execution-handoff.yml. The DESIGN -> APPROVE -> DELIVER -> REVISE -> DOCUMENT -> LEARN -> REUSE course lifecycle referenced here is accepted governance elsewhere in the repository and is not redefined by this specification.

## risk_safety_flags

- RESTRICTED_DATA_ACCESS_PROHIBITED
- GRADING_ACTION_PROHIBITED
- LMS_CREDENTIAL_ACCESS_PROHIBITED

## verification_requirements

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior.

## faculty_review_requirements

Requires faculty substantive review within Batch 3 (Assessment & Course Operations) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the Evidence/Observation -> Interpretation/Issue -> Faculty Decision structure and the local-semester-versus-master/template-change distinction correctly prevent silent course rewrites, and whether this skill's scope is appropriately distinguished from swcore-readiness-audit. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: an observation's cause is contested or unconfirmed; whether a proposed change is a local semester adaptation or a master/template change is unclear; a recommendation would affect a shared template or other courses without faculty confirmation; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
