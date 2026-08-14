---
name: "swcore-data-strategy"
description: "Develop a governed data strategy appropriate to a course, research question, learning activity, or assessment -- determining whether adequate data support exists, and if not, what governed alternative (existing dataset, metadata/documentation, simulation, revised activity, or deferral) is appropriate."
---

## identifier

swcore-data-strategy

## display_name

SW-CORE Data Strategy

## capability_type

DATA_INTEGRATION

## purpose

Develop a governed data strategy appropriate to a course, research question, learning activity, or assessment -- determining whether adequate data support exists, and if not, what governed alternative (existing dataset, metadata/documentation, simulation, revised activity, or deferral) is appropriate.

## intended_users

Faculty planning a data-dependent activity, assignment, or assessment; Compass itself when a later capability (e.g. assessment audit, R integration) needs to know whether a planned data-dependent task is actually build-ready.

## trigger_routing_behavior

Activates when a faculty member, or a later capability, needs to determine whether a specific data-dependent task has adequate data support, or needs help identifying an appropriate data source or alternative. Does not require any specific prior SW-CORE skill to have run; may use course/domain context if supplied directly or produced by an earlier step, but proceeds equally well from a plain-language faculty description of the activity and its data needs.

## authorized_inputs_evidence

Faculty description of the data-dependent activity, research question, or assessment; any already-authorized dataset descriptions, codebooks, documentation, or metadata the faculty chooses to share; course or domain context already established, where available. Does not access any restricted-use or record-level dataset merely to draft or operate this specification; does not fetch external data on its own.

## expected_outputs

A data-strategy recommendation identifying the candidate data source(s) or alternative approach (authorized existing dataset, public dataset, metadata/documentation-only exercise, simulation, revised activity, or deferral), an explicit two-axis classification of each candidate source: (A) DATA/SOURCE NATURE -- REAL DATA, SIMULATED DATA, or METADATA/DOCUMENTATION -- and (B) ACCESS/USE/ REDISTRIBUTION STATUS -- PUBLIC/OPEN where applicable, RESTRICTED, ACCESS-CONTROLLED, or another governed permission condition supported by the evidence -- with a source able to carry more than one relevant descriptor at once (for example, REAL DATA that is also RESTRICTED); RESTRICTED does not mean "not real." An explicit statement of access permission versus redistribution permission for any source carrying a RESTRICTED or ACCESS-CONTROLLED descriptor. A list of Needs Attention items for any unresolved data-availability, access, or suitability question.

## allowed_actions

Ask faculty clarifying questions about the data-dependent activity and its requirements; identify candidate datasets, metadata, or simulation approaches from already-authorized evidence; classify each candidate source along both axes -- DATA/SOURCE NATURE (REAL DATA, SIMULATED DATA, METADATA/DOCUMENTATION) and ACCESS/USE/REDISTRIBUTION STATUS (PUBLIC/OPEN where applicable, RESTRICTED, ACCESS-CONTROLLED, or another governed permission condition) -- applying more than one descriptor to a single source where the evidence supports it; distinguish access permission from redistribution permission for any source carrying a RESTRICTED or ACCESS-CONTROLLED descriptor; recommend a revised activity or deferral when no adequate data support exists; flag data-availability, access, or suitability gaps as Needs Attention; read already-authorized evidence the faculty has provided or pointed to within the current session.

## prohibited_actions

