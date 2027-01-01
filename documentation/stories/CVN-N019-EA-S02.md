# Story `CVN-N019-EA-S02` — Evaluation protocol and skill card for M0: the deck on the house charter

**Epic**: `CVN-N019-EA` — Initialisation, governance and foundation (proposed, `wp#320`, #4) · **wp**: `wp#322` · **Issue**: #9 · **State**: Closed

> Identifiers only (A0011): no tracker address or link. States and their criteria: `documentation/process/STORY_WORKFLOW.md`.

## Goal

Fix, before any run, how the first skill of the library is judged (M0): the evaluation protocol as an ADR, and the card of the candidate skill, the deck on the house charter.

## Scope

- In: ADR A0003 (evaluation); the skill card; the index, the committee context and the Need updated accordingly.
- Out: writing the skill, preparing the cases, running the evaluation, A0002 and A0004 (later Stories, not created).

## Acceptance criteria

- [x] The ADR on evaluation (A0003) states the baseline, the blind scoring, the margin and the three decisions, and is listed in the index and the committee context.
- [x] The skill card states when the skill loads and when it does not, its inputs, its output, its grid and its minimum gain, as validated by the owner.
- [x] Grid, margin and the identifiers of the three reference cases are dated before any run on those cases.
- [x] No client name, figure, document or content of a reference case in the repository.
- [x] The committee's `plan_review` is obtained before the implementation. Met for revision 3; departure D2 was drafted before its own review, `PASSED` before the `pr_review` (see below).

### Carried obligations

None taken here: the check that the founding ADRs exist moves to the Story that writes the last of A0002 to A0004 (departure D1 of the plan).

## Departure from the approved plan

**D2**, decided by the owner on 2027-01-01, after the `PASSED` verdict of the plan: the mandatory output check also covers the official template and its structural elements, for both arms, with the consequences already set for the other breaches of format. Minor graphic defects stay scored. The thresholds do not change. Submitted to the committee as revision 4 of the plan (§10), before the `pr_review`. `STORY_WORKFLOW.md` returns the Story to In specification; the tracker's tooling refuses that transition, so the Story waited in In progress. D2 was drafted in the documents before the plan was amended; revision 4 then `PASSED` in session `980a2199` (`meeting#339`), before the `pr_review`.

## Sensitive paths expected

Yes, `documentation/process/COMMITTEE_CONTEXT.md`: a committee `pr_review` is required at PR time (G5).

## Records

| Item | Value |
|---|---|
| Branch | `docs/cvn-n019-ea-s02-evaluation-protocol` |
| Plan dossier | `documentation/reviews/2027-01-01-CVN-N019-EA-S02-evaluation-protocol-plan.md` |
| Plan review | revision 2: `REJECTED`, session `0f7edf8e` (`meeting#336`); revision 3: `PASSED`, session `4d06bfb9` (`meeting#337`); revision 4: `PASSED`, session `980a2199` (`meeting#339`) |
| PR | #10 |
| PR review | `PASSED`, session `2da3a04b` (`meeting#340`) |
| Merged | 2027-01-01, squash commit `8e3e44f0104b6f4f273f53ea9780efca1bc09036`. Its tree is that of the PR's final head, `3c8356520ebe95c935454f6d5fddbaaf5fb8cad1` |
| After the merge | nothing to apply; the obligations for later Stories are in `documentation/process/CLAUDE_CODE_SESSIONS.md` |
