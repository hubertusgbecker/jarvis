# Tool Development Admin Setup

**Status:** closed<br>
**Definitions:** inline below<br>
**Current responsibility:** Project Manager<br>
**Current blocker:** none<br>
**Target project root:** /Users/HUB6ST6/Projects/GitHub/hubertusgbecker/jarvis<br>
**Flight profile:** `tool-dev`<br>

## Definitions

- **Source:** Bootstrap's `.syspilot/bootstrap.md` contains the Setup Decision
  Records. This Contract is the committed `.syspilot/setup-admin-contract.md`
  copied from the selected profile's `entry`.
  Core license assets come from the pinned Core commit. The profile's
  `profile.toml` defines its Card, entry and installable Contracts. Detailed
  installation and preservation requirements are in
  `docs/syspilot/core/lifecycle/setup.rst` in the pinned Core source.
- **Status:** `open` is pending, `done @ <sha>` cites the Owner's evidence
  commit, `checked @ <sha>` records the named checker's acceptance, `reopened`
  records a finding, and `n/a` requires a reason. The Contract is `active`,
  `blocked` with a concrete blocker, or `closed` after Project Manager's ACK.
  Preserve the Setup branch and existing project files for recovery.
- **Plan:** Inspect the target, configured Actor folder, session tools, local
  and remote branches, occupied and ignored destinations, and the clean-tree
  state. Missing required file, terminal, Actor or messaging tools are explicit
  blockers with enablement guidance. Run pre-write `git check-ignore` for
  `.github/instructions/`, `.syspilot/LICENSE` and conditional
  `.syspilot/NOTICE`. An audited,
  platform-appropriate script uses the same operations for `--dry-run` and
  execution; the dry run reports all creates, retains, collisions, approved
  integrations, verification and blockers before confirmation.
- **Plan defaults:** Propose the project folder name, existing release trunk
  and `development` integration branch, or `main` and `development` for a new
  repository. Single-branch mode is an explicit User choice. Inspect each
  remote: use a local integration branch, track an agreeing remote-only
  branch, or create it from the release branch only when absent. Conflicting
  remotes or unresolved collisions block. Default to every Contract in
  `profile.toml`; `contract-documents.md` and `change.md` are mandatory.
  Preserve existing coding guidelines or propose
  `scaffold/coding-guidelines.md`. Record project name, branches, Contracts,
  guidelines, toolchain, collisions, additive integrations and authorization
  for execution, commit, merge, Crew1 sync and handoff in one plan. Commit
  the plan for the User's single confirmation (`checked @ <plan-sha>`).
  Material changes require approval of the revised committed plan.
- **Tools and documentation:** The plan identifies Python 3.13+, `uv` and
  Sphinx-Needs 7.0.0+ (for installing the shipped modern `fields`/`links`
  ontology), their paths and versions, and any installation method
  and destination. Reuse suitable environments; authorize additions before
  installation and verify them in a fresh process. Preserve an existing
  ontology and documentation environment independently; otherwise install the
  profile ontology and neutral documentation scaffold. Use a literal
  `needs_from_toml` binding only with a supported version, and approve existing
  documentation integrations additively. Provision or reuse the Crew1
  environment from a reproducible source without changing a preserved main
  environment; record its executable and version before verification.
- **Installation:** Install the approved profile role cards, Contracts and
  generated registries in project-named folders, coding guidelines, instructions
  in `.github/instructions/`, all profile skills in
  `<jarvis-actors-folder>/skills/`, and ignored `.syspilot/stats/`. No profile
  skills go in `.github/skills/`. Substitute confirmed branch placeholders only
  in `change.md` and `release.md`; keep `model-considerations.md` unchanged.
  Retain identical files; differing release-owned license assets block and other
  differing destinations require approved integration. Ignored required outputs
  block without an approved policy change. Preserve both Setup records outside
  the installed Contracts.