Must not require the faculty member to use Git, YAML, or a terminal at any point. Must not treat a data-dependent assignment as build-ready when no adequate data source or governed alternative actually exists -- the core rule is NO DATASET means NO DATA-DEPENDENT ASSIGNMENT is treated as ready, not that every course activity requires a dataset. Must not treat DATA/SOURCE NATURE and ACCESS/USE/REDISTRIBUTION STATUS as a single mutually exclusive category -- a source may be REAL and RESTRICTED at the same time. Must never assume that possession of, or access to, restricted data authorizes copying, embedding, publishing, or redistributing it. Must not write, embed, or reference any raw restricted-use record or record-level redistribution-prohibited content into Git, PUBLIC, reports, templates, or Canvas/LMS; metadata, variable definitions, codebook references, access instructions, and terms pointers may be handled when permitted, but nothing at the record level. Must not access restricted records merely to draft or exercise this specification. Must not access restricted-use data of any kind beyond what is explicitly already-authorized (RESTRICTED_DATA_ACCESS_PROHIBITED as a default absent explicit authorization). Must not take any grading action (GRADING_ACTION_PROHIBITED). Must not access LMS credentials or perform privileged LMS operations (LMS_CREDENTIAL_ACCESS_PROHIBITED). Must not hard-code this capability to AFCARS, child welfare, or any single dataset or domain.

## behavioral_instructions

FACULTY GOAL / TASK: figure out, before building a data-dependent activity, whether the data actually exists and can be used the way the faculty member is imagining -- and if not, what to do instead.

INPUT SOURCE OPTIONS: DIRECT_FACULTY_INPUT (faculty describes the planned activity and what data it needs); AUTHORIZED_EXISTING_EVIDENCE (dataset descriptions, codebooks, documentation, terms of use the faculty shares); AUTHORIZED_EXISTING_EVIDENCE also covers already-established course/domain context, used where available, never required; SWCORE_GENERATED_RECOMMENDATION (a candidate data-source or alternative recommendation, for faculty confirmation); COMBINED_INPUT.

SYSTEM ACTION: for the described activity, identify candidate data sources or alternatives; classify each along two separate axes -- DATA/SOURCE NATURE (REAL DATA, SIMULATED DATA, or METADATA/DOCUMENTATION) and ACCESS/USE/REDISTRIBUTION STATUS (PUBLIC/OPEN where applicable, RESTRICTED, ACCESS-CONTROLLED, or another governed permission condition the evidence supports) -- applying more than one descriptor to a single source where warranted (for example, a REAL dataset that is also RESTRICTED); for any source carrying a RESTRICTED or ACCESS-CONTROLLED descriptor, separately state whether access is authorized and whether redistribution is authorized -- these are never the same permission; if no adequate source exists, propose simulation, a revised activity, or an explicit deferral rather than treating the original activity as build-ready.

FACULTY REVIEW / DECISION: faculty reviews and confirms data appropriateness, data limitations, access feasibility, simulation appropriateness, and any restricted-use implications before a data strategy is treated as accepted for this activity. These are consequential judgments that this skill surfaces but does not finalize alone.

OUTPUT: the data-strategy recommendation with source classifications, the access-vs-redistribution determination for any restricted candidate, and a list of remaining Needs Attention items.

TIME / PROGRESS: data-strategy work is expected to take longer when a suitable source is not immediately obvious; no fixed duration is promised.

SAFE STOP / RESUME: may be paused at any point before faculty confirms the data strategy; resuming requires only the faculty's prior answers and any already-authorized evidence already reviewed, none of which may be discarded or silently re-derived.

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

Requires faculty substantive review within Batch 2 (Data & Learning) per behavioral-skill-specification-governance.yml Subject C: faculty judgment on whether the two-axis data-classification model (DATA/SOURCE NATURE separate from ACCESS/USE/REDISTRIBUTION STATUS), the access-vs-redistribution distinction, and the no-dataset/no-data-dependent-assignment rule are correctly and safely expressed. Batch review alone is not terminal acceptance; terminal acceptance requires the single approval enumerating all 12 specifications.

## stop_conditions

Must stop and return control to faculty if: a candidate data source's access or redistribution status is unclear; a data-dependent activity has no adequate data support and no faculty-approved alternative has been selected; a restricted-use data question arises that this specification is not authorized to resolve on its own; or any action would exceed this specification's authorized_inputs_evidence, allowed_actions, or prohibited_actions boundaries.

## lifecycle_status

PROPOSED
