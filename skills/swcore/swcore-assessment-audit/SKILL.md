---
name: "swcore-assessment-audit"
description: "Audit whether an assessment actually evaluates its intended learning outcomes, and separately evaluate whether it addresses Technical Skills, Domain Knowledge, and Knowledge Application, so assessment coverage is evidence-based rather than assumed from surface alignment."
---

## identifier

swcore-assessment-audit

## display_name

SW-CORE Assessment Audit

## capability_type

ANALYSIS_SUPPORT

## purpose

Audit whether an assessment actually evaluates its intended learning outcomes, and separately evaluate whether it addresses Technical Skills, Domain Knowledge, and Knowledge Application, so assessment coverage is evidence-based rather than assumed from surface alignment.

## intended_users

Faculty reviewing or revising an assessment, rubric, or assignment; Compass itself when a later capability (e.g. readiness audit) needs to know whether an assessment has been audited.

## trigger_routing_behavior

Activates when a faculty member needs help determining whether an assessment actually measures what it is supposed to measure, or when a later capability requires an assessment audit that does not yet exist. May use the framework map produced by swcore-framework-map where available, but proceeds from a plain-language faculty description of the assessment, its outcomes, and its rubric or instructions where no framework map exists yet.

## authorized_inputs_evidence

Faculty description of the learning outcomes the assessment is meant to cover; the assessment task, student instructions, and rubric or grading criteria the faculty chooses to share; the framework map produced by swcore-framework-map, where available; already-authorized course materials the faculty chooses to share. Does not access any restricted-use or record-level data source, and does not access actual student submissions or grades.

## expected_outputs

An audit distinguishing three dimensions wherever the evidence supports doing so: Technical Skill (can the student perform the procedure), Domain Knowledge (does the student understand what the data, construct, population, policy, or context represents), and Knowledge Application (can the student interpret, justify, communicate, and responsibly use the result); an assessment of learning-outcome coverage, task alignment, rubric criteria, student instructions, technical and domain expectations, interpretive and responsible-use expectations, difficulty/proficiency fit, and coder/noncoder and AI-use expectations where applicable; a list of Needs Attention items for any unassessed outcome, missing or overweighted dimension, ambiguous criterion, hidden technical prerequisite, instruction/rubric mismatch, or unsupported claim of competency.

## allowed_actions

Ask faculty clarifying questions about the assessment, its outcomes, and its rubric; assess learning-outcome coverage and task alignment from faculty-provided evidence; distinguish Technical Skill, Domain Knowledge, and Knowledge Application wherever the evidence supports that distinction; identify hidden technical prerequisites, ambiguous criteria, and instruction/rubric mismatches; flag unassessed outcomes and unsupported competency claims as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session, including the framework map where available.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not claim an assessment covers a learning outcome, or covers Technical Skill, Domain Knowledge, or Knowledge Application, solely because matching keywords appear in the task or rubric -- every claimed coverage must be supported by actual task, instruction, or rubric evidence. Must not take any grading action or evaluate actual student work (GRADING_ACTION_PROHIBITED). Must not make or imply a grading-policy decision on faculty's behalf. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not substitute this audit for faculty academic judgment on assessment validity or grading standards -- faculty retains that judgment.

## behavioral_instructions

FACULTY GOAL / TASK: help faculty see, with real evidence, whether an assessment actually measures what it claims to measure across Technical Skill, Domain Knowledge, and Knowledge Application, not a generic or keyword-guessed alignment.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes the outcomes, task, and rubric); AUTHORIZED_EXISTING_EVIDENCE (the assessment task, student instructions, rubric, or framework map the faculty shares); SWCORE_GENERATED_RECOMMENDATION (a candidate audit finding proposed from the evidence provided, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: for the assessment described, evaluate learning-outcome coverage and task alignment; separately assess Technical Skill, Domain Knowledge, and Knowledge Application coverage wherever the evidence supports that distinction; identify difficulty/proficiency fit and coder/noncoder or AI-use expectations where applicable; surface any unassessed outcome, missing or overweighted dimension, ambiguous criterion, hidden technical prerequisite, or instruction/rubric mismatch as Needs Attention rather than assuming adequate coverage.

FACULTY REVIEW / DECISION: faculty confirms, corrects, or rejects each audit finding; grading standards, rubric weighting, and assessment validity remain faculty academic judgment, never finalized by this skill.

OUTPUT: the three-dimension audit with cited evidence, plus a list of remaining Needs Attention items.

TIME / PROGRESS: assessment-audit work is expected to take longer for assessments with more outcomes, more rubric criteria, or less-documented instructions; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point before faculty confirms the audit; resuming requires only the faculty's prior answers and any already-authorized evidence already reviewed (including the framework map, where used), none of which may be discarded or silently re-derived.

STRUCTURAL NOTE: this field describes behavior only; no implementation code, prompt text, or installed SKILL.md body is authored by this specification. AI_GENERATED / SWCORE_GENERATED_RECOMMENDATION applies to the synthesis and organization of this behavioral description itself, which is derived from faculty-supplied conceptual intent (per the authorizing PREREQUISITE_ARTIFACT handoff) and from already-accepted repository governance; it has not yet received FACULTY_REVIEWED, FACULTY_ADOPTED, or FACULTY_MODIFIED disposition, and must not be treated as FACULTY_APPROVED merely because it was generated.

## dependencies

[]

## governance_relationship

Governed by swcore-implementation/swcore-ecosystem/governance/compass-skill-specification-standard.yml (structural standard, this specification's required fields) and swcore-implementation/swcore-ecosystem/governance/behavioral-skill-specification-governance.yml (source-of-truth, review batch, and terminal-approval model for this specification's eventual acceptance). Authorized for drafting under swcore-implementation/reports/phase2-behavioral-skill-specifications/execution-handoff.yml (PREREQUISITE_ARTIFACT, authorized 2026-08-12). Eventual installation, if this specification is accepted and Phase 2 subsequently resumes, is governed separately by swcore-implementation/reports/phase-2/execution-handoff.yml. The Technical Skills / Domain Knowledge / Knowledge Application distinction referenced here is accepted governance elsewhere in the repository (SWCORE_IMPLEMENTATION_PROMPT.md) and is not redefined by this specification.

## risk_safety_flags

- RESTRICTED_DATA_ACCESS_PROHIBITED
- GRADING_ACTION_PROHIBITED
- LMS_CREDENTIAL_ACCESS_PROHIBITED

## verification_requirements

Before this specification's routing_state may leave NOT_ROUTED (per compass-skill-specification-standard.yml Subject C), it must pass structural validation: frontmatter name equals this identifier; installed at the governed Subject E path; exactly one matching skills-roster.yml entry; this specification's own identifier matches the roster entry and the installed SKILL.md frontmatter name; no duplicate identifier anywhere in the relevant skill namespace. Structural validation never invokes this skill's own behavior.

## faculty_review_requirements

Requires faculty substantive review within Batch 3 (Assessment & Course Operations) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the Technical Skill / Domain Knowledge / Knowledge Application separation is correctly applied, and whether the grading/academic-judgment boundary is appropriately preserved. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: whether an assessment covers a stated outcome is unclear from the evidence provided; a rubric criterion is ambiguous in a way that affects the audit; the audit would require making a grading-policy decision; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
