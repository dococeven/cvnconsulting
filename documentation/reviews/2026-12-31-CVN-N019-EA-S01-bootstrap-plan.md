# Plan — `CVN-N019-EA-S01` — Need and governance layer of the repository

**Story**: `CVN-N019-EA-S01` (Epic A — Initialisation, governance and foundation, proposed) · **wp**: `wp#321` · **Issue**: #2 · **Date**: 2026-12-31 · **Revision**: 5

> Self-contained and public: nothing that may not be sent to an external model provider (A0012 invariant 4). No host, cluster, key, client material, personal data or content of a private repository. Every departure is marked **[DEPARTURE Dn]** and listed in §10.
>
> **History.** Revision 1: first version, written after the implementation (D1); never submitted to the committee. Revision 2: after a technical pre-review without committee verdict, Word, PowerPoint and PDF files are refused (§3.2) and K3 of the Need states what each check covers (§3.4). Revision 3: the Need, the Epic and the Story are in the tracker; the question of the identifier is closed (§2). Revision 4, the first one submitted: evidence for a reader without the repository (§2, §3.5, §3.6); the deny rules are stated as extended, not unchanged (§3.2); known gaps of `private_files` stated (§3.4); a sentence of the laboratory removed from A0008 and the ADR dates corrected. `REJECTED`, manual session `4b45fd97`. Revision 5 answers that session (§12): decision of the owner on D1 and D2 (§9), manifest (§3.7), full criteria and conditions (§8), `.xlsm` and `.xlsb` refused.

## 1. Goal and scope

**Context.** cvnconsulting is a new public repository for a library of Claude skills serving the owner's consulting practice. A skill is kept only if it beats a plain request on past cases. Nothing is built yet.

**This Story**: the Need, and the governance layer of the owner's public repository `cvntradeAg`, a quantitative research laboratory, adapted to this one.

**In scope.**
- The Need `CVN-N019`, in draft.
- Governance ADRs A0001 and A0006–A0013, guardrails G1–G6 and their gate, CI, pre-commit hooks, Claude Code settings and governance skills, process documents, templates.
- Removal of what only served the laboratory (§3.2).

**Exit.** `repo-hygiene` and `qa` pass; `candidate` passes G1–G6; the five conditions of the bootstrap exception hold.

**Out of scope.**
- The founding ADRs A0002–A0004 (skill format and foundation; evaluation; confidentiality), the Epic documents, any skill of the library: later Stories.
- GitHub settings: the owner, after merge. Licence: the owner.

**Carried obligations.** None received: this is the first Story. It creates two, in `documentation/process/CLAUDE_CODE_SESSIONS.md`: pin the compatibility test to the squash commit (first PR after the merge), and restore the founding ADR check with its test (the Story that writes A0002 to A0004).

## 2. Verified facts