- **Baseline:** `.syspilot/project.toml` records `schema_version = 1`,
  `source_repo`, `source_tag`,
  `source_commit`, `flight_profile = "tool-dev"`, `project_name`,
  `release_branch`, `integration_branch`, `installed_contracts` and
  `baseline_status`. Copy the pinned `LICENSE` and conditional `NOTICE` to
  `.syspilot/`, preserving root license files. The baseline stays `preparing`
  until Continuation, the User-checked Setup Plan, Project Installation and
  Actors, Crew & Resources are complete and verification evidence is satisfied.
  Verification & Baseline sets it to `verified`; a later integration failure
  blocks handoff without reverting it.
- **Actors and resources:** Create or retain root Admin and Project Manager,
  `Research@Lab` in `<repo>.worktrees/Lab` (no `Lab` mutex or docs env), plus
  Architect, Admin, Developer, Technical Writer, Tester and Quality in the
  `Crew1` worktree. Created Actor summaries are the profile seeds rendered as
  single lines (`../skills` for root, `../../skills` for crew). Replace a newly
  created Admin's temporary context with its seed; a pre-existing Admin
  self-checks its role-card reference. Inspect other pre-existing memory
  read-only and request consent before onboarding an Actor with missing
  references. Verify each Actor's enclosing worktree and ignore state; add
  `.github/agents/` to the target `.gitignore` unless tracked. Declare
  compatible `Crew1`, release and integration branch, and `release-slot`
  resources without acquiring them; the `Crew1` description must name its
  worktree path and state that Project Manager holds the lock for the full
  Contract and that `Crew1` members never acquire `Crew1` (for example,
  `"Crew1 worktree (<worktree path>) and its execution crew; held by Project
  Manager for the full Contract to exclude external Actors — Crew1 members
  never acquire Crew1"`). Reuse an existing `Crew1` resource only when its
  description states all three elements; otherwise stop with a concrete blocker
  naming the missing element(s) without editing or recreating a held resource
  or completing Setup with a nonconforming description. Verify registered Actor addresses and the
  `Lab` and `Crew1` worktrees separately. Stage 2 checks deferred tools (e.g.
  via tool search) before blocking on any missing Jarvis tool, and creates
  Actors through `jarvis_core_createActor` (legacy alias: `jarvis_createActor`)
  without an `initialMessage` or explicitly opening chats. Disclose and leave
  `jarvis.actors.openSessionOnCreate` unchanged; a chat opened by Jarvis under
  the effective setting does not block Setup. Do not edit other Actors' memory
  or model settings. Root Actor manual creation (`ACTORS +`) may be offered
  only for root Admin and Project Manager when the tool is missing, with
  name-by-name User confirmation; missing `jarvis_core_createActor` after the
  deferred-tool check blocks continuation for `Research@Lab` and `Crew1`.
- **Verification and integration:** Verify source integrity, declared output
  inventory, installed structure, Actor registration and project preservation.
  The allowed changes are the two Setup records, recorded Bootstrap Jarvis
  side effects, declared outputs and approved integrations. Record the strict
  documentation warning count; it must be zero. After Verification & Baseline
  is done and the record agrees with the baseline, commit and merge into the
  confirmed integration branch, leaving a distinct release branch untouched.
  Verify committed license assets, sync Crew1 to the integrated detached commit
  and run the target strict build there with zero warnings.
- **Handoff:** Record the integrated state, Crew1 sync evidence and handoff
  summary in a pre-transfer commit. Mark Handoff Readiness `done @ <sha>`
  using that evidence commit, set `Current responsibility` to Project Manager
  and append the Handover log in one commit on the integration branch. Send
  `Installation complete, welcome to this project`
  with profile, branches, installed Contracts, selected ontology and path,
  and a request for Project Manager to review ontology fit. If
  `model-considerations.md` is installed, include one optional note suggesting
  a refresh after the first Change with own statistics, or when model drift or
  offering changes occur. On send failure,
  preserve the transfer commit and provide the User the manual chat, record
  path and refresh route. Report sent/awaiting until Project Manager refreshes
  context, verifies the transfer and readiness, records `checked @ <sha>` in
  its ACK commit and closes the Contract.

## Handover log

