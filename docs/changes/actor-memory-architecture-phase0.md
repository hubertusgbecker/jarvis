# Change Contract: actor-memory-architecture-phase0

**Status:** active<br>
**Definitions:** `docs/Jarvis Contracts/change.md`. Read it first; this Contract applies.<br>
**Contract owner:** Project Manager<br>
**Current responsibility:** Project Manager<br>
**Current blocker:** User release of `Intent & Release` (Operation Mode and scope below)<br>
**Created:** 2027-01-02<br>
**Assigned crew:** Crew1<br>
**Branch:** feature/actor-memory-architecture-phase0<br>
**Operation Mode:** user-guided (proposed; the User agrees one mode before start)<br>

## Handover log

| Date-Time | From Actor | To Actor | Note |
|---|---|---|---|
| 2027-01-02 | User | Project Manager | Assignment "Improve Persistent Actor Memory in Jarvis and Syspilot", `# Current Assignment`: execute Phase 0 only (architecture review and baseline; investigation and specification, no production code, no Git change, no Phase 1 without User approval). Jarvis side of the joint initiative; the Syspilot side runs under its own Contract through the Syspilot Project Manager. |

## Resources

| Resource | Held by | Status |
|---|---|---|
| Crew1 | Project Manager | not held (acquired after release) |
| `development` | Project Manager | not held |

## Intent

**Intent:** Improve persistent Actor memory is a joint Jarvis and Syspilot initiative. This Contract is its **Phase 0 on the Jarvis side only**: verify what Jarvis already provides, identify the gaps against the assignment (bounded single-file `context.md` memory, a mandatory native `jarvis_core_*` memory tool with read/add/replace/remove/apply_delta, stable entry ids, content-hash revisions, budget, ownership and path safety, atomic writes, provenance, instructions), and propose the smallest native implementation and tool contract. Investigation and specification only: no production code, no change to the Git layout, no Phase 1.<br>
Facts that differ from the assignment text are recorded, not silently adopted. Known at drafting: the Contract `actor-memory-read-on-start-and-compaction` is **closed**, its User Validation is `checked @ 8e153bb`, it was integrated into this repository's `development` as `13b2cf9`, and its upstream pull request enthali/jarvis#71 is open and not merged; preliminary local pilot evidence shows the refined loading wording was **not** shown to improve rereads versus the old wording (control 10/10 vs treatment 10/10).<br>
**Oracle:** (1) `### Phase 0A Review` in Records covers every Phase 0A item of the assignment; each statement cites a source (`path:line`, commit, or existing log type) or is marked `unverified`; runtime capabilities (lifecycle hooks, loading confirmation, write protection) are classified `verified from source`, `verified by existing evidence`, or `unverified`; no new runtime probe is run without a separate User authorization; (2) a proposed tool contract (operations, parameters, results, error codes, revision semantics, identity and path resolution) and a native implementation proposal that names the existing Jarvis functions to reuse; (3) the four questions of the assignment are answered in `### Joint Recommendation`, agreed with Syspilot through its Project Manager, with open points marked and their decider named; (4) `git diff` against the base shows changes only under `docs/changes/` (no production code, no `.gitignore`, no Git layout change); the strict Sphinx build passes with 0 warnings; (5) the User decides whether to proceed with Phase 1; Phase 1 is not started by this Contract.

## Goals

| Goal | Owner | Oracle | Checked by | Status |
|---|---|---|---|---|
| **Intent & Release** | Project Manager | Intent, Oracle, mode, and feature branch are recorded; User releases the Contract. | User | open |
| **Architecture & Specification** | Architect | `### Phase 0A Review` and `### Proposed Tool Contract` meet Oracle (1) and (2). Sources are read-only (repository, installed extension, existing logs). The Impact query and dispositions cover the Needs that describe Actor memory, the Actor agent line, and the `jarvis_core_*` tools; strict docs build passes. | Quality | open |
| **Design Review** | Developer | `### Design Review` records up to 3 simpler alternatives to the proposed native tool (for example instructions plus lint only, or reusing the existing file tools) with what each drops, and Architect records accept/reject decisions with reasons. | Architect | open |
| **Infrastructure Impact** | Admin | `### Infrastructure & Tooling` documents the `actor-context` repository integration, the Actor folder mapping and recovery, and the single-process versus multi-process access question, from configuration and source only; no Git layout change is proposed or made. | Quality | open |
| **Implementation** | Developer | n/a (Phase 0 produces no production code). | — | n/a (investigation and specification only) |
| **User Documentation** | Technical Writer | n/a (no user-facing documentation changes in Phase 0). | — | n/a (no product change) |
| **Acceptance Testing** | Tester | Walks through the review as an adversary: every claim has a source or an `unverified` mark; the proposed error scenarios of the assignment (section 18.2) are mapped to the proposed contract; the baseline (existing behavior, existing evidence) is recorded without new runtime probes; `git diff` contains only allowed files. | Quality | open |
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
