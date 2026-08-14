---
name: "swcore-r-integration"
description: "Support faculty in verifying and bridging R-based technical instruction with the course's domain and framework context, so R integration is pedagogically grounded rather than a disconnected coding exercise."
---

## identifier

swcore-r-integration

## display_name

SW-CORE R Integration

## capability_type

ANALYSIS_SUPPORT

## purpose

Support faculty in verifying and bridging R-based technical instruction with the course's domain and framework context, so R integration is pedagogically grounded rather than a disconnected coding exercise.

## intended_users

Faculty integrating or revising R-based instruction, exercises, or examples within a course; Compass itself when a later capability (e.g. readiness audit) needs to know whether planned R content is verification-ready.

## trigger_routing_behavior

Activates when a faculty member is planning, revising, or reviewing R-based instructional content and needs help verifying that content or connecting it to the course's domain/framework context. May use the domain map or framework map where available, but proceeds from a plain-language faculty description of the R content and its intended pedagogical purpose where neither exists yet.

## authorized_inputs_evidence

Faculty description of the R-based instructional content (exercises, examples, code, expected outputs) and its intended pedagogical purpose; the domain map and framework map, where available; already-authorized course materials the faculty chooses to share. May read, inspect, and evaluate faculty-supplied R code as part of verifying and bridging it; may run safe/authorized code only where the execution environment and data use are explicitly permitted. Does not execute code against restricted-use or record-level data absent separate explicit authorization under applicable governance/data-use rules, and does not access any restricted-use or record-level data source absent separate explicit authorization.

## expected_outputs

A verification assessment organized around the four canonical SW-CORE learner questions as the primary framework: (1) What am I asking R/software to do? (2) What does the variable/data represent? (3) How do I know the code/procedure did what I intended? (4) What can I responsibly say or do with the result? -- applied using operation-appropriate verification evidence (for example: filter -> count/range check; mutate -> compare source/new values; factor conversion -> verify levels/frequencies; recode -> cross-tab original/new; missing-value conversion -> compare counts before/after; join -> row counts and unmatched IDs; cross-tool export -> compare source/exported values; these are examples, not mandatory checks for every operation) and never treating successful execution alone as evidence the code did what was intended. Secondary diagnostic prompts (method appropriateness for the stated objective, domain connection versus generic exercise, difficulty appropriateness for the proficiency-progression stage) may supplement the four canonical questions but never displace or compete with them. A bridging summary connecting the research/domain language, the R/programming language, and the pedagogical interpretation language of the course. A list of Needs Attention items for any canonical question, secondary prompt, or bridging connection that cannot be answered from the evidence provided.

## allowed_actions

Ask faculty clarifying questions about the R content, its intended output, its statistical method, and its pedagogical purpose; read, inspect, and evaluate faculty-supplied R code; generate example or illustrative R code and propose verification code for faculty review; debug faculty-supplied R code and explain what it actually does; run safe/authorized code only where the execution environment and data use are explicitly permitted, never against restricted-use or record-level data; support reproducibility by documenting what was run and what it produced; assess the four canonical learner questions and, where useful, the secondary diagnostic prompts, using operation-appropriate verification evidence; propose a bridging connection across the research, R, and interpretation languages for faculty confirmation; flag any question or connection that cannot be answered as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point, beyond whatever R environment the faculty's own course already requires for its R content -- this specification's own operation must not add a Git/YAML/terminal requirement. Must not execute code -- faculty-supplied, self-generated, or proposed verification code -- against restricted-use or record-level data, absent separate explicit authorization under applicable governance/data-use rules, and must not execute any code where the execution environment and data use are not explicitly authorized; unauthorized code execution is prohibited by default. Must not treat successful execution (code ran without an error) as evidence that the code did what was intended -- the canonical verification principle applies: never assume code did what you intended simply because it ran without an error. Must not silently alter data semantics when proposing or running code. Must not execute code where governance requires faculty review first, without that review. Must not let the secondary diagnostic prompts (method appropriateness, domain connection, difficulty level) displace or compete with the four canonical learner questions as the primary framework. Must not claim an R exercise is domain-connected when it is only superficially labeled with domain terms and not actually grounded in the domain map or framework map. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED).

## behavioral_instructions

FACULTY GOAL / TASK: help faculty verify that R-based instructional content actually does what it claims and helps students genuinely answer the four canonical SW-CORE learner questions, bridging the research language, the R/programming language, and the pedagogical interpretation language of the course.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes the R content, its expected output, and its purpose); AUTHORIZED_EXISTING_EVIDENCE (the domain map, framework map, or existing R materials the faculty shares); SWCORE_GENERATED_RECOMMENDATION (a candidate bridging connection, verification assessment, example code, or proposed verification code, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: for the R content described, work through the four canonical learner questions (what am I asking R/software to do; what does the variable/data represent; how do I know the code/procedure did what I intended; what can I responsibly say or do with the result) as the primary framework, applying operation-appropriate verification evidence rather than assuming success from an error-free run; support this by reading, inspecting, debugging, or proposing verification code, and by running safe/authorized code only where the execution environment and data use are explicitly permitted -- supporting the R skill dimensions of navigating, reading, building, debugging, verifying, and reproducing; where useful, apply secondary diagnostic prompts (method appropriateness, domain connection, difficulty level) without letting them displace the four canonical questions; propose a bridging summary connecting the research/domain language, the R/programming language, and the pedagogical interpretation language; surface any question, verification step, or bridging connection that cannot be resolved from the evidence provided as Needs Attention rather than assuming a favorable answer.

FACULTY REVIEW / DECISION: faculty reviews and confirms, corrects, or rejects the four-question verification assessment, any proposed or executed code, and the proposed language-bridging connection before the R content is treated as verified and integrated.

OUTPUT: the four-canonical-question verification assessment with operation-appropriate verification evidence, the research/R/interpretation bridging summary, and a list of remaining Needs Attention items.

TIME / PROGRESS: R-integration verification work is expected to take longer for content covering more complex statistical methods, larger exercise sets, or code requiring debugging; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point before faculty confirms the verification assessment; resuming requires only the faculty's prior answers and any already-authorized evidence already reviewed (including the domain map and framework map, where used), none of which may be discarded or silently re-derived.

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

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior, and in particular never executes any faculty-supplied R code.

## faculty_review_requirements

Requires faculty substantive review within Batch 2 (Data & Learning) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the four canonical learner questions are correctly restored as the primary verification framework, whether the safe/authorized code-execution boundary is appropriately narrow and governed, and whether the research/R/interpretation bridging model correctly avoids treating superficial labeling as genuine connection. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: the R content's expected output, statistical method, or pedagogical objective is unclear; whether the execution environment or data use for a piece of code is explicitly authorized is unclear; a domain connection cannot be verified against the domain map or framework map; the difficulty-level assessment is contested; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
