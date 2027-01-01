# Story `CVN-N019-EB-S01` — Prepare the evaluation of M0: loading evidence and packets

**Epic**: `CVN-N019-EB` — Evaluation: reference cases, grid, baseline, loading tests (proposed, `wp#323`, #12) · **wp**: `wp#324` · **Issue**: #13 · **State**: In specification

> Identifiers only (A0011): no tracker address or link. States and their criteria: `documentation/process/STORY_WORKFLOW.md`.

## Goal

Establish that the evaluation of A0003 can be run, before the skill is written.

## Scope

- In: the trials of a probe skill on `T1`; the check of a structural failure and a local defect; the decision on telemetry (A0013); the packets of the four cases, confirmed by the owner.
- Out: writing the skill (`CVN-N019-EB-S02`); the manifest, the rehearsal of both arms and any run on `R1` to `R3` (`CVN-N019-EB-S03`).

## Acceptance criteria

- [ ] On `T1`, a two-line probe skill shows that a skill of the owner loads in Cowork and that its loading record is reliable, points (a) to (c) of A0003. If not, the work stops and the protocol returns to the committee.
- [ ] On anonymised copies of a `T1` deck, one structural failure and one local defect are told apart, and removing the file properties keeps the layouts and the theme.
- [ ] The owner has decided whether the runs export telemetry, and A0013 is amended accordingly.
- [ ] The packets of `R1`, `R2`, `R3` and `T1` are complete, as confirmed by the owner, and stay outside the repository.
- [ ] No client name, figure, document or content of a case in the repository.
- [ ] The committee's `plan_review` is obtained before the implementation.

### Carried obligations

The three items of `documentation/process/CLAUDE_CODE_SESSIONS.md`, "The Story that prepares the evaluation of M0", are the first three criteria above.

## Sensitive paths expected

Yes, `documentation/process/COMMITTEE_CONTEXT.md` (A0013 changes): a committee `pr_review` is required at PR time (G5).

## Records

| Item | Value |
|---|---|
| Branch | `docs/cvn-n019-eb-s01-prepare-evaluation` |
| Plan dossier | `documentation/reviews/2027-01-01-CVN-N019-EB-S01-prepare-evaluation-plan.md` |
| Plan review | revision 1: `REJECTED`, session `97f01872` (`meeting#343`) |
| PR | |
| PR review | |
| Merged | |
