# PR review — `CVN-N019-EA-S01` — PR #1 — Need and governance layer cloned from cvntradeAg

**Story**: `CVN-N019-EA-S01` · **PR**: #1 · **Plan**: `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md` · **Date**: 2026-12-31 · **Revision**: 1 · **Size**: 254 lines, ~4,400 tokens
**Reviewed base**: `52f88277bcf00eac7eaa6b971fd938c40b278078` · **Reviewed content**: commit `36d819cd4727f5ec728bdc1e8a92034f99c30928`. The commits after it change this dossier only; the last one is the evidence block's `reviewed_head_sha` (the PR head commit, not the synthetic merge commit)

> Self-contained and public (A0012 invariant 4). The text above `## Verdict` is digested into the `committee_review` evidence block (`dossier_sha256`): after the review, only the verdict block may change. Any other change, a new commit, a merge from the base branch or a rebase invalidates the evidence and needs a new review.

**Plan reviews**: revision 4, session `4b45fd97` (`meeting#319`), `REJECTED`; revision 5, session `996dd812` (`meeting#320`), `PASSED`, no blocker. The plan's text is unchanged since: digest `c9e0ee04a597e3810119c423f97365d6cd1bb84fa382b5b39a957fb239811e05`.

## 1. What changed

The repository held `README.md` only. This PR brings the Need, the governance layer of the owner's public repository `cvntradeAg` at `a623894fbc05fe306b26d8ab405c013ceb1c6c5d` ("the source" below), adapted, and the Story's documents. No skill of the library, no `src/`, no `tests/`.

101 files, +6750/−1; 68 are `sensitive`. The base is almost empty, so a diff against it says little about a cloned control. "Names only" and "identical" below come from a comparison with the source, file by file, after replacing the project's name and the Need's number on both sides.

