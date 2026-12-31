# Plan — `CVN-N019-EA-S01` — Need and governance layer of the repository

**Story**: `CVN-N019-EA-S01` (Epic A — Initialisation, governance and foundation, proposed) · **wp**: `wp#321` · **Issue**: #2 · **Date**: 2026-12-31 · **Revision**: 3

> Self-contained and public: nothing that may not be sent to an external model provider (A0012 invariant 4). No host, cluster, key, client material, personal data or content of a private repository. Every departure is marked **[DEPARTURE Dn]** and listed in §10.
>
> **History.** Revision 1: first version, written after the implementation (D1); never submitted to the committee. Revision 2: after a technical pre-review without committee verdict, Word, PowerPoint and PDF files are refused (§3.2) and K3 of the Need states what each check covers (§3.4). Revision 3: the Need, the Epic and the Story are in the tracker; the question of the identifier is closed (§2).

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

## 2. Verified facts

**Confirmed (checked on 2026-12-31):**
1. The pinned SHAs are those of their tags: `actions/checkout` v7.0.1 (<https://github.com/actions/checkout/releases/tag/v7.0.1>), `actions/setup-python` v7.1.0 (<https://github.com/actions/setup-python/releases/tag/v7.1.0>), `pre-commit-hooks` v6.0.0 (<https://github.com/pre-commit/pre-commit-hooks/releases/tag/v6.0.0>), `detect-secrets` v1.5.0 (<https://github.com/Yelp/detect-secrets/releases/tag/v1.5.0>).
2. `ruff` 0.17.8 is published on PyPI and not yanked (<https://pypi.org/project/ruff/0.17.8/>).
3. The base of the PR, `52f88277bcf00eac7eaa6b971fd938c40b278078`, holds `README.md` only (`git ls-tree -r --name-only`): no policy.
4. The tracker project `cvnconsulting` holds the Need (`wp#319`), the Epic (`wp#320`), this Story (`wp#321`) and the versions M0 to M3. A search for `CVN-N019` across the tracker's projects returned nothing before their creation.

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
| Private file patterns of Word, PowerPoint and PDF files | **Added**, with tests | The usual formats of client material; a public template would need an explicit exception |
| Allowed dependencies | `ruff` only | Nothing else is used |
| Check that the founding ADRs exist, and its test | Removed | A0002–A0004 were the laboratory's; to restore with the three founding ADRs |
| Exception of A0009 for the address of the model provider | Removed | No code calls a model |
| Claude Code deny rules | Unchanged | They protect files of the owner's machine |
| G1–G6, gate, pins, secret scan, private files | Unchanged | — |

### 3.3 Compatibility test of the gate

`scripts/tests/test_gate_compatibility.py` checks that the evaluator of the bootstrap commit accepts a compliant PR and refuses one without evidence. The squash commit does not exist before the merge, so `BOOTSTRAP` is the commit under test (`git rev-parse HEAD`). The first PR after the merge pins the full SHA of the squash commit; until then the test does not prove compatibility across versions. `repo-hygiene` keeps `fetch-depth: 0` for it.

### 3.4 What protects client material

| Check | At commit | In CI | Limit |
|---|---|---|---|
| Secret scan | yes | yes | Secrets, not client names |
| `private_files` | yes | yes | File names, not content |
| Forbidden strings | yes, private list | **no** | A public workflow must not hold the list; the hook refuses without it |
| Owner review | — | on the PR | The only control of the meaning of a text |

The first commits were published before the forbidden-strings check could run. The owner creates the list, then checks the tree and the commits already published before the merge.

## 4. ADR check

- **New or changed ADRs**: A0001 and A0006–A0013, all `draft`, cloned and adapted. Mechanisms kept; market data, registry and judge replaced by client material and evaluation records.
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

- The acceptance criteria of `documentation/stories/CVN-N019-EA-S01.md`.

**Sensitive paths**: yes; the PR needs a committee `pr_review` and the `committee_review` evidence block (G5).

## 9. Questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | Licence | Decide by M3 at the latest (Need, section 6) |

## 10. Departures

| # | Departure | Where |
|---|---|---|
| D1 | **[DEPARTURE D1]** The implementation and the PR preceded this plan and its review (A0010, `STORY_WORKFLOW.md` steps 3 to 7) | §3.1 |
| D2 | **[DEPARTURE D2]** Work started without the Story in the tracker, where it was created afterwards, and without `make obs-check` (A0013 invariant 1), still not run: the tooling is not wired on this clone | §2 |

## 11. Question for the committee

1. Is the reduction of the controls (§3.2) justified, item by item?
2. Is the temporary reference of the compatibility test (§3.3) acceptable until the next PR?
3. Are the controls of client material (§3.4) sufficient, given that the private list stays out of CI?
4. Can the plan be accepted with the departures D1 and D2?

---

## Verdict

**Verdict**:

**Blockers**:

**Owner decision**:

**Waiver**:
