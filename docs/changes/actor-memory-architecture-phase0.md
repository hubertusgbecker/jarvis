# Change Contract: actor-memory-architecture-phase0

**Status:** active<br>
**Definitions:** `docs/Jarvis Contracts/change.md`. Read it first; this Contract applies.<br>
**Contract owner:** Project Manager<br>
**Current responsibility:** Project Manager<br>
**Current blocker:** none<br>
**Created:** 2027-01-02<br>
**Assigned crew:** Crew1<br>
**Branch:** feature/actor-memory-architecture-phase0<br>
**Operation Mode:** autonomous (chosen by the User on 2027-01-02)<br>

## Handover log

| Date-Time | From Actor | To Actor | Note |
|---|---|---|---|
| 2027-01-02 | User | Project Manager | Assignment "Improve Persistent Actor Memory in Jarvis and Syspilot", `# Current Assignment`: execute Phase 0 only (architecture review and baseline; investigation and specification, no production code, no Git change, no Phase 1 without User approval). Jarvis side of the joint initiative; the Syspilot side runs under its own Contract through the Syspilot Project Manager. |
| 2027-01-02 | User | Project Manager | Review of the draft (8 points: separate baseline evidence from missing measurements and loading reliability from token cost; generic Jarvis tool independent of Syspilot policy; legacy `context.md` migration through the tool; atomicity and concurrency guarantees stated separately; smallest provenance record and bypass detection; Design Review may not override fixed User decisions; Git scope limited to documentation integration; no scope expansion). Operation Mode `autonomous`. The form also ticked "probes allowed" while point 1 asks for separate approval before additional experiments; the stricter reading applies: no runtime probe without separate User approval. The Intent was not released yet. |
| 2027-01-02 | Project Manager | User | Review points integrated into Intent, Oracle and the existing Goals (no new Goals or documents). Requests `Intent & Release`. |
| 2027-01-02 | User | Project Manager | `Intent & Release` approved at a77b82da (Operation Mode `autonomous`, documentation-only scope, no runtime probe without separate approval, Jarvis pull request only after the User accepts the result). Crew1 lock acquired; feature branch created from a77b82da. |
| 2027-01-02 | Project Manager | Architect@Crew1 | Architecture & Specification starts: `### Phase 0A Review`, `### Proposed Tool Contract`, baseline (evidence vs missing measurements). Read-only sources only. |

## Resources

| Resource | Held by | Status |
|---|---|---|
| Crew1 | Project Manager | held |
| `development` | Project Manager | not held |

## Intent

**Intent:** Improve persistent Actor memory is a joint Jarvis and Syspilot initiative. This Contract is its **Phase 0 on the Jarvis side only**: verify what Jarvis already provides, identify the gaps against the assignment (bounded single-file `context.md` memory, a mandatory native `jarvis_core_*` memory tool with read/add/replace/remove/apply_delta, stable entry ids, content-hash revisions, budget, ownership and path safety, atomic writes, provenance, instructions), and propose the smallest native implementation and tool contract. Investigation and specification only: no production code, no change to the Git layout, no Phase 1. Jarvis owns the runtime mechanism, Syspilot owns the memory policy: the proposed tool stays independent of Syspilot-specific memory types and workflows, and the smallest generic entry representation that still carries the agreed Syspilot format is identified without hardcoding Syspilot policy into Jarvis.<br>
Facts that differ from the assignment text are recorded, not silently adopted. Known at drafting: the Contract `actor-memory-read-on-start-and-compaction` is **closed**, its User Validation is `checked @ 8e153bb`, it was integrated into this repository's `development` as `13b2cf9`, and its upstream pull request enthali/jarvis#71 is open and not merged. Existing pilot evidence (local unpublished build, one fixture of two files, one model for the control): the refined wording and the old wording both reread 10/10 after `/compact`. That result neither shows equivalence nor that the refinement has no value; it is insufficient to measure a difference. The baseline therefore separates (a) existing evidence, (b) missing measurements, and it distinguishes memory-loading reliability from startup token consumption (different measurements, different evidence). If evidence is insufficient, the smallest additional runtime experiment is documented with expected cost and acceptance criteria; it is run only after separate User approval.<br>
**Oracle:** (1) `### Phase 0A Review` in Records covers every Phase 0A item of the assignment; each statement cites a source (`path:line`, commit, or existing log type) or is marked `unverified`; runtime capabilities (lifecycle hooks, loading confirmation, write protection) are classified `verified from source`, `verified by existing evidence`, or `unverified`; no runtime probe or experiment is run without separate User approval; (2) `### Proposed Tool Contract` gives operations, parameters, results, error codes, revision semantics, identity and path resolution, the smallest generic entry representation (Jarvis-generic, Syspilot policy out of Jarvis), and a native implementation proposal naming the existing Jarvis functions to reuse; it specifies how an Actor migrates an existing `context.md` through the mandatory tool (existing formats, seed and Role Card/Skill reference preservation, revision checks, invalid existing memory, recovery from a failed migration; no direct file editing, no automatic migration, each Actor migrates its own memory); it states separately which guarantees the MVP provides and which remain unsupported for atomic file replacement, revision checking, in-process concurrency, cross-process concurrency, external editor interference, and crash durability; it names the smallest operation record (Actor identity, operation, previous revision, resulting revision, timestamp) on existing logging infrastructure and lists which tool bypasses can and cannot be detected, with no audit database and no tamper-proof claim; (3) the baseline in `### Phase 0A Review` separates existing evidence from missing measurements and loading reliability from startup token consumption, and documents any additional experiment with cost and acceptance criteria as a proposal awaiting approval; (4) the four questions of the assignment are answered in `### Joint Recommendation`, agreed with Syspilot through its Project Manager, with open points marked and their decider named; (5) `git diff` against the base shows changes only under `docs/changes/` (no production code, no `.gitignore`, no Actor-memory repository configuration, layout, access, backup or retention change); the strict Sphinx build passes with 0 warnings; (6) the User decides whether to proceed with Phase 1; Phase 1 is not started by this Contract.

## Goals

| Goal | Owner | Oracle | Checked by | Status |
|---|---|---|---|---|
| **Intent & Release** | Project Manager | Intent, Oracle, mode, and feature branch are recorded; User releases the Contract. | User | checked @ a77b82da |
| **Architecture & Specification** | Architect | `### Phase 0A Review` and `### Proposed Tool Contract` meet Oracle (1) to (3), including the generic entry representation, legacy migration, the guarantee matrix (atomic replacement, revision check, in-process and cross-process concurrency, external editors, crash durability), provenance and bypass detection, and the separated baseline. Sources are read-only (repository, installed extension, existing logs). The Impact query and dispositions cover the Needs that describe Actor memory, the Actor agent line, and the `jarvis_core_*` tools; strict docs build passes. | Quality | open |
| **Design Review** | Developer | `### Design Review` records up to 3 simpler alternatives to the proposed native tool with what each drops, and Architect records accept/reject decisions with reasons. Alternatives must not silently override fixed User decisions; an alternative without mandatory memory-tool usage may be evaluated only as a comparison and needs a separate User decision before adoption. The smallest implementation that satisfies the agreed requirements is preferred. | Architect | open |
| **Infrastructure Impact** | Admin | `### Infrastructure & Tooling` documents the `actor-context` repository integration, the Actor folder mapping and recovery, and the single-process versus multi-process access question, from configuration and source only. Normal Git operations to manage and integrate this documentation-only Contract are permitted; changes to the Actor-memory repository configuration, layout, access rights, backup policy or retention policy are out of scope and none is proposed or made. | Quality | open |
| **Implementation** | Developer | n/a (Phase 0 produces no production code). | — | n/a (investigation and specification only) |
| **User Documentation** | Technical Writer | n/a (no user-facing documentation changes in Phase 0). | — | n/a (no product change) |
| **Acceptance Testing** | Tester | Walks through the review as an adversary: every claim has a source or an `unverified` mark; the failure scenarios of the assignment (section 18.2) are mapped to the proposed contract and to the guarantee matrix; the baseline records existing evidence and missing measurements separately without new runtime probes; any proposed experiment lists cost and acceptance criteria and is marked as awaiting User approval; `git diff` contains only allowed files. | Quality | open |
| **Joint Agreement (Phase 0C)** | Project Manager | `### Joint Recommendation` answers the four questions and records the Syspilot review result and its agreed or open points, exchanged through the Syspilot Project Manager (its Contract owns its side). | User | open |
| **User Validation** | Quality | The User reads the joint recommendation and decides: proceed with the proposed MVP, reduce or revise it, or stop. | User | open |
| **Integration & Closure** | Project Manager | All other active Goals are checked; the documentation change is squash-integrated, pushed, statistics recorded, and locks released; the upstream pull request contains only the Contract and is opened only with User approval. | — | open |

## Records

### Impact

Impact query: to be recorded by Architect (seeds: the Needs about Actor memory and `jarvis_core_*` tools, direction both, depth 2).

| Artifact or Need | Disposition | Rationale | Commit |
|---|---|---|---|

### Phase 0A Review

(Architect. One row per Phase 0A item of the assignment: item, finding, source, status `verified` / `unverified`.)

| Item | Finding | Source | Status |
|---|---|---|---|

### Proposed Tool Contract

(Architect.)

### Architecture Decision Records (ADR)

| Decision | Rationale | Commit |
|---|---|---|

### Design Decision Records (DDR)

| Decision | Rationale | Commit |
|---|---|---|

### Design Review

| Alternative | What it drops | Accept/Reject | Reason | Commit |
|---|---|---|---|---|

### Infrastructure & Tooling

### Joint Recommendation

(Project Manager, after the Syspilot Phase 0B result.)

1. What functionality already exists?
2. What is the smallest implementation that closes the identified gaps?
3. Which technical capabilities or assumptions remain unverified?
4. How will we determine whether the implementation improves Actor performance?

### Verification

| Owner | Command, walkthrough, or review | Outcome | Commit |
|---|---|---|---|

### Findings & Final Approval

| Round | Severity | Goal | Owner | Finding or approval | Commit |
|---|---|---|---|---|---|