| File | +/− | Risk | Evidence |
|---|---|---|---|
| `.github/guardrails/policy.toml` | +207/−0 | critical | X1. **Removed**: patterns and paths of the laboratory; dependency lists reduced |
| `scripts/guardrails.py` | +533/−0 | critical | §2: inherited, names only |
| `scripts/guardrails_gate.py` | +223/−0 | critical | §2: inherited, names only; rehearsal (§4) |
| `.github/workflows/pr-workflow-guardrails.yml` | +40/−0 | critical | §2: inherited, identical |
| `scripts/hygiene.py` | +230/−0 | critical | X2. **Removed**: the founding ADR check |
| `.github/workflows/ci.yml` | +83/−0 | critical | X3. **Removed**: `mypy`, bench image and `pytest` steps |
| `.claude/settings.json` | +49/−0 | critical | X4: three deny rules added, none removed |
| `.pre-commit-config.yaml` | +38/−0 | control | **Removed**: the `mypy` hook; one label. Nothing else differs from the source |
| `Makefile` | +58/−0 | control | **Removed**: `typecheck`, `test`, `bench-image`, `m0`. Nothing else differs from the source but the project name |
| `scripts/gov.sh` | +62/−0 | control | §2: inherited, names only |
| `scripts/gov_probe.py` | +74/−0 | control | §2: inherited, identical |
| `scripts/check_pins.py` | +152/−0 | control | §2: inherited, identical |
| `scripts/check_forbidden_strings.sh` | +42/−0 | control | §2: inherited, identical |
| `.claude/hooks/save-plan.sh` | +45/−0 | control | Identical to the source |
| `.gitignore` | +45/−0 | control | Word, PowerPoint and PDF added; caches of unused tools removed. `private_files` is the enforced list |
| `pyproject.toml` | +50/−0 | control | One development dependency, `ruff==0.17.8`; no runtime dependency |
| `uv.lock` | +43/−0 | control | `pin_check` and `uv audit` pass |
| `.coderabbit.yaml` | +96/−0 | control | Rendered from `policy.toml`; `policy_render_stale` passes |
| `.secrets.baseline` | +165/−0 | control | Identical to the source; `secrets_scan` passes in CI |
| `.github/hygiene-requirements.txt` | +274/−0 | control | Identical to the source; hash-locked |
| `.github/uv-requirements.txt` | +5/−0 | control | Identical to the source; hash-locked |
| `.python-version` | +1/−0 | low | Identical to the source |
| `.devcontainer/devcontainer.json` | +14/−0 | low | Name; one editor extension removed; image pinned by digest, unchanged |
| `scripts/tests/test_gate.py` | +289/−0 | control | names only |
| `scripts/tests/test_gate_compatibility.py` | +116/−0 | control | X5; reference commit is temporary |
| `scripts/tests/test_hygiene.py` | +285/−0 | control | X6. **Removed**: `test_founding_adr_deleted_with_its_index_line` |
| `scripts/tests/test_obs_check.py` | +164/−0 | control | names only |
| `scripts/tests/test_patterns.py` | +83/−0 | control | example paths; `tests/contract/` is no longer sensitive |
| `scripts/tests/test_pins.py` | +95/−0 | control | the fixtures bring their own allowed lists |
| `scripts/tests/test_rules.py` | +525/−0 | control | names, and `ruff` in place of `hypothesis` as the edited line |
| `scripts/tests/test_selfjudge.py` | +214/−0 | control | names only |
| `scripts/tests/test_settings.py` | +114/−0 | control | names and one docstring; assertions unchanged |
| `scripts/tests/fixtures/pins/` (27 files, listed in the plan, §3.7) | +255/−0 | low | Identical to the source |
| `CLAUDE.md` | +90/−0 | control | Agent rules; the prohibitions of merging, pushing to `main` and waivers are kept |
| `documentation/process/COMMITTEE_CONTEXT.md` | +135/−0 | control | Given in full ahead of this dossier (version 3) |
| `.github/PULL_REQUEST_TEMPLATE.md` | +55/−0 | control | Two lines adapted: client material in place of market data |
| .claude/skills/: `committee-review/SKILL.md` +72/−0, `cr-round/SKILL.md` +22/−0, `create-story/SKILL.md` +18/−0, `story-advance/SKILL.md` +28/−0 | +140/−0 | control | One wording each; `story-advance` by the names only |
| `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md` | +285/−0 | low | Plan, `PASSED` (session `996dd812`) |
| documentation/adr/: `A0001-adrs-file-numbered-written-english.md` +42/−0, `A0006-minimal-exact-pinned-dependencies-release.md` +43/−0, `A0007-silent-fallback.md` +38/−0, `A0008-structured-logging-client-material.md` +41/−0, `A0009-public-repository-hygiene.md` +38/−0, `A0010-story-driven-process-gated-reviews.md` +37/−0, `A0011-openproject-orchestrator-identifiers-only.md` +39/−0, `A0012-committee-reviews-apply-this-repository.md` +39/−0, `A0013-governance-observability-probe-fail-closed.md` +43/−0, `index.md` +19/−0 | +379/−0 | control | All `draft`; `adr_index` passes; changes of substance in the plan, §4 |
| documentation/process/: `CLAUDE_CODE_SESSIONS.md` +22/−0, `GITHUB_SETUP.md` +144/−0, `GOVERNANCE_TOOLING.md` +126/−0, `SKILL_AUTHORING_STANDARD.md` +36/−0, `STORY_WORKFLOW.md` +138/−0 | +466/−0 | low | Adapted names and vocabulary; `GITHUB_SETUP.md` by the names only |
| documentation/templates/: `TEMPLATE_adr.md` +39/−0, `TEMPLATE_epic.md` +35/−0, `TEMPLATE_plan_dossier.md` +109/−0, `TEMPLATE_pr_review_dossier.md` +66/−0, `TEMPLATE_story.md` +39/−0 | +288/−0 | low | Client material in place of market data |
| Need and Story: `documentation/needs/CVN-N019-consulting-skills-library.md` +116/−0, `documentation/stories/CVN-N019-EA-S01.md` +38/−0 | +154/−0 | low | New documents of this project |
| Project files: `.editorconfig` +19/−0, `.vscode/extensions.json` +7/−0, `CHANGELOG.md` +11/−0, `README.md` +1/−1, `SECURITY.md` +34/−0, `env.example` +6/−0, `observability/README.md` +11/−0 | +89/−1 | low | Presentation, metadata, editor settings |
| Empty files: `documentation/runbooks/.gitkeep` +0/−0, `observability/dashboards/.gitkeep` +0/−0, `observability/dev/.gitkeep` +0/−0, `scripts/__init__.py` +0/−0, `scripts/tests/__init__.py` +0/−0 | +0/−0 | low | Placeholders and package markers |

