# Claude Code sessions

Prompts to start the next Stories, and the obligations each later Story carries from the plan of `CVN-N019-EA-S01` (to come) and from the ADRs. Replace `<n>` and dates with the values the owner gives. Each prompt is self-contained.

## Before the first session (owner)

1. The tracker project `cvnconsulting` exists, with the Need `CVN-N019`, its Epics and the bootstrap Story as work packages, and the versions M0 to M3 (`documentation/process/GOVERNANCE_TOOLING.md`, tracker-side checklist).
2. After the PR of `CVN-N019-EA-S01` merges: apply `documentation/process/GITHUB_SETUP.md` and record the evidence on the Story's issue.
3. On each clone that runs governance targets: `.governance.mk`, `.forbidden-strings`, `make hooks`.
4. `make obs-check` passes. No skill runs until it does.

## Carried obligations

Copy each list into the Story when it is created and into its plan dossier as acceptance criteria. Every item is planned, not executed.

### `CVN-N019-EA-S01`, the bootstrap (owner's decisions)

The governance layer was cloned from `cvntradeAg` on 2026-12-31. The commands, CI, pre-commit hooks and guardrail policy were reduced to what this repository holds: no `src/`, no `tests/`, one development dependency. The plan of the bootstrap Story confirms those reductions and decides what is left:

- `scripts/tests/test_gate_compatibility.py`: pinned to the bootstrap commit of `cvntradeAg`, so it fails here; to pin to this repository's bootstrap commit once it exists. The `repo-hygiene` job no longer fetches the full history that this test needs.
- The founding ADR check of `scripts/hygiene.py` was removed with the laboratory's ADRs; to restore when the three founding ADRs of the Need, section 6, are written (A0002 to A0004 are reserved for them).
- `pyproject.toml`: the banned imports cite ADRs of the laboratory.
- The text of the ADRs A0006 to A0013, `SECURITY.md`, `COMMITTEE_CONTEXT.md`, `observability/README.md`, `env.example`, the templates and the hand-written blocks of `.coderabbit.yaml`: still worded for the laboratory (market data, registry, judge). Some History lines name Stories of `CVN-N019` that do not exist: the renaming was mechanical.
- The licence: none yet (Need, section 6).
