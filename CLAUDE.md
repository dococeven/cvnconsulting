# CLAUDE.md — cvnconsulting

## What cvnconsulting is

A library of Claude skills for the owner's consulting practice (Need `CVN-N019`): the house method, voice and charter, written once and loaded when a deliverable calls for them. A skill is admitted only if the task recurs, the owner already has a method for it, and the skill does measurably better than a plain request on past cases. **A skill that adds nothing is removed, and that removal is a successful outcome.**

The repository is public. Client material, reference cases, accepted deliverables and correction logs are private and live outside it.

## Status

**Need in draft, nothing built.** The governance layer was cloned from `cvntradeAg` on 2026-12-31 and is **adapted in part**: the commands, CI and guardrail policy fit this repository, but several ADR texts and process documents still describe the laboratory. The list is in `documentation/process/CLAUDE_CODE_SESSIONS.md`, under the bootstrap Story `CVN-N019-EA-S01`. Until that Story is done, read an ADR or a control with that in mind and report what does not fit; do not act on a rule about market data, a registry or a judge.

There is no `src/`, no `tests/` and no skill of the library yet. The skills under `.claude/skills/` are the governance skills, not the library.

## Simplicity

**Minimise the total maintained surface.** Prefer solutions that remove code, files, configuration, dependencies and documentation while keeping the required behaviour. Every addition has a maintenance cost: look for what the change makes obsolete and remove it when safe. When correctness and clarity are equal, the smaller solution wins. The ADRs win over this section.

**Before writing**
- Look for an existing skill, rule or pattern in the repository, and reuse it.
- Prefer, in order: delete, change what exists, use the standard library or an already pinned dependency, write something new. A new dependency is a last resort (A0006).
- No new file when an existing one is the natural home.

**While writing**
- Markdown first. A script only where a deliverable needs one.
- No option, parameter or extension point without a current use. "Later Epics will need it" is not a current use.
- Voice, charter and glossary have one home, the foundation. A skill refers to it and never copies it.
- A skill never invents a figure, a source or a quotation. A missing input stops it with a question; nothing is filled silently (A0007).
- Comment the why when it is not obvious, never the what.
- Create no document, example or summary beyond what the plan or the Story process requires.

**Scope**
- Change only what the plan requires: no opportunistic reformatting or renaming. Report other problems at the end of the reply.
- Remove what the change makes obsolete in the same PR.

**Never traded for brevity:** the comparison with the baseline before a skill is kept, the confidentiality of client material, the guardrails, readable names.

**Before opening the PR**, re-read the full diff and remove whatever the plan does not need.

## Environment

- Python **3.14.11**, pinned in `.python-version`; the devcontainer image is pinned by tag and digest.
- `uv` **0.14.0**, installed with `pip install --require-hashes -r .github/uv-requirements.txt` (devcontainer and CI).
- Every tool runs through `uv run --locked …`. Never `pip install` into the project environment, never `uv lock` without a dependency PR (G6, A0006).
- The git-ignored `local/` folder holds development material only; Claude Code is denied to read it.

## Commands

| Command | What it does |
|---|---|
| `make hooks` | Installs the pre-commit hooks |
| `make obs-check` | Observability probe of the governance tooling, from the path set in the git-ignored `.governance.mk`. Every governance skill starts with it |
| `make lint` | Ruff, through `uv run --locked` |
| `make policy-render` | Regenerates the path-instruction blocks of `.coderabbit.yaml` from `.github/guardrails/policy.toml`; CI fails with `policy_render_stale` if they differ |
| `make script-tests` | Tests of the repository scripts: `python3 -m unittest discover -s scripts/tests -t .` |
| `make committee`, `make meeting`, `make story-create`, `make story-import`, `make story-sync`, `make story-state` | Governance capabilities through `scripts/gov.sh` and `.governance.mk` (`ARGS="..."`); they refuse with `event=gov_refused` when a capability is not wired |

The repository's own scripts (`scripts/`) use the standard library only.

## Rules

Reminders only. Read the full ADR in `documentation/adr/` (index: `index.md`) before touching its subject.

**Confidentiality**
- Nothing private in the repository: no client name, client figure or client document; no secret, host, tracker address or personal data. Use `example.invalid` and invented examples (A0009, A0011).
- Reference cases and what the owner accepted or corrected stay outside the working tree. Never read them into a dossier, a log or a commit.

**Repository**
- No silent fallback: an invalid input or configuration stops with a reason; nothing is filled or repaired implicitly (A0007).
- Minimal, exact-pinned, hash-locked dependencies from public PyPI only; GitHub Actions pinned by SHA (A0006).
- Paths and allowed lists come from `.github/guardrails/policy.toml`, the single source; link to it, never copy its lists.

**Governance**
- ADRs are per-file, numbered and in English; every invariant is checkable in the repository or marked *(process)* with its proof (A0001).
- **The agent never merges, never pushes to `main`, and never edits rulesets or branch protection** (A0010); `.claude/settings.json` denies these commands. It never writes a waiver either, and never removes or relaxes a deny rule, a guardrail or a check on its own.
- OpenProject orchestrates; use identifiers only; the repository's code never contacts it (A0011).
- Every plan carries a verdict block and every sensitive PR an evidence block; the owner checks the sessions (A0012).

## The Story process

Follow the 14 steps of `documentation/process/STORY_WORKFLOW.md`; read it before starting or advancing a Story. What must never be missed:

- One Story in progress at a time, on a branch `<type>/<story-id-lowercase>-<slug>` from `main`. Start with `make obs-check`, then read the Story, its carried obligations (`documentation/process/CLAUDE_CODE_SESSIONS.md`) and the ADRs it touches.
- No implementation before the plan dossier has a `PASSED` committee verdict or an owner's waiver. A departure from the plan goes back to the committee.
- Before the PR: `/simplify` once code exists, then `pre-commit run --all-files`, `make lint`, `make script-tests`, `make policy-render` and the forbidden-strings check.
- PR title `type(STORY-ID): summary`; use the PR template; body with `Story: <id>`, `Closes #<n>` or `Refs #<n>`, and `## Dependencies` when manifests change.
- If a `sensitive` path changed, the PR needs a committee review and its `committee_review` evidence block. Any change after the reviewed head (other than the dossier's verdict block) invalidates it: review again.
- Log each committee session as a meeting before the state transition it supports. The owner merges; afterwards, check that every session is logged, carry the obligations for later Stories, and complete the post-merge actions and acceptance criteria before the Story moves to `Closed`.

Skills: `/create-story`, `/committee-review`, `/story-advance`, `/cr-round`.