**Maintenance delta**: `production +2561/−0 | tests +2140/−0 | docs +2049/−1 | files +100/−0 | dependencies +1/−0`

Since the plan review, the content changed twice: the verdict and its record; then two leftovers of the source removed (three ignore rules for caches of unused tools, one test docstring that named a Story of the source).

## 2. Sensitive paths touched

All the control files of the repository, since they are created here.

**Inherited controls.** `guardrails.py`, `guardrails_gate.py`, `gov.sh`, `gov_probe.py`, `check_pins.py`, `check_forbidden_strings.sh` and the guardrails workflow equal the source's, names aside. In the source, these seven files have not changed since its bootstrap commit `a81f7a6`, whose `pr_review` was `PASSED` on 2026-12-28 (session `95ec09a2`, recorded in the source's public dossier `documentation/reviews/2026-12-28-CVN-N018-EA-S01-pr-review.md`). That review does not replace this one: it is the reason why their 1,100 or so lines are not excerpted.

**Reduced controls.** Each removal is in the plan, §3.2, accepted by session `996dd812`: X1, X2, X3, and the `mypy` hook and targets.

**Extended controls.** File patterns (X1) and deny rules (X4).

**Workflows.** Permissions are read-only (`contents: read`, plus `pull-requests: read` for the guardrails); no secret; no `pull_request_target`; third-party actions pinned by SHA; `persist-credentials: false`.

## 3. Conformance to the plan

| Plan item | Where | Status |
|---|---|---|
| Controls removed or changed (§3.2) | X1 to X4, `Makefile`, `.pre-commit-config.yaml` | done |
| Compatibility test on the commit under test (§3.3) | X5 | done; to be pinned by the first PR after the merge |
| Client material: file patterns, `.xlsm` and `.xlsb` included (§3.4) | X1, X6 | done |
| Manifest of 101 files (§3.7) | §1 | same 101 paths and same categories, recomputed on the reviewed content |
| ADRs all `draft`, index and context consistent (§4) | `adr_index`, G4 | done |
| One development dependency (§5) | `pyproject.toml`, `uv.lock` | done |
| Carried obligations recorded (§1) | `CLAUDE_CODE_SESSIONS.md` | done: pin the squash SHA; restore the founding ADR check |
| Forbidden-strings check; `make obs-check` (§2, §8) | — | **not done**: §4 |

## 4. Tests and evidence

**CI on the reviewed content** (`36d819c`): `repo-hygiene` (seven checks and 133 script tests, none skipped) and `qa` pass. `guardrails` fails as expected: `no_applicable_policy` on the base, and only G3 and G5 on the candidate, for lack of an evidence block.

**Local run**: 133 script tests pass, one skipped because `detect-secrets` is not installed for the local Python; CI runs that test. Every pre-commit hook passes except `forbidden-strings`.

**Search for leftovers** of the source's vocabulary (campaign, laboratory, sealed, anchors, promotion, venue, truncation, trial, its Need's number) outside the plan and the Need: only the committee context, which names the origin of the reductions.

**Rehearsal of the end state**, in a temporary clone, with a draft of this dossier, the PR's real title and body, and a made-up session id:

| Case | Applicable | Candidate | Failing rules |
|---|---|---|---|
| Verdict filled, evidence block present | `ERROR`, `no_applicable_policy` | `PASS` | none |
| No evidence block | same | `FAIL` | G3, G5 |
| Another file changed after the review | same | `FAIL` | G5 |
| This dossier changed above its verdict after the review | same | `FAIL` | G5 |
| Plan's verdict turned to `REJECTED` after the review | same | `FAIL` | G3, G5 |
| Wrong digest in the evidence block | same | `FAIL` | G5 |

The gate ends in `FAIL` in every case, because the base holds no policy: that is the bootstrap exception. `git ls-tree -r --name-only 52f8827` gives `README.md` only.

**Known limits.**
- L1. The compatibility test proves nothing across versions until the squash commit is pinned.
- L2. `private_files` reads names, not content. OpenDocument, iWork and images are not refused.
- L3. The forbidden-strings check is local only, by design.
- L4. A PR can change the workflow that judges it (residual R10).
- L5. The commits carry the owner's usual git author address, as in the owner's other public repositories. No file does.

**Still to be done before the merge.** No positive verdict replaces them:
1. The forbidden-strings check on the complete tree and on every published commit, from `22b1156` on: this clone has no private list. A match changes the content, or the history, and needs a new review.
2. `make obs-check`: this clone is not wired.
3. The evidence block of this review on the final head, with a `candidate` evaluation that passes G1–G6 and `repo-hygiene` green on that head.
4. The bootstrap exception recorded on issue #2, with the PR number and both SHAs.

No test reads client material, calls the network or needs a real key.

## 5. Departures from the plan

None. D1 and D2 were accepted by the owner on 2026-12-31, for this bootstrap only (plan, §9).

## 6. Critical excerpts

X1 to X4 show the difference with the source, names normalised: `−` is the source, `+` is this repository.

**X1** — `.github/guardrails/policy.toml`, rules only (comments and review wording omitted):

```diff
 [paths.sensitive] prefixes
   "src/cvnconsulting/",
-  "tests/contract/",
-  "tests/controls/",
   ".github/", ".devcontainer/", "scripts/", ".claude/hooks/", ".claude/skills/",
 [paths.sensitive] files
-  "anchors/anchors.txt",
 [hygiene] private_file_patterns
-  '(?i)\.(parquet|feather|arrow|orc|avro|csv|tsv|xlsx?|np[yz]|pkl|pickle|h5|hdf5|duckdb)$',
+  '(?i)\.(parquet|feather|arrow|orc|avro|csv|tsv|xls[xmb]?|np[yz]|pkl|pickle|h5|hdf5|duckdb)$',
+  '(?i)\.(do[ct][xm]?|p(pt|ot|ps)[xm]?|pdf)$',
-  '(^|/)batch\.json$',
-  '\.(start|end|correction-[0-9]+)\.json$',
 [dependencies]
-allowed_runtime = ["numpy", "pandas", "pyarrow"]
+allowed_runtime = []
-allowed_development = ["ruff", "mypy", "pytest", "hypothesis"]
+allowed_development = ["ruff"]
```

The rules G1 to G6, their labels, the verdict and waiver patterns, the evidence fields and the publish patterns are the source's.

**X2** — `scripts/hygiene.py`, the only change of code:

```diff
-FOUNDING_ADRS = ("A0002", "A0003", "A0004")
@@ def check_adr_index
     problems += [f"listed but missing: {a}" for a in sorted(listed - adrs)]
-    problems += [f"founding ADR missing: {f}" for f in FOUNDING_ADRS if not any(a.startswith(f + "-") for a in adrs)]
```

**X3** — `.github/workflows/ci.yml`, job `qa`. The job `repo-hygiene` differs by one comment:

```diff
-      - name: mypy --strict
-        run: uv run --locked mypy --strict src tests
-      - name: Pull the bench image (pinned by digest)
-        run: make bench-image
-      - name: pytest
-        run: uv run --locked pytest
```

`qa` keeps `uv sync --locked`, `ruff check`, `ruff format --check` and `uv audit`.

**X4** — `.claude/settings.json`, `permissions.deny` (29 rules):

```diff
       "Bash(*m0-hidden*)",
+      "Read(~/.cvntradeag/**)",
+      "Edit(~/.cvntradeag/**)",
+      "Bash(*.cvntradeag/*)",
       "Bash(gh pr merge*)",
```

The 26 others are the source's: private files of the working tree, `gh pr merge`, pushes to `main`, rulesets and branch protection. The added rules name a folder of the owner's machine, not a client.

**X5** — `scripts/tests/test_gate_compatibility.py`; `BOOTSTRAP = git(ROOT, "rev-parse", "HEAD")`, and the synthetic PR is built on it in a temporary clone:

```text
    def test_compliant_pr(self) -> None:
        block = rules.evidence(
            reviewed_base_sha=f'"{BOOTSTRAP}"',
            reviewed_head_sha=f'"{self.reviewed}"',
            dossier_sha256=f'"{rules.digest(rules.dossier("PR review text"))}"',
        )
        self.assert_compliant(self.evaluate(self.repo, BOOTSTRAP, self.head, rules.body(block)))

    def test_same_pr_without_evidence(self) -> None:
        self.assert_refused_by(self.evaluate(self.repo, BOOTSTRAP, self.head, rules.body("")), "G5")
```

Three negative controls follow: an evaluator with another interface, a missing one and an interrupted one are each an `ERROR` that both assertions reject.

**X6** — `scripts/tests/test_hygiene.py`:

```text
    def test_data_and_logs(self) -> None:
        extensions = (
            "parquet feather arrow orc avro csv tsv xls xlsx xlsm xlsb npy npz pkl pickle h5 hdf5 duckdb "
            "zip gz zst 7z tar log jsonl ndjson"
        ).split()
        bad = [f"tests/fixtures/bars.{extension}" for extension in extensions]
        bad += ["tests/BARS.CSV", "data/notes.md"]
        good = ["tests/fixtures/case.json", "src/cvnconsulting/records.py", "src/cvnconsulting/data/reader.py",
                "documentation/catalog.md", "uv.lock"]
        self.assertEqual(hygiene.check_private_files(ROOT, bad, POLICY), bad)
        self.assertEqual(hygiene.check_private_files(ROOT, good, POLICY), [])

    def test_office_documents_and_pdf(self) -> None:
        extensions = "doc docx docm dot dotx dotm ppt pptx pptm pot potx potm pps ppsx ppsm pdf".split()
        bad = [f"examples/note.{extension}" for extension in extensions]
        bad += ["note.pdf", "skills/deck/assets/SLIDES.PPTX", "documentation/Dossier.Docx"]
        good = ["examples/note.md", "documentation/pdf.md", "skills/docx/SKILL.md", "scripts/build_pptx.py", "examples/note.pdf.md"]
        self.assertEqual(hygiene.check_private_files(ROOT, bad, POLICY), bad)
        self.assertEqual(hygiene.check_private_files(ROOT, good, POLICY), [])
```

Full diff: `git diff 52f88277bcf00eac7eaa6b971fd938c40b278078 36d819cd4727f5ec728bdc1e8a92034f99c30928`, SHA-256 of its output `e4b62d122c6471c2ed9739a733a685dfe4ee2b7839769b887da7d3d8278796b4`. This dossier is not in it: only later commits touch it.

## 7. Question for the committee

1. Does the diff conform to the accepted plan, with every removed control declared?
2. Is the evidence sufficient for the inherited controls (§2), given that they are unchanged since a `PASSED` review of the source?
3. Do the four actions of §4 cover what is still required before the owner's merge?

---

## Verdict

**Verdict**: `PASSED` · **Date**: 2026-12-31 · **Committee session**: `9be92727` · **Meeting**: `meeting#323`

**Blockers**: none

**Owner decision**:

**Waiver**:
