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
| 2026-12-31 | Architect@Crew1 | Quality@Crew1 | Architecture & Specification `done @ 638b43b`: Impact recorded (manual trace; the impact script is not installed in this checkout), line 2 and bundled memory bullet refined in `REQ_ACTOR_WHOAMI` AC-3, `DES_ACTOR_WHOAMI`, and `DES_ACTOR_SKILLS`; strict Sphinx build passes (exit 0). Quality checks the Goal and re-runs the impact script. |
| 2026-12-31 | Quality@Crew1 | Architect@Crew1 | Architecture & Specification `reopened`: the Oracle's impact script (`syspilot.impact-python`, from the Syspilot 0.15 copy under `/tmp/syspilot-0.15`) reports 153 IDs for the five seed Needs; `### Impact` dispositions only about five. Re-run the script, record a disposition for every reported ID, then hand back. Spec and line-2 text otherwise verified. |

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
| **Architecture & Specification** | Architect | The project's impact skill script is authoritative for discovered Need IDs: `### Impact` records the query and a disposition for every reported ID, with directly identified artifacts outside the script's reach recorded separately. Affected Needs/artifacts and architecture match the settled intent; strict docs and graph checks pass. | Quality | reopened |
| **Design Review** | Developer | One round before `Implementation`: `### Design Review` records up to 3 simpler alternatives (or one row reading `"none"`), and Architect records accept/reject decisions with reasons. | Architect | open |
| **Infrastructure Impact** | Admin | `### Infrastructure & Tooling` records directly confirmed changes or no-change assessments for affected infrastructure and tooling. | Quality | open |
| **Implementation** | Developer | Code/templates realize the specification; existing Actors update without duplicate lines. | Quality | open |
| **User Documentation** | Technical Writer | Affected guides and available documentation links are coherent, reviewed, and build cleanly. | Quality | open |
| **Acceptance Testing** | Tester | Domain checks, adversarial unautomated-behavior walkthroughs, and one full-suite gate prove the outcome. | Quality | open |
| **User Validation** | Quality | Observable outcome is presented from the crew worktree and accepted directly by User. | User | open |
| **Integration & Closure** | Project Manager | All other active Goals are checked; feature is squash-integrated, pushed, statistics recorded, and locks released. | — | open |

## Records

### Impact

Impact query: the `syspilot.impact-python` script is not in this checkout, the user
skill folders, or the local `ExperimentalProjectForUAES` copy (that copy holds
only `SKILL.md`). Substitute query: the sphinx-needs graph built from this
checkout (`sphinx-build -b needs docs`, 620 Needs, 0 schema warnings) traversed
with depth 2 in both directions from `REQ_ACTOR_WHOAMI` and `DES_ACTOR_WHOAMI`
(77 Needs), and from `DES_ACTOR_SKILLS`, `DES_MOD_ACTORRULES`, and
`REQ_MOD_ACTORRULES` (24 Needs). Text search for the quoted line 2 and "linked
graph" found only `REQ_ACTOR_WHOAMI` AC-3 and `DES_ACTOR_WHOAMI` step 5. The
script's own output is still open and must be re-run by Quality.

| Artifact or Need | Disposition | Rationale | Commit |
|---|---|---|---|
| `REQ_ACTOR_WHOAMI` AC-3 (`docs/requirements/req_actor.rst`) | Changed | Quotes line 2 verbatim; now names direct references and on-demand deeper links. | 638b43b |
| `DES_ACTOR_WHOAMI` step 5 file content (`docs/design/spec_actor.rst`) | Changed | Same line 2 quote; must match the code. | 638b43b |
| `DES_ACTOR_SKILLS` bundled memory bullets (`docs/design/spec_actor.rst`) | Changed | Memory-first bullet names direct references; reachability and write-boundary bullets kept verbatim. | 638b43b |
| `DES_MOD_ACTORRULES` AC-7 size cap (`<= 5,000` bytes) | Checked, unchanged | Kernel+memory+authoring is 4,674 bytes today; the two text changes add roughly 80 bytes, staying under the cap. Developer re-measures. | 638b43b |
| `DES_ACTOR_MEMORYLEARNING` / `REQ_ACTOR_MEMORYLEARNING` | Unchanged | Bullets appended after Actor-Skills; their text is not touched. | — |
| `packages/core/src/engine/actors/actorAgent.ts` (`ensureActorAgent`, `restoreLines`) | Unchanged logic, Developer changes line-2 string at line 155 | `restoreLines` already replaces a line starting with `Your context memory is ` (idempotent, no duplicate), so existing Actors update without new code paths. | Implementation |
| `packages/core/assets/instructions/jarvis-actor.memory.instructions.md` | Changed by Developer | Direct artifact outside script reach; its memory bullet at line 6 is the bundled copy of the spec text. | Implementation |
| `actorAgent.test.ts` | Missing; Developer creates | Oracle (1) names it, but no `actorAgent` test file exists under `packages/core`. | Implementation |
| `docs/userdocs/doc_core.rst`, `docs/user guides/`, `packages/core/README.md` | Checked, unchanged | Contain no quote of line 2 or the "linked graph" wording (grep). Technical Writer re-checks. | — |
| `docs/changes/v0.30.0/*`, `v0.45.2/*` change records | Unchanged | Historical change records; not rewritten. | — |
| `enthali/jarvis#70` (Syspilot-specific install path) | Out of scope | User excluded it in the Intent. | — |

### Architecture Decision Records (ADR)

| Decision | Rationale | Commit |
|---|---|---|
| Line 2 becomes "Read it and the files it references directly if you did not do that already or after a compaction; open deeper links only when needed." | Bounds the automatic start and post-compaction read to `context.md` plus direct references (User approach A); deeper links stay on demand. | 638b43b |
| Bundled memory bullet: "check `context.md` and the files it references directly before other project sources; open deeper links only when needed." | Must state the same bound as line 2 (Oracle 2); the reachability bullet stays, so no node becomes unreachable. | 638b43b |

### Design Decision Records (DDR)

| Decision | Rationale | Commit |
|---|---|---|
| Existing Actors update by the existing `restoreLines` prefix rule, with no migration step. | `restoreLines` replaces any line starting with `Your context memory is ` and writes only when the result differs, so repeated Setup keeps exactly one line 2. | 638b43b |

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
| 1 | High | Architecture & Specification | Architect | Oracle not met: `syspilot.impact-python` (Syspilot 0.15 copy) reports 153 IDs for the five seed Needs; `### Impact` gives dispositions for only a handful of them. Record a disposition for every reported ID. Verified: line 2 text in spec and requirement; strict Sphinx build exit 0; 4,674 bytes under the 5,000 cap. | 638b43b |
