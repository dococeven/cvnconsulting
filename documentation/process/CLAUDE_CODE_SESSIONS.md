# Claude Code sessions

Prompts to start the next Stories, and the obligations each later Story carries from the plan of `CVN-N019-EA-S01` (`documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md`) and from the ADRs. Replace `<n>` and dates with the values the owner gives. Each prompt is self-contained.

## Before the first session (owner)

1. The tracker project `cvnconsulting` exists, with the Need `CVN-N019`, its Epics and the bootstrap Story as work packages, and the versions M0 to M3 (`documentation/process/GOVERNANCE_TOOLING.md`, tracker-side checklist).
2. After the PR of `CVN-N019-EA-S01` merges: apply `documentation/process/GITHUB_SETUP.md` and record the evidence on the Story's issue.
3. On each clone that runs governance targets: `.governance.mk`, `.forbidden-strings`, `make hooks`.
4. `make obs-check` passes. No skill runs until it does.

## Carried obligations

Copy each list into the Story when it is created and into its plan dossier as acceptance criteria. Every item is planned, not executed.

### First PR after the bootstrap

- [x] `scripts/tests/test_gate_compatibility.py`: replace `git rev-parse HEAD` by the full SHA of the commit that brought the bootstrap PR to `main` (`be08dff37ba1903fd1214a3bf45e39d44d6681d1`).

### The Story that writes the last of the founding ADRs (A0002 to A0004; A0003 is written)

- [ ] Restore in `scripts/hygiene.py` the check that the founding ADRs exist, with its test.

### The Story that prepares the evaluation of M0 (A0003)

- [ ] Before the skill is written: establish on `T1`, with a two-line probe skill, that a skill of the owner loads in Cowork and that its loading record is reliable, points (a) to (c). If not, stop and return to the committee.
- [ ] Before any run: on anonymised copies of a `T1` deck, check that one structural failure and one local defect are told apart, and that removing the file properties keeps the layouts and the theme.
- [ ] Before any run: decide whether the runs export telemetry, by amending A0013.
