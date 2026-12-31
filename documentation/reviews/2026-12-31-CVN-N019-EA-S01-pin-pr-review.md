# PR review — `CVN-N019-EA-S01` — PR #5 — Pin the compatibility test to the bootstrap commit

**Story**: `CVN-N019-EA-S01` · **PR**: #5 · **Plan**: `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md` · **Date**: 2026-12-31 · **Revision**: 1 · **Size**: 109 lines, ~1,800 tokens (below the target: three files change)
**Reviewed base**: `be08dff37ba1903fd1214a3bf45e39d44d6681d1` · **Reviewed content**: commit `ee95bb4295baf858ce80d0ea001f111c5fdbbfc9`. The commits after it change this dossier only; the last one is the evidence block's `reviewed_head_sha` (the PR head commit, not the synthetic merge commit)

> Self-contained and public (A0012 invariant 4). The text above `## Verdict` is digested into the `committee_review` evidence block (`dossier_sha256`): after the review, only the verdict block may change. Any other change, a new commit, a merge from the base branch or a rebase invalidates the evidence and needs a new review.

**Earlier reviews of the Story**: plan revision 5, session `996dd812` (`meeting#320`), `PASSED`; PR #1, session `9be92727` (`meeting#323`), `PASSED`, reviewed head `0d0f33bcb71c6263d55b623a26812e8ac75180db`. Session `9be92727` requires the first PR after the bootstrap to pin the bootstrap commit. This is that PR.

## 1. What changed

During PR #1, the compatibility test judged a synthetic PR with the evaluator of the commit under test, because the bootstrap commit did not exist yet. It now uses the bootstrap commit itself, so a later change of the evaluator, the gate or the policy is tested against the version that `main` first held.

| File | +/− | Risk | Evidence |
|---|---|---|---|
| `scripts/tests/test_gate_compatibility.py` | +4/−5 | control | E1, §4. No assertion changed or removed |
| `documentation/process/CLAUDE_CODE_SESSIONS.md` | +1/−1 | low | Obligation ticked, with the SHA |
| `documentation/stories/CVN-N019-EA-S01.md` | +3/−2 | low | Review and merge of PR #1 recorded, with the departure of §5 |

**Maintenance delta**: `production +0/−0 | tests +4/−5 | docs +4/−3 | files +0/−0 | dependencies +0/−0` (without this dossier)

## 2. Sensitive paths touched

`scripts/tests/test_gate_compatibility.py` only (`scripts/`). It checks that the frozen interface of the evaluator still accepts a compliant PR and refuses one without evidence.

## 3. Conformance to the plan

| Plan item | Where in the diff | Status |
|---|---|---|
| §3.3: the first PR after the merge pins the full SHA of the squash commit | `BOOTSTRAP` in the test | done, on the merge commit: §5 |
| §1: the obligation is carried and closed | `CLAUDE_CODE_SESSIONS.md` | done |
| §1: restore the founding ADR check | — | not due: Story that writes A0002 to A0004 |

## 4. Tests and evidence

- **Identity of the pinned commit**: it is the head of `main` and PR #1's merge commit. Its tree, `703b605731927bc1c9bac09b91c5d883f6c51a17`, equals that of PR #1's final head `d199b3cb98c58e01e09c25404750af4abb66a945`, which differs from the reviewed head by the dossier's verdict block only.
- **Local run**: 133 script tests pass, one skipped because `detect-secrets` is not installed for the local Python; every pre-commit hook passes, the search for forbidden strings included; lint passes; `make obs-check` passes.
- **Negative controls**, in a temporary clone: with an unknown SHA the test class fails in its set-up and is not skipped; with the initial commit, which holds no policy, both tests fail.
- **CI**: `repo-hygiene` checks out the full history (`fetch-depth: 0`), so the commit is present. `guardrails` fails on G5 only until this review is recorded; the PR shows the runs.
- **Rehearsal of the end state**, in a temporary clone, with a draft of this dossier and a made-up session id. For the first time `main` holds a policy, so the applicable evaluation is a real one:

| Case | Applicable | Candidate | Gate |
|---|---|---|---|
| Verdict filled, evidence block present | `PASS` | `PASS` | pass |
| No evidence block | `FAIL`, G5 | `FAIL`, G5 | fail |
| Another file changed after the review | `FAIL`, G5 | `FAIL`, G5 | fail |

The `pragma: allowlist secret` comment covers one line: `detect-secrets` reads a public commit id as a high-entropy string.

No test reads client material, calls the network or needs a real key.

## 5. Departures

**[DEPARTURE D1] PR #1 was merged with a merge commit, not squashed.** A0010, invariant 1, and the plan expect a squash merge. The consequences:

- `main` holds one merge commit and the 13 commits of the branch, instead of one commit. All 13 were searched for forbidden strings, with no match.
- The content is the reviewed one (§4). The evidence of PR #1 is not affected.
- The test pins the merge commit, the only commit of the first-parent history of `main` that brings the bootstrap.

`main` is not rewritten: that would need a force push, which the process forbids. The cause is that the settings of `documentation/process/GITHUB_SETUP.md`, which allow squash merges only, are applied by the owner after the bootstrap and were not in force. **To avoid a repeat, the owner applies them before merging this PR.** A0010 is not changed. The owner's acceptance of this departure is to be recorded in the owner decision below.

## 6. Critical excerpts

**E1** — `scripts/tests/test_gate_compatibility.py`, complete diff:

```diff
@@ -1,6 +1,6 @@
 """The bootstrap evaluator still judges a PR (plan of ``CVN-N019-EA-S01``, §3.3).

-A synthetic PR is built on the bootstrap squash commit, in a temporary clone. The
+A synthetic PR is built on the bootstrap commit of ``main``, in a temporary clone. The
 evaluator and policy extracted from that commit judge it, through the gate's own
 extraction and arguments. The tests read that evaluation (outcome, exit code, rules),
 never the gate's exit code, which turns every error into 1.
@@ -18,10 +18,9 @@ from scripts.tests import test_rules as rules
 from scripts.tests.test_gate import StubRepo, git

 ROOT = Path(__file__).resolve().parents[2]
-# During the bootstrap PR the squash commit does not exist yet: the commit under test stands in for it.
-# The first PR after the merge replaces this line by the full SHA of the squash commit
-# (carried obligation, documentation/process/CLAUDE_CODE_SESSIONS.md).
-BOOTSTRAP = git(ROOT, "rev-parse", "HEAD")
+# The commit that brought the bootstrap PR (#1) to `main`: a merge commit, not a squash
+# (documentation/stories/CVN-N019-EA-S01.md). Never moved to a later commit.
+BOOTSTRAP = "be08dff37ba1903fd1214a3bf45e39d44d6681d1"  # pragma: allowlist secret (a public commit id)


 class Compatibility:
```

Full diff: `git diff be08dff37ba1903fd1214a3bf45e39d44d6681d1 ee95bb4295baf858ce80d0ea001f111c5fdbbfc9`, SHA-256 of its output `7d5b1a63d7ea19896eec33b43fc8f210abe917bca24690feee1f967ea636ad43`. This dossier is not in it: the next commits add it.

## 7. Question for the committee

1. Does the test pin the right commit, given the merge commit of D1?
2. Is D1 correctly recorded, with no change to A0010 and no rewrite of `main`?
3. Is the evidence sufficient to accept the PR, the owner's acceptance of D1 being recorded before the merge?

---

## Verdict

**Verdict**: `PASSED` · **Date**: 2026-12-31 · **Committee session**: `bd33122d` · **Meeting**: `meeting#324`

**Blockers**: none

**Owner decision**: D1 accepted on 2026-12-31, for the merge of PR #1 only. A0010 is unchanged; every later merge is a squash merge.

**Waiver**:
