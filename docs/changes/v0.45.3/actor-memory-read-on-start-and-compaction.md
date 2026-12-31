# Change Contract: actor-memory-read-on-start-and-compaction

**Status:** active<br>
**Definitions:** `docs/Jarvis Contracts/change.md`. Read it first; this Contract applies.<br>
**Contract owner:** Project Manager<br>
**Current responsibility:** Architect@Crew1<br>
**Current blocker:** none<br>
**Created:** 2026-12-31<br>
**Assigned crew:** Crew1<br>
**Branch:** feature/actor-memory-read-on-start-and-compaction<br>
**Operation Mode:** autonomous<br>

## Handover log

| Date-Time | From Actor | To Actor | Note |
|---|---|---|---|
| 2026-12-31 | Project Manager | User | Contract drafted from the Syspilot request (`docs/changes/memory-read-channel-levers.md` in the Syspilot repository at `1d3afb2`, owned by Quality@Crew1). User chose approach A (generic refinement of managed line 2 plus aligned bundled memory instruction, direct references only). Release requested at `Intent & Release`. |
| 2026-12-31 | User | Project Manager | Intent & Release approved at `bb1dc6b` with Operation Mode `autonomous`. Crew1 lock acquired; feature branch created from `bb1dc6b` in Crew1. |
| 2026-12-31 | Project Manager | Architect@Crew1 | Architecture & Specification starts. Scope: direct references only, line 2 wording, aligned workspace memory instruction, idempotent update of existing Actors. |

## Resources

| Resource | Held by | Status |
|---|---|---|
| Crew1 | Project Manager | held |
| `development` | Project Manager | not held (acquired only for integration and push) |

## Intent

**Intent:** Core's managed Actor agent-body line 2 says the Actor reads its
memory file "and the files it links", and the bundled workspace memory
instruction says "its linked graph". At start and after `/compact`, an Actor
should instead read `context.md` first and then only the files that
`context.md` references directly, opening deeper links on demand. This keeps
the automatic read bounded and predictable for the Syspilot memory-read
channel. Existing Actors must receive the new text without duplicate lines,
and an Actor must re-read changed file contents after a manual compaction.
Reason: Syspilot's Change requires a bounded startup and post-compaction read
(`docs/changes/memory-read-channel-levers.md` in the Syspilot repository);
the current wording is ambiguous about link depth and conflicts with it. The
general question of an Actor-specific install path for versioned instructions
(enthali/jarvis#70) stays out of this Change.<br>
**Oracle:** (1) `actorAgent.test.ts` proves that a newly created Actor and an
existing Actor both carry the refined line 2 exactly once, that repeated Setup
is idempotent, and that the Actor's learned memory content is untouched; (2) the
bundled `jarvis-actor.memory.instructions.md` states the same direct-reference
bound as line 2; (3) the specification and requirement texts that quote line 2
match the code; (4) a strict Sphinx docs build passes with 0 warnings; (5) the
User validates in a running workspace that an Actor, after a manual `/compact`,
re-reads a context file changed since the last read and shows the updated
content. The Syspilot pilot thresholds (startup 18/20, freshness 9/10 per
model) are measured by the Syspilot Tester and are not part of this Oracle.

## Goals

| Goal | Owner | Oracle | Checked by | Status |
|---|---|---|---|---|
| **Intent & Release** | Project Manager | Intent, Oracle, mode, and feature branch are recorded; User releases the Contract. | User | checked @ bb1dc6b |
| **Architecture & Specification** | Architect | The project's impact skill script is authoritative for discovered Need IDs: `### Impact` records the query and a disposition for every reported ID, with directly identified artifacts outside the script's reach recorded separately. Affected Needs/artifacts and architecture match the settled intent; strict docs and graph checks pass. | Quality | open |
| **Design Review** | Developer | One round before `Implementation`: `### Design Review` records up to 3 simpler alternatives (or one row reading `"none"`), and Architect records accept/reject decisions with reasons. | Architect | open |
| **Infrastructure Impact** | Admin | `### Infrastructure & Tooling` records directly confirmed changes or no-change assessments for affected infrastructure and tooling. | Quality | open |
| **Implementation** | Developer | Code/templates realize the specification; existing Actors update without duplicate lines. | Quality | open |
| **User Documentation** | Technical Writer | Affected guides and available documentation links are coherent, reviewed, and build cleanly. | Quality | open |
| **Acceptance Testing** | Tester | Domain checks, adversarial unautomated-behavior walkthroughs, and one full-suite gate prove the outcome. | Quality | open |
| **User Validation** | Quality | Observable outcome is presented from the crew worktree and accepted directly by User. | User | open |
| **Integration & Closure** | Project Manager | All other active Goals are checked; feature is squash-integrated, pushed, statistics recorded, and locks released. | — | open |

## Records

### Impact

Impact query: to be recorded by Architect (start: `actorAgent.ts` restore and
create lines; direction: both; depth: 2)

| Artifact or Need | Disposition | Rationale | Commit |
|---|---|---|---|

### Architecture Decision Records (ADR)

| Decision | Rationale | Commit |
|---|---|---|

### Design Decision Records (DDR)

| Decision | Rationale | Commit |
|---|---|---|

### Design Review

| Suggestion | Drops | Architect decision | Reason | Commit |
|---|---|---|---|---|

### Infrastructure & Tooling

| Surface | Change or assessment | Rationale | Commit |
|---|---|---|---|

### Verification

| Owner | Command, walkthrough, or review | Outcome | Commit |
|---|---|---|---|

### Findings & Final Approval

| Round | Severity | Goal | Owner | Finding or approval | Commit |
|---|---|---|---|---|---|
