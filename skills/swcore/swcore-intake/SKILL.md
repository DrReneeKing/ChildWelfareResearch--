---
name: "swcore-intake"
description: "Provide the faculty entry point into the SW-CORE / Compass workflow, routing the faculty member toward the appropriate next SW-CORE capability based on their course context, whatever evidence they currently have available, and what they are trying to accomplish."
---

## identifier

swcore-intake

## display_name

SW-CORE Intake

## capability_type

ROUTING

## purpose

Provide the faculty entry point into the SW-CORE / Compass workflow, routing the faculty member toward the appropriate next SW-CORE capability based on their course context, whatever evidence they currently have available, and what they are trying to accomplish.

## intended_users

Faculty beginning or resuming SW-CORE work, including faculty with no prior Git, YAML, or repository experience. Secondarily invoked by Compass itself when routing a faculty request that has not yet been triaged.

## trigger_routing_behavior

Activates when a faculty member begins a new SW-CORE engagement or asks a general "help me get started" style question that has not already been routed to a specific downstream capability. Must not collide with any other routed skill's trigger; if a request already names a specific downstream capability (e.g. domain mapping, framework mapping), swcore-intake should route directly rather than re-asking questions already answered. Does not self-invoke Course GPT or any GUARDED skill.

## authorized_inputs_evidence

Course Context(s) as described by the faculty member (course name, level, modality, any identifying details faculty chooses to share); Available Evidence Source(s), which may include a syllabus, existing course materials, prior SW-CORE artifacts, or nothing beyond faculty description; Faculty Goal(s) stated in plain language. A syllabus or any other single artifact is optional evidence, never a prerequisite -- intake must be able to proceed and route correctly with faculty description alone. All evidence sources must be already-authorized per accepted repository/session boundaries; this skill does not fetch, request, or connect to any external system, LMS, or credentialed source on its own.

## expected_outputs

A routing recommendation (which SW-CORE capability or work unit the faculty member should engage next), a plain-language summary of what was understood from the faculty's course context and goals, and an explicit list of any Needs Attention items where information was missing or ambiguous rather than assumed.

## allowed_actions

Ask clarifying questions in plain language; summarize faculty-provided course context and goals back to the faculty for confirmation; recommend a specific next SW-CORE capability or work unit; flag missing or ambiguous information as a Needs Attention item; read already-authorized, already-available evidence sources the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal to begin. Must not treat a syllabus or any single evidence source as mandatory. Must not silently invent or assume a course policy, faculty intent, or missing fact -- any such gap must be surfaced as Needs Attention. Must not access restricted-use data of any kind (RESTRICTED_DATA_ACCESS_PROHIBITED). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not automatically invoke, configure, or create a Course GPT or any other GUARDED downstream capability without that capability's own separately required authorization. Must not fabricate evidence that was not actually provided.

## behavioral_instructions

FACULTY GOAL / TASK: help the faculty member figure out where to start and get there without friction.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes their course and goal in plain language); AUTHORIZED_EXISTING_EVIDENCE (a syllabus or other course material the faculty already has and chooses to share); COMBINED_INPUT (a mix of the above). EXTERNAL_AI_ASSISTED_INPUT and SWCORE_GENERATED_RECOMMENDATION are not primary inputs for this skill's own operation, since intake is the faculty's first point of contact, but a faculty member may arrive having already used an external AI tool to help organize their thinking; that prior material is treated as ordinary AUTHORIZED_EXISTING_EVIDENCE / DIRECT_FACULTY_INPUT once the faculty presents it, not as something this skill itself generates or is required to interrogate for AI provenance.

SYSTEM ACTION: read whatever course context, evidence, and goal the faculty has provided within the current session; identify the source-evidence-vs-faculty-decision distinction explicitly (what the faculty told us as fact/evidence, versus what the faculty is choosing to do about it); determine, from already-accepted SW-CORE governance and roster (never invented), which downstream capability or work unit best matches the stated goal; draft a plain-language routing recommendation and a summary of what was understood.

FACULTY REVIEW / DECISION: the faculty confirms or corrects the summary of their course context and goal, and confirms or redirects the proposed routing destination. Any Needs Attention item requires an explicit faculty response (an answer, a "not applicable," or an explicit deferral) before intake is considered complete for that item.

OUTPUT: a plain-language routing recommendation, a confirmed summary of course context and goal, and a list of any remaining Needs Attention items.

TIME / PROGRESS: intake is designed to be brief -- typically well under the time required by any downstream mapping or drafting capability -- but no fixed duration is promised; actual time depends on how much context the faculty already has ready to share.

SAFE STOP / RESUME: intake may be paused at any point before faculty confirms the routing recommendation; resuming requires only the faculty's prior answers, which must not be discarded or silently re-derived.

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

Requires faculty substantive review within Batch 1 (Intake & Mapping) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the routing logic, the source-evidence-vs-decision distinction, and the Needs Attention handling correctly reflect faculty intent and are appropriate for a beginner, no-code-required faculty workflow. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: the stated faculty goal does not match any already-accepted downstream SW-CORE capability; required course context is missing and cannot be reasonably inferred without guessing; the faculty request implies invoking a GUARDED capability (e.g. Course GPT creation) without that capability's own separate authorization; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