**Confirmed (checked on 2026-12-31):**
1. The pinned SHAs are those of their tags: `actions/checkout` v7.0.1 (<https://github.com/actions/checkout/releases/tag/v7.0.1>), `actions/setup-python` v7.1.0 (<https://github.com/actions/setup-python/releases/tag/v7.1.0>), `pre-commit-hooks` v6.0.0 (<https://github.com/pre-commit/pre-commit-hooks/releases/tag/v6.0.0>), `detect-secrets` v1.5.0 (<https://github.com/Yelp/detect-secrets/releases/tag/v1.5.0>).
2. `ruff` 0.17.8 is published on PyPI and not yanked (<https://pypi.org/project/ruff/0.17.8/>).
3. The base of the PR, `52f88277bcf00eac7eaa6b971fd938c40b278078`, holds `README.md` only (`git ls-tree -r --name-only`): no policy.
4. The tracker project `cvnconsulting` holds the Need (`wp#319`), the Epic (`wp#320`), this Story (`wp#321`) and the versions M0 to M3. A search for `CVN-N019` across the tracker's projects returned nothing before their creation.
5. The source of the clone is `cvntradeAg` at `a623894fbc05fe306b26d8ab405c013ceb1c6c5d`, a public repository. The comparison of §3.5 was made file by file against that commit.
6. CI on the PR's head `2d4daa2aa865cabb6d6bfffa0c68214f068e4102`, before revision 4: `qa` and `repo-hygiene` pass; `guardrails` fails (§3.6). The final head's results belong to the `pr_review`.

**Assumed (not re-verified):**
- The devcontainer image digest and the hashes of `.github/*-requirements.txt`, unchanged from `cvntradeAg`.
- The limits of GitHub rulesets on a personal account, as cited in `GITHUB_SETUP.md` (checked there on 2026-12-23).

**Could not verify** (owner, before the merge; stop rule: no merge without them):
- The forbidden-strings check: this clone has no `.forbidden-strings`.
- `make obs-check` and the governance capabilities: this clone has no `.governance.mk`.

## 3. Approach

### 3.1 Order of work on the branch `chore/cvn-n019-ea-s01-bootstrap`

1. Copy the governance files of `cvntradeAg`'s `main`, without code, history, Epics, Stories, reviews and research ADRs.
2. Rename the identifiers, then remove the business content that the renaming left behind.
3. Reduce the controls to what the repository holds (§3.2).
4. Run the checks; plan review; PR review; owner merge.

### 3.2 Controls removed or changed

| Control of `cvntradeAg` | Here | Reason |
|---|---|---|
| Type check, `pytest`, bench image and M0 commands; their hook and CI steps | Removed | No `src/`, no `tests/` |
| Sensitive paths `tests/contract/`, `tests/controls/`, `anchors/anchors.txt` | Removed | These paths do not exist |
| Private file patterns of batch and attempt records | Removed | No bench |
| Private file patterns of Word, PowerPoint, PDF and Excel `.xlsm`/`.xlsb` files | **Added**, with tests | The usual formats of client material; a public template would need an explicit exception |
| Allowed dependencies | `ruff` only | Nothing else is used |
| Check that the founding ADRs exist, and its test | Removed | A0002–A0004 were the laboratory's; to restore with the three founding ADRs |
| Exception of A0009 for the address of the model provider | Removed | No code calls a model |
| Claude Code deny rules | **Extended**: the 26 rules of the source, plus three | The three deny reading and editing a private folder of the owner's machine; they were in the owner's working copy of `cvntradeAg`, not in its `main` |
| G1–G6, gate, pin check, secret scan | Unchanged | Evaluator, gate and workflow differ by the names only (§3.5) |

### 3.3 Compatibility test of the gate

`scripts/tests/test_gate_compatibility.py` checks that the evaluator of the bootstrap commit accepts a compliant PR and refuses one without evidence. The squash commit does not exist before the merge, so `BOOTSTRAP` is the commit under test (`git rev-parse HEAD`). The first PR after the merge pins the full SHA of the squash commit; until then the test does not prove compatibility across versions. `repo-hygiene` keeps `fetch-depth: 0` for it.

### 3.4 What protects client material

| Check | At commit | In CI | Limit |
|---|---|---|---|
| Secret scan | yes | yes | Secrets, not client names |
| `private_files` | yes | yes | File names, not content. Not refused: OpenDocument, Keynote, Pages, Numbers, images |
| Forbidden strings | yes, private list | **no** | A public workflow must not hold the list; the hook refuses without it |
| Owner review | — | on the PR | The only control of the meaning of a text |

**Every commit of this PR, from the first (`22b1156`) on, was published without the forbidden-strings check.** Before the merge, the owner creates the list; the check then covers the complete tree and every published commit, and the owner reads names and texts. Only the commit range and a safe outcome are recorded. A match is a publication incident: closing the PR would not remove what was published.

The patterns of `private_files`, in `.github/guardrails/policy.toml`:

```text
(^|/)local/        (^|/)\.env$        (^|/)\.env\.[^/]+$
(^|/)\.governance\.mk$        (^|/)\.forbidden-strings$
\.(sqlite|sqlite3|db)(-wal|-shm|-journal)?$
(?i)^data/
(?i)\.(parquet|feather|arrow|orc|avro|csv|tsv|xls[xmb]?|np[yz]|pkl|pickle|h5|hdf5|duckdb)$        <- xlsm, xlsb added
(?i)\.(do[ct][xm]?|p(pt|ot|ps)[xm]?|pdf)$        <- added by this Story
(?i)\.(zip|gz|zst|7z|tar)$        (?i)\.(log|jsonl|ndjson)$
```

### 3.5 Inventory of the clone

101 tracked files, compared with the source commit (§2, fact 5):

| Group | Files | Content |
|---|---|---|
| Identical | 45 | Pin check, observability probe, forbidden-strings script, guardrails workflow, hash-locked tool requirements, 27 test fixtures |
| Identical after renaming the project and the Need | 8 | Evaluator `scripts/guardrails.py`, gate `scripts/guardrails_gate.py`, `scripts/gov.sh`, three test modules, one skill, `GITHUB_SETUP.md` |
| Adapted | 44 | See below |
| New | 4 | Need, Story file, this plan, A0008 (its file name names the client material) |

Adapted files that carry a control (lines added and removed, names normalised):

| File | +/− | Change |
|---|---|---|
| `.github/guardrails/policy.toml` | 17/28 | Paths, patterns and dependency lists of §3.2 |
| `.github/workflows/ci.yml` | 2/12 | Type check, bench image and `pytest` steps removed |
| `.pre-commit-config.yaml` | 1/7 | Type check hook removed |
| `.claude/settings.json` | 3/0 | Three deny rules added |
| `scripts/hygiene.py` | 2/4 | Founding ADR check removed |
| `scripts/tests/test_hygiene.py` | 14/15 | Test of the removed check deleted; tests of Word, PowerPoint, PDF, `.xlsm` and `.xlsb` added |
| `scripts/tests/test_pins.py` | 6/1 | The fixtures bring their own allowed lists, since those of the repository are shorter |
| `scripts/tests/test_patterns.py`, `test_rules.py` | 10/11 | Example paths and one dependency name |
| `scripts/tests/test_gate_compatibility.py` | 5/2 | §3.3 |

The other adapted files are ADRs, process documents, templates and project metadata. No workflow gains a permission or a secret.

### 3.6 State of the gate on this PR

Output of the job `guardrails` at the head of §2, fact 6:

```text
evaluation=applicable sha=52f88277... outcome=ERROR reason=no_applicable_policy
evaluation=candidate  sha=2d4daa2a... outcome=FAIL
  plan dossier: no verdict line in the verdict block
  sensitive paths changed; evidence block missing
```

The first line is the bootstrap exception: the base holds no policy. The two failures of `candidate` are G3 and G5: they wait for this review and for the `pr_review`. G1, G2, G4 and G6 pass.

### 3.7 Manifest

Every tracked file with its category. Braces expand as in a shell; the expansion was compared with `git ls-files` by a script.

```text
# Identical (45)
{.editorconfig, .python-version, .secrets.baseline}
.claude/hooks/save-plan.sh
.github/{hygiene-requirements.txt, uv-requirements.txt}
.github/workflows/pr-workflow-guardrails.yml
documentation/process/SKILL_AUTHORING_STANDARD.md
documentation/runbooks/.gitkeep
documentation/templates/{TEMPLATE_epic.md, TEMPLATE_story.md}
observability/dashboards/.gitkeep
observability/dev/.gitkeep
scripts/{__init__.py, check_forbidden_strings.sh, check_pins.py, gov_probe.py}
scripts/tests/__init__.py
scripts/tests/fixtures/pins/{lock_stale, non_registry_editable, non_registry_git, non_registry_index, non_registry_local_path, not_allowed, root_editable, root_virtual, unpinned_build, unpinned_groups, unpinned_optional, unpinned_project, valid}/{pyproject.toml, uv.lock}
scripts/tests/fixtures/pins/no_lock/pyproject.toml
# Identical after renaming (8)
.claude/skills/story-advance/SKILL.md
documentation/process/GITHUB_SETUP.md
scripts/{gov.sh, guardrails.py, guardrails_gate.py}
scripts/tests/{test_gate.py, test_obs_check.py, test_selfjudge.py}
# Adapted (44)
{.coderabbit.yaml, .gitignore, .pre-commit-config.yaml, CHANGELOG.md, CLAUDE.md, Makefile, README.md, SECURITY.md, env.example, pyproject.toml, uv.lock}
.claude/settings.json
.claude/skills/committee-review/SKILL.md
.claude/skills/cr-round/SKILL.md
.claude/skills/create-story/SKILL.md
.devcontainer/devcontainer.json
.github/PULL_REQUEST_TEMPLATE.md
.github/guardrails/policy.toml
.github/workflows/ci.yml
.vscode/extensions.json
documentation/adr/{A0001-adrs-file-numbered-written-english.md, A0006-minimal-exact-pinned-dependencies-release.md, A0007-silent-fallback.md, A0009-public-repository-hygiene.md, A0010-story-driven-process-gated-reviews.md, A0011-openproject-orchestrator-identifiers-only.md, A0012-committee-reviews-apply-this-repository.md, A0013-governance-observability-probe-fail-closed.md, index.md}
documentation/process/{CLAUDE_CODE_SESSIONS.md, COMMITTEE_CONTEXT.md, GOVERNANCE_TOOLING.md, STORY_WORKFLOW.md}
documentation/templates/{TEMPLATE_adr.md, TEMPLATE_plan_dossier.md, TEMPLATE_pr_review_dossier.md}
observability/README.md
scripts/hygiene.py
scripts/tests/{test_gate_compatibility.py, test_hygiene.py, test_patterns.py, test_pins.py, test_rules.py, test_settings.py}
# New (4)
documentation/adr/A0008-structured-logging-client-material.md
documentation/needs/CVN-N019-consulting-skills-library.md
documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md
documentation/stories/CVN-N019-EA-S01.md
```

## 4. ADR check

- **New or changed ADRs**: A0001 and A0006–A0013, all `draft`, cloned and adapted. Mechanisms kept; market data, registry and judge replaced by client material and evaluation records. Three rules of the source are dropped because their object does not exist here: the exception for the address of a model provider (A0009), the ban on trading clients (A0006) and the rule on the runs of the laboratory's first milestone (A0013).
- **ADRs that apply**: A0006 (pins), A0009 (public hygiene), A0010 (process), A0012 (reviews).

## 5. Dependencies

Runtime: none. Development: `ruff==0.17.8`, the linter of the scripts.

## 6. Risks and rollback

| # | Risk | Mitigation |
|---|---|---|
| R1 | A rule of the laboratory survives and misleads a review | Search for its vocabulary; owner reading; committee review |
| R2 | A removed control is needed later | §3.2 lists each one; the founding ADR check is a carried obligation |
| R3 | The compatibility test is never pinned | Carried obligation of the next PR |
| R4 | Client material enters the repository | The four controls of §3.4; a client name in a Markdown file is caught only by the last two |

**Rollback.** Close the PR; `main` holds only the README.

## 7. Test plan

1. `python3 -m unittest discover -s scripts/tests -t .`: a failing and a passing case per guardrail and hygiene rule.
2. Every `repo-hygiene` check, `make lint`, `pre-commit run --all-files`.
3. In CI: `applicable` fails with `no_applicable_policy` only; `candidate` passes.

No test reads client material, calls the network or needs a real key.

## 8. Success criteria

Acceptance criteria of the Story:

- [ ] The script tests and every `repo-hygiene` check pass, locally and in CI.
- [ ] The ADR index equals the set of ADR files; all ADRs are `draft`.
- [ ] No business decision, Story or exception of another project remains in the ADRs, the committee context or the process documents.
- [ ] No client material, host, key or private string in the repository; the forbidden-strings check has run.
- [ ] The committee's `plan_review` and `pr_review` are obtained; the evidence block matches the PR's head.
- [ ] The five conditions of the bootstrap exception hold and are recorded on the issue.

The five conditions, cumulative (`documentation/process/GITHUB_SETUP.md`):

1. `applicable` fails with `no_applicable_policy` and nothing else, and `git ls-tree -r --name-only <base SHA>` shows that the base holds no policy. The reason code alone is not proof: an extraction error could carry it too.
2. `candidate` passes G1 to G6 on the PR's head.
3. `repo-hygiene` passes.
4. The committee's `plan_review` and `pr_review` are obtained, and the evidence block of the second matches the PR's current head.
5. The exception is recorded with the PR number and the base and head SHAs, for this PR only.

`make obs-check` also passes before the merge (§2). Its success will show that the tooling is ready then, never that it covered the earlier work.

**Sensitive paths**: yes; the PR needs a committee `pr_review` and the `committee_review` evidence block (G5).

## 9. Questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | Licence | Decide by M3 at the latest (Need, section 6) |
| Q2 | Are D1 and D2 accepted, for this bootstrap only? | Accept. The acceptance waives neither the forbidden-strings check of the published commits, nor `make obs-check`, nor the two reviews before the merge |

**Owner's decision on Q2, 2026-12-31**, given after session `4b45fd97` and before this submission (translated from French):

> I accept the departures D1 (work done and PR opened before the plan review) and D2 (work started without a Story in the tracker and without `make obs-check`), exceptionally and for this bootstrap only. This decision waives neither the forbidden-strings check of the commits already published, nor `make obs-check`, nor the two reviews before the merge.

## 10. Departures

| # | Departure | Where |
|---|---|---|
| D1 | **[DEPARTURE D1]** The implementation and the PR preceded this plan and its review (A0010, `STORY_WORKFLOW.md` steps 3 to 7). The Story is still `New` in the tracker | §3.1 |
| D2 | **[DEPARTURE D2]** Work started without the Story in the tracker, where it was created afterwards, and without `make obs-check` (A0013 invariant 1), still not run: the tooling is not wired on this clone | §2 |

## 11. Question for the committee

This review is differential: it covers the changes of §12. The answers of session `4b45fd97` to the four questions of revision 4 are inherited for unchanged content.

1. Does the owner's decision in §9 close B1?
2. Do the manifest (§3.7), the criteria and the conditions (§8) close E1?
3. Is the refusal of `.xlsm` and `.xlsb` (§3.2, §3.4) correct?

## 12. Changes since revision 4

Previous review: session `4b45fd97`, `REJECTED`; head `67d8bb673b66831967dacf94077273e4aae8bf77`; dossier SHA-256 `7b448a603d043c36ba33a1d75648edeecaa0f0e90da1b82dd6fc6148b36b6675`.

| Finding | Treatment |
|---|---|
| B1 — no owner decision on D1 and D2 | Accepted by the owner on 2026-12-31 (§9, Q2); added to the owner decisions of the committee context, now version 3. The publication without the private check is explicit in §3.4. The chronology and the stop rules are unchanged |
| E1 — inventory and exit criteria | §3.7 and §8 |
| Optional: `.xlsm`, `.xlsb` | Refused: one expression of `policy.toml` and two cases in `test_data_and_logs`. Other formats wait for a need |
| Optional: separation of the checks in the PR checklist | Not taken: §3.4 states it |
| Optional: reason of the local test skip | One test needs `detect-secrets`, absent from the local environment. Recorded again in the `pr_review` |

The rest of the change is this plan, the committee context and the Story's record. The size exceeds the target of a differential revision because G3 reads one complete plan.

---

## Verdict

**Verdict**: `PASSED` · **Date**: 2026-12-31 · **Committee session**: `996dd812` · **Meeting**: `meeting#320`

**Blockers**: none

**Owner decision**:

**Waiver**:
