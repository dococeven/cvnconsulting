# Story `CVN-N019-EA-S01` — Need and governance layer of the repository

**Epic**: `CVN-N019-EA` — Initialisation, governance and foundation (proposed, `wp#320`, #4) · **wp**: `wp#321` · **Issue**: #2 · **State**: Closed

> Identifiers only (A0011): no tracker address or link. States and their criteria: `documentation/process/STORY_WORKFLOW.md`.

## Goal

Give the new, public cvnconsulting repository the governance layer of the owner's other governed repositories, adapted to a library of Claude skills, together with its Need. No skill of the library and no application code.

## Scope

- In: the Need `CVN-N019`; the governance layer cloned from `cvntradeAg` and adapted (ADRs A0001 and A0006–A0013, guardrails, CI, hooks, Claude Code settings and skills, process documents, templates).
- Out: the three founding ADRs A0002–A0004, the Epic documents and the evaluation protocol (later Stories, not created); the GitHub settings (the owner, after merge); the licence (the owner).

## Acceptance criteria

- [x] The script tests and every `repo-hygiene` check pass, locally and in CI.
- [x] The ADR index equals the set of ADR files; all ADRs are `draft`.
- [x] No business decision, Story or exception of another project remains in the ADRs, the committee context or the process documents.
- [x] No client material, host, key or private string in the repository; the forbidden-strings check has run.
- [x] The committee's `plan_review` and `pr_review` are obtained; the evidence block matches the PR's head.
- [x] The five conditions of the bootstrap exception (`documentation/process/GITHUB_SETUP.md`) hold and are recorded on the issue.

## Sensitive paths expected

Yes: a committee `pr_review` is required (G5).

## Records

| Item | Value |
|---|---|
| Branch | `chore/cvn-n019-ea-s01-bootstrap` |
| Plan dossier | `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md` |
| Plan review | revision 4: `REJECTED`, session `4b45fd97` (`meeting#319`); revision 5: `PASSED`, session `996dd812` (`meeting#320`) |
| PR | #1 |
| PR review | `PASSED`, session `9be92727` (`meeting#323`) |
| Merged | 2026-12-31, commit `be08dff37ba1903fd1214a3bf45e39d44d6681d1`. **Departure from A0010, invariant 1**: a merge commit instead of a squash merge. Its tree is that of the PR's final head, `d199b3cb98c58e01e09c25404750af4abb66a945` |
| After the merge | the compatibility test is pinned to that commit by PR #5 (`pr_review` `PASSED`, session `bd33122d`, `meeting#324`); the GitHub settings are applied and recorded on issue #2 |