| Date-Time | From Actor | To Actor | Note |
|---|---|---|---|
| 2026-12-31 16:24 | Admin | Project Manager | Setup installed, verified and integrated into `development`; Crew1 synced; Handoff Readiness `done @ bf523b3` awaits your check |
| 2026-12-31 16:30 | Project Manager | Admin | ACK: Handoff Readiness `checked @ 750e340`; verified Crew1 at `5ccf7e1`, `development` integrated locally (0 behind, 54 ahead of `origin/development`), ontology and `needs_from_toml` binding present. Setup closed; open points transferred to Project Manager, push of `development` awaits User decision |

## Intent

**Intent:** Install the selected Tool Development profile and transfer the verified project and Crew1 to Project Manager.<br>
**Oracle:** Installed profile artifacts, Actors, Crew1, and verified baseline are committed and handed off to Project Manager.

## Goals

| Goal | Owner | Oracle | Checked by | Status |
|---|---|---|---|---|
| **Continuation** | Admin | Admin's context and role are refreshed; the Bootstrap handover, Setup Decision Records and this record agree; acknowledgement is committed before other target writes. | — | done @ 8ca0fd8 |
| **Setup Plan** | Admin | Preflight, execution-path dry run, dispositions and authorization scope are recorded in a reviewable consolidated plan. | User | checked @ 295da26 |
| **Project Installation** | Admin | The approved profile inventory is installed and matches the plan and pinned sources. | — | done @ e8f1441 |
| **Actors, Crew & Resources** | Admin | The declared Actors, Crew1 and resources are established; seeds, existing memory and ignore boundaries are verified. | — | done @ 6de1117 |
| **Verification & Baseline** | Admin | Integrity, inventory, preservation and the zero-warning documentation build pass; the verified baseline agrees with this record. | — | done @ 6de1117 |
| **Integration & Crew1 Sync** | Admin | The approved outputs are integrated, committed license assets verified, and Crew1 synced with a zero-warning build. | — | done @ bf523b3 |
| **Handoff Readiness** | Admin | Verified Setup is integrated, Crew1 is synchronized, and the handoff summary is recorded. | Project Manager | done @ bf523b3, checked @ 750e340 |

## Records

### Continuation acknowledgement

Admin refreshed its context and role card and verified the single Initiator-to-Admin handover at `845021416478b6a28524c69e087b48ae2617965e`. The active Setup branch and records match; `v0.15.0` resolves through annotated tag `d99133111deef9c54979e249b1c0f14ba13ad526` to Core commit `805f89e4533a1d0b8b5e8eb96b19c40e4116752e`. The `tool-dev` manifest names `setup-admin.md` as its entry, and the committed Contract matches that entry except for the populated target path.

The tracked tree was clean; untracked `.jarvis/actors/Admin/actor.yaml` and `context.md` are Bootstrap's newly created Admin. The earlier acknowledgement at `8ca0fd8` incorrectly claimed deferred-tool discovery and Actor creation were unavailable: subsequent deferred-tool search exposed `jarvis_core_createActor`. No project installation has been authorized or performed.

### Setup Plan

Preflight in progress, not yet a complete plan or execution-path dry run. The existing baseline selects `main` and `development`; only `origin/development` exists locally as a remote-tracking branch. On 2026-12-31, remote `main` was `98c82a0b8c01de3ff19e019d31fd945e8a82b057` and remote `development` was `7d91da95f376876374d7ff7cc580508bbdce26dc`; their merge base with Setup is `00b3ca2348919d15ddb2e431ed280525e69d637f`. `git merge-tree --write-tree HEAD origin/development` reported modify/delete conflicts for `.github/agents/syspilot.cm.agent.md` and `.vscode/settings.json`, and content conflicts for `.mcp.json` and `package-lock.json`. The merge was not performed. Branch reconciliation requires User direction; the release branch remains untouched.

The development tree differs from the merge base only in those four files. Its lockfile changes versions from 0.29.0 to 0.30.0, while Setup's manifest and lockfile are 0.45.2; its agent change modifies a file removed on main in `346db00`, and its VS Code setting enables `.github/hooks`, absent from both trees, while main removed the settings file in `eca06ef`. Development adds `overridesBuiltInTool: true` to four MCP servers; main later removed the Syspilot server in `0091157`. On 2026-12-31 the User agreed to include this proposed reconciliation in the final Setup plan: retain main's agent and settings deletions and 0.45.2 lockfile, and retain main's three MCP servers while carrying over their `overridesBuiltInTool` flags. Preserve development history by merging rather than replacing its branch; do not restore the removed Syspilot server. Recheck the remote tips, merge conflicts and the resolved configuration before integration. This preliminary agreement does not authorize installation or merging.

The pinned `LICENSE` matches `.syspilot/LICENSE`; the pinned source contains no root `NOTICE`. `.github/instructions/syspilot.contract-handling.instructions.md` is ignored by the existing `.gitignore`, requiring an approved policy change. Three role cards and all six selected Contracts differ from the existing destinations; differing `change.md` and `release.md` may include branch substitutions, so these are preliminary comparisons requiring a full disposition audit. Existing ontology and documentation configuration must be preserved. Python 3.13.14 and `uv` 0.13.7 are available; a suitable Sphinx-Needs environment remains to be established. No installation or policy change is authorized by this preliminary record.

Comparison against pinned v0.14.0 shows the existing role-card differences are project customizations. Real-file three-way merges retain all eight role cards without conflicts and merge `contract-documents.md` cleanly; five other Contract files conflict where v0.15.0 removes `Contract owner` adjacent to project-specific Definitions paths. `release.md` also conflicts where v0.15.0 introduces a squash-merge release commit, different publication authorization, and post-tag evidence flow, while Jarvis has project-specific notes, workflows and remediation rules. These are process decisions, not a safe mechanical overwrite. `model-considerations.md` also has a project-specific Definitions path while this Setup requires that Contract to remain unchanged; its exact disposition must be reconciled in the plan.

On 2026-12-31 the User requested a proposed integration of the v0.15.0 Release Contract with the Jarvis-specific rules. A temporary draft combines the upstream squash-merge and authorization sequence with the existing tag forms, public notes, preflight commands and workflow evidence. It proposes retries on the same tag only for transient partial Marketplace failures, with a new version when remediation requires a change; this interpretation is pending review. The draft is not installed or approved, and the complete dry run and Setup Plan are still outstanding.

On 2026-12-31 the User selected all six profile Contracts for the plan. This selection does not authorize installation.

#### Consolidated plan (for the User's single confirmation)

**Tools (read-only checks, 2026-12-31).** Python 3.13.14 at `/Users/HUB6ST6/.local/share/uv/python/cpython-3.13-macos-aarch64-none/bin/python3.13`; `uv` 0.13.7 at `/opt/homebrew/bin/uv`; no Sphinx-Needs installed anywhere. The default `python3` is 3.9.6 and is not used. Computer Use was not needed: `jarvis.actors.openSessionOnCreate` is not set in the User settings file, so the package default `true` applies; Setup leaves it unchanged, and a chat that Jarvis opens under it does not block Setup.

**Installation script.** `install_tool_dev.py` (session files, sha256 `f830edd823820450479004f072d78a18d4291907d5bfb3f11550d8c86f6ec704`) builds one operation list used by both `--dry-run` and execution and verifies every destination against its source afterwards. Dry run: 9 retained identical, 11 updated, 16 created, no blockers. Sources are the pinned Core commit `805f89e4533a1d0b8b5e8eb96b19c40e4116752e` and a reviewed staging directory of three-way merges (base v0.14.0, existing project files, v0.15.0).

**Dispositions.**

| Destination | Disposition |
|---|---|
| 8 role cards in `docs/Jarvis Actors/` | Retain. v0.15.0 role cards equal v0.14.0, so the project's customizations of Project Manager, Quality and Technical Writer stay; the other five are identical to the source. |
| `docs/Jarvis Actors/index.md`, `docs/Jarvis Contracts/index.md` | Project-owned registries; update only the Syspilot version reference (the Actors roster with three crews is kept). |
| `contract-documents.md`, `change.md`, `update.md`, `process-change.md` | Three-way merge: v0.15.0 changes applied (removed `Contract owner` line, new goal wording, direct handoff to `Checked by`), Jarvis branches (`development`), Definitions paths and the `User Validation` n/a retained. |
| `release.md` | Integrated per the User's direction: v0.15.0 squash-merge release commit, authorization and post-tag evidence flow with Jarvis tag forms (`v{version}` / `v{version}-pre`), public notes, workflow evidence, preflight commands and `main` / `development`. Own call, to be checked by Quality in the first Release: same-tag retry only for a transient partial Marketplace failure, a new version when remediation needs a change. |
| `model-considerations.md` | Per the User: the unchanged v0.15.0 source. Own call: the placeholder `docs/<Project name> Contracts/` is resolved to `docs/Jarvis Contracts/` so that the reference resolves; no other change. |
| `.github/instructions/contract-handling.instructions.md` | Existing project-owned file (tracked by the existing `.gitignore` exception) updated by merge: v0.15.0 handoff and ACK rules plus the project's contract-scoped memory rule. No second instruction file is added. |
| `docs/coding-guidelines.md`, `docs/conf.py`, `docs/requirements.txt`, `docs/Jarvis Ontology/`, `.syspilot/LICENSE` | Preserved unchanged (`.syspilot/LICENSE` equals the pinned `LICENSE`; the pinned source has no `NOTICE`). |
| `.syspilot/project.toml` | Source tag and commit updated to v0.15.0; `baseline_status = "preparing"` until Verification & Baseline. |
| `.jarvis/actors/skills/` | 16 files of the 11 profile skills created; no profile skill goes into `.github/skills/`. |
| `.gitignore` | Additive entry `.jarvis/actors/` (Actor folder and shared skills are not versioned, per Setup). `.github/agents/*` and `.syspilot/stats/` are already ignored. |

**Branches.** Integration branch `development`, release branch `main` (untouched). Create local `development` from `origin/development` (`7d91da9`), merge the Setup branch into it with history preserved, and resolve as agreed on 2026-12-31: delete `.github/agents/syspilot.cm.agent.md` and `.vscode/settings.json`, keep the 0.45.2 `package-lock.json`, keep main's three MCP servers in `.mcp.json` with `overridesBuiltInTool: true`. No push to any remote is part of this plan.

**Environment and Crew1.** Create `Research@Lab` in `jarvis.worktrees/Lab` (no `Lab` resource, no documentation environment) and Architect, Admin, Developer, Technical Writer, Tester and Quality in `jarvis.worktrees/Crew1`; create root Project Manager; replace this Admin's temporary `context.md` with its rendered seed. Provision `jarvis.worktrees/Crew1/.venv` with `uv venv --python 3.13` and `uv pip install -r docs/requirements.txt` from PyPI (Sphinx-Needs is not installed; this download needs the User's authorization); the main checkout gets no environment. Verify the strict documentation build `python -m sphinx -b html docs docs/_build/html -W --keep-going` (the project's `docs.yml` command) with zero warnings, and re-run it in Crew1 after advancing its detached HEAD to the integrated `development` commit. Existing warnings or a dependency failure block with the output recorded.

**Resources.** Declare `Crew1` (description names `jarvis.worktrees/Crew1`, that Project Manager holds the lock for the full Contract, and that Crew1 members never acquire `Crew1`), `development`, `main` and `release-slot`; none is acquired.

**Authorization requested.** Execution of the script and the `.gitignore` policy addition; the environment provisioning above; Actor, worktree and resource creation; commits on the Setup branch and `development`; the merge into local `development`; the Crew1 sync; and the handoff to Project Manager. Not requested: pushes, changes to `main`, other Actors' memory or models.

### Project Installation

Executed `install_tool_dev.py` (sha256 `f830edd823820450479004f072d78a18d4291907d5bfb3f11550d8c86f6ec704`) after the User's check of the plan at `295da26`: 9 retained identical, 11 updated, 16 created, no blockers; post-run verification confirmed all 36 destinations match their sources. Committed outputs are in `e8f1441`; the 16 skill files (11 skills) under `.jarvis/actors/skills/` are ignored by the added `.gitignore` entry, as planned. Correction to the plan record: the profile ships 11 skills, not 12. `.syspilot/LICENSE` and `.github/instructions/contract-handling.instructions.md` are not ignored; `.github/agents/*`, `.jarvis/actors/` and `.syspilot/stats/` are. `.syspilot/project.toml` records v0.15.0 with `baseline_status = "preparing"`.

### Actors, Crew & Resources

Created through `jarvis_core_createActor` without `initialMessage` or any explicit chat-open action; `jarvis.actors.openSessionOnCreate` is unchanged (not set in the User settings, package default `true`). Root: `Project Manager` (`.jarvis/actors/Project Manager`); `Research@Lab` (`.jarvis/actors/Lab/Research`, worktree `jarvis.worktrees/Lab`); in `jarvis.worktrees/Crew1`: `Architect@Crew1`, `Admin@Crew1`, `Developer@Crew1`, `Technical Writer@Crew1`, `Tester@Crew1`, `Quality@Crew1`. Root `Admin` was created by Bootstrap; its `context.md` is replaced by its rendered seed. Summaries are the pinned seeds with `docs/Jarvis Actors/<Role>.md`, `docs/Jarvis Contracts/index.md` and `docs/coding-guidelines.md` substituted and skill links `../skills` (root) or `../../skills` (crew); `jarvis_listActors` lists all nine Actors. No model lines were set and no other Actor's memory was touched.

`git worktree list --porcelain` registers the main checkout, `jarvis.worktrees/Crew1` and `jarvis.worktrees/Lab`, both detached. Every Actor directory's enclosing toplevel is the main checkout, and `git check-ignore` confirms `.jarvis/actors/` ignores them; `.github/agents/*` is already ignored. Evidence limit: registration shows that Jarvis and Git know the Actors and worktrees, not that any Actor session has started.

Correction after integration (2026-12-31 16:24): switching the main checkout to `development` overwrote the ignored `.jarvis/actors/Project Manager/` files with the legacy tracked files of that branch, and the merge then deleted them because `main` had already removed them. Only `Project Manager` was affected; the other eight Actors had no tracked counterpart. Admin re-created it with the identical rendered summary and `jarvis_listActors` again lists all nine Actors. The first creation's chat session no longer resolves in VS Code (`Unable to resolve resource agent-host-ahp-session:/473530b9-ffc8-4ec0-919b-78d55e032e5a`), so the User opens a new chat for it. Lesson for Setup: create Actors after the integration switch or integrate in a separate worktree, because a branch that tracks files below the ignored Actor folder overwrites them without warning. Handoff Readiness evidence `bf523b3` is unaffected: the integrated state and Crew1 sync did not change; this record is added before the handoff message was delivered.

Resources declared and not acquired: `Crew1` (description names `/Users/HUB6ST6/Projects/GitHub/hubertusgbecker/jarvis.worktrees/Crew1`, that Project Manager holds the lock for the full Contract, and that Crew1 members never acquire `Crew1`), `development`, `main`, `release-slot`; none existed before.

Environment: `jarvis.worktrees/Crew1/.venv` created with `uv venv --python /Users/HUB6ST6/.local/share/uv/python/cpython-3.13-macos-aarch64-none/bin/python3.13` and `uv pip install -r docs/requirements.txt` (PyPI, as authorized). A fresh process reports `/Users/HUB6ST6/Projects/GitHub/hubertusgbecker/jarvis.worktrees/Crew1/.venv/bin/python` 3.13.14, Sphinx 9.2.0, Sphinx-Needs 9.4.0. The main checkout has no new environment.

### Verification & Baseline

- Source integrity: tag `v0.15.0` resolves through annotated tag `d99133111deef9c54979e249b1c0f14ba13ad526` to `805f89e4533a1d0b8b5e8eb96b19c40e4116752e`; pinned `LICENSE` equals the committed `.syspilot/LICENSE`.
- Inventory: `install_tool_dev.py` verified 36 of 36 destinations against their sources; `git diff --name-status main..HEAD` shows only the two Setup records, the declared `.gitignore`, `.syspilot/project.toml`, instruction, registry and Contract outputs, and the skills are ignored by design (16 files, 11 skills).
- Preservation: `docs/conf.py`, `docs/coding-guidelines.md`, `docs/requirements.txt`, `docs/Jarvis Ontology/`, `.syspilot/LICENSE` and the Admin, Project Manager, Quality and Technical Writer role cards are unchanged against `main`. No `<Project name>` or branch placeholder remains in the installed Contracts and role cards.
- Documentation: `python -m sphinx -b html docs <temporary output> -W --keep-going -E -q` from the Crew1 interpreter against the main checkout exits 0 with a strict warning count of **0**. One earlier attempt reported a single intersphinx inventory fetch failure (`ProxyError` for `docs.python.org`); a direct `requests` call then succeeded and the identical command passed twice, so it is recorded as a transient network issue, not a documentation warning. A build without the intersphinx extension also reports 0 warnings.
- Baseline: `.syspilot/project.toml` now has `baseline_status = "verified"` and agrees with this record.

### Integration & Crew1 Sync

Integrated state: local `development` (created from `origin/development` `7d91da9`, no push) at merge commit `5ccf7e13ea10f311113d2b90ce959f7543717b6e`, a no-fast-forward merge of `setup/syspilot-v0.15.0` (`304ed7c`) with history of both branches preserved. Conflicts were resolved as the User agreed on 2026-12-31: the Change Manager agent file and `.vscode/settings.json` are deleted, `package-lock.json` is main's 0.45.2 file, and `.mcp.json` keeps main's three servers (`jarvis-pmo-llm-tools`, `jarvis-vse-llm-tools`, `jarvis-devhost-llm-tools`) with development's `overridesBuiltInTool: true`; the removed `jarvis-syspilot-llm-tools` server was not restored. The merged tree differs from the Setup branch only in `.mcp.json`. The release branch `main` is untouched at `98c82a0b8c01de3ff19e019d31fd945e8a82b057`, equal to `origin/main`.

Committed license assets: `.syspilot/LICENSE` exists in the integrated commit and equals the pinned `LICENSE`; the pinned source has no `NOTICE`, so none is installed.

Crew1 sync: `jarvis.worktrees/Crew1` is detached at `5ccf7e13ea10f311113d2b90ce959f7543717b6e` with a clean tree and an ignored `.venv`. There, `.venv/bin/python -m sphinx -b html docs <temporary output> -W --keep-going -E -q` exits 0 with a strict warning count of **0** (Python 3.13.14, Sphinx 9.2.0, Sphinx-Needs 9.4.0). `jarvis.worktrees/Lab` stays detached at `e8f1441`; it needs no environment and was not part of the sync.

Not done, by plan: no push of `development` (51 commits ahead of `origin/development`), no change to `main`, no Actor session started.

### Handoff Readiness

Handoff summary for Project Manager: profile `tool-dev`, Syspilot `v0.15.0` (`805f89e4533a1d0b8b5e8eb96b19c40e4116752e`, updated from `v0.14.0`); release branch `main`, integration branch `development`; installed Contracts `contract-documents.md`, `change.md`, `update.md`, `release.md`, `process-change.md`, `model-considerations.md` under `docs/Jarvis Contracts/`; selected ontology preserved, not replaced: `docs/Jarvis Ontology/ontology.toml` (schema 2.0, bound by `needs_from_toml` in `docs/conf.py`). Open points for Project Manager: review ontology fit; review the integrated `release.md` (own call to check in the first Release: same-tag retry only for transient partial Marketplace failures, otherwise a new version) and the `model-considerations.md` project-name substitution; decide on pushing `development` under the `development` lock; the registry roster still states three crews (`Crew1`-`Crew3`) while Setup created only `Crew1`. Optional note: refresh `model-considerations.md` after the first Change with its own statistics, or when model drift or offering changes occur.
