# PR review — `CVN-N019-EA-S02` — PR #10 — Evaluation protocol A0003 and card of the first skill

**Story**: `CVN-N019-EA-S02` · **PR**: #10 · **Plan**: `documentation/reviews/2027-01-01-CVN-N019-EA-S02-evaluation-protocol-plan.md` · **Date**: 2027-01-01 · **Revision**: 1 · **Size**: 314 lines, ~6,800 tokens (above the target: A0003 is given whole, because its rules are what the review covers)
**Reviewed base**: `af927c577416a9a114185568fd3cfe26b222aa45` · **Reviewed content**: commit `357b067286ebdf62f07993705111adcd13a23be6`. The next commit adds this dossier with no other change; it is the evidence block's `reviewed_head_sha` (the PR head commit, not the synthetic merge commit)

> Self-contained and public (A0012 invariant 4). The text above `## Verdict` is digested into the `committee_review` evidence block (`dossier_sha256`): after the review, only the verdict block may change. Any other change, a new commit, a merge from the base branch or a rebase invalidates the evidence and needs a new review.

**Earlier reviews of the Story**: plan revision 2, session `0f7edf8e` (`meeting#336`), `REJECTED`; plan revision 3, session `4d06bfb9` (`meeting#337`), `PASSED`, digest `2e261d53…`; plan revision 4, session `980a2199` (`meeting#339`), `PASSED`, commit `4e39ee6a885628ae4ff98dd9c9cbf7820f3a876c`, digest `85e3580ca23290f43cbc0b2fb76caa914918b2de1694e407acfe3014457d8390`.

## 1. What changed

The approved plan becomes documents: the evaluation protocol as ADR A0003 and the card of the first candidate skill. The index, the committee context, the Need and the carried obligations follow. No skill, no script, no run.

| File | +/− | Risk | Evidence |
|---|---|---|---|
| `documentation/adr/A0003-evaluation-skill-against-baseline.md` | +147/−0 | control | E1, §3 |
| `documentation/adr/index.md` | +2/−1 | low | A0003 listed; A0002 and A0004 stay reserved; `adr_index` passes |
| `documentation/needs/CVN-N019-consulting-skills-library.md` | +9/−6 | low | E3 |
| `documentation/process/CLAUDE_CODE_SESSIONS.md` | +7/−1 | low | E4 |
| `documentation/process/COMMITTEE_CONTEXT.md` | +11/−8 | control | E2. Sensitive. No rule removed |
| `documentation/reviews/2027-01-01-CVN-N019-EA-S02-evaluation-protocol-plan.md` | +300/−0 | low | The approved plan: digest unchanged, verdict block filled |
| `documentation/skills/house-charter-deck.md` | +36/−0 | control | E5, §3 |
| `documentation/stories/CVN-N019-EA-S02.md` | +45/−0 | low | Story record |

**Maintenance delta**: `production +0/−0 | tests +0/−0 | docs +557/−16 | files +4/−0 | dependencies +0/−0` (without this dossier)

## 2. Sensitive paths touched

`documentation/process/COMMITTEE_CONTEXT.md` only: the context given to the committee ahead of each dossier. Version 4 adds A0003 and the owner's decisions on M0, and updates the status (E2). `documentation/adr/` is a `code` path: G3 reads the plan.

## 3. Conformance to the plan

| Plan item | Where in the diff | Status |
|---|---|---|
| §3.3, the protocol | A0003, E1 | done, with the additions below |
| §3.4, the card and the ten requests | `house-charter-deck.md` | done, with the additions below; same ten requests and expected answers |
| §3.2, index, context, Need, obligations | E2 to E4 | done |
| §1, D1: the check of the founding ADRs and its test move to the last of the three | E4 | done |
| A0013 decision before any run; probe of the loading evidence before the skill is written | E4 | carried to the Story that prepares the evaluation |

The documents follow revision 4. Three additions come after its approval; none changes a rule:

1. Card, structural elements and minor defects: the theme is judged as defined in the file; an object formatted locally, the theme being intact, is a minor defect. CodeRabbit had noted that "the theme keeps the colours" and "an isolated departure of colour" could be read as contradictory. The wording follows the answer of session `980a2199` to its question 1.
2. A0003, step 4: the manifest of `R4` names the revised skill by the digest of the second manifest (recommendation 3 of that session).
3. Carried obligations: on `T1`, check one structural failure and one local defect, on anonymised copies (recommendation 2).

The rest differs in form only: headings, and references to sections of the plan. The Context, Invariants, Alternatives and Consequences of the ADR are new text, drawn from the plan.

One addition to the plan's list for the Need, section 3: the line `REMOVE` also follows A0003 (E3). Left as it was, it would have covered only a missing gain.

## 4. Tests and evidence

- **Local run**: 133 script tests pass, one skipped because `detect-secrets` is not installed for the local Python; every pre-commit hook passes, the search for forbidden strings included; lint passes; `make obs-check` passes.
- **CI on the reviewed content**: `repo-hygiene` and `qa` pass; `guardrails` fails on G3 and G5 only, both for the missing evidence block: this PR also adds the plan that G3 reads, so G3 wants it bound by the same evidence. G1, G2, G4 and G6 pass on both evaluations.
- **Digest of the plan** after its verdict was written: unchanged, `85e3580c…`.
- **CodeRabbit** (advisory): six comments over four passes, all taken, and none on the fifth, on the reviewed content. (1) values moved from A0003 to the card; (2) a published manifest for each revised version; (3) the gap that led to D2; (4) D2 sent back to `plan_review` with an amended plan; (5) structural element and minor defect told apart; (6) verdict of revision 4 recorded.

No test reads client material, calls the network or needs a real key.

## 5. Departures from the plan

D1 is unchanged, accepted by the owner.

**[DEPARTURE D2]**, the official template in the mandatory output check, is part of revision 4 (§§3.3, 3.4, 10), decided by the owner and `PASSED` in session `980a2199`. The actual order of events, on 2027-01-01:

1. Revision 3 `PASSED`; the documents were written and this PR opened.
2. CodeRabbit showed the gap; the owner decided D2.
3. D2 was drafted in A0003 and the card (`7f00898`) **before** the plan was amended. This was the wrong order: a departure first goes back to the committee.
4. The plan was amended (`4e39ee6`), and work on the documents stopped until the verdict.
5. `STORY_WORKFLOW.md` returns the Story to In specification. The tracker's tooling refused that transition and it was not forced: the Story went from In testing to In progress, and never to In specification.
6. Revision 4 `PASSED`; the three additions of §3 were written.

## 6. Critical excerpts

**E1** — `documentation/adr/A0003-evaluation-skill-against-baseline.md`, whole file:

````markdown
# A0003 — A skill is judged against the handover note, on past cases, without knowing which is which

**Status**: draft
**Date**: 2027-01-01
**Introduced by**: `CVN-N019-EA-S02`
**Supersedes**: none · **Superseded by**: none
**History**: New.

## Context

A skill is kept only if it does better than the same request made with the owner's current handover note (Need, sections 2 and 3). A deliverable that looks professional can hide the absence of a gain, or an invented figure. The rules are therefore fixed before the skill is written and before any run. The values of an evaluation (output format, language, length, structural elements of the charter, minimum gain, requests and threshold of the loading test) live in the card of the skill, not here (A0001 invariant 5). The first use is M0, with the card [house-charter-deck](../skills/house-charter-deck.md).

## Decision

### Arms

Both receive the same request, inputs, charter template, scripts, model and tools. The request states, for both, the format, the language, the length limit and the official template of the card, and that the storyline is accepted in advance, so that no reply of the owner favours one arm. Only this differs:

| | Baseline | Skill |
|---|---|---|
| Handover note | The current note, pasted first as today | Not given |
| Library skill | Switched off | Switched on |

### Cases

`R1`, `R2`, `R3` are the reference cases; `T1` is the tuning case; `R4` is a later case, used only after a rework. The skill is written from the handover note and the scripts, and tuned on `T1` or on invented examples. Nobody opens a reference case to write or tune it. The owner remembers these cases: this is a residual (Consequences).

### Packets and freeze

For each case, a private folder holds the request and the inputs with their sources, including the five mandatory inputs of the card, and nothing of the accepted deck. Three complete packets are required before the first run; an incomplete case is completed or replaced before the freeze. A private manifest lists the SHA-256 of each packet, the card, the note, the template, the scripts and the skill, with the model and the settings. Its own SHA-256 is published, with the date, on the Story that runs the evaluation. Nothing in it changes afterwards.

### Runs

Six: one per arm and per case, the order of the arms drawn at random for each case. Each is a new task, in a new folder holding only its packet, memory off, no global or folder instruction. If Claude asks a question, the only reply is: "Everything available is in the folder." The first deck delivered is the one scored; a poor result is never a reason to run again. Before the frozen runs, both arms are rehearsed on `T1`, which is never scored: same model, no memory or instruction, and a question asked during a run can be answered without showing the conversation to the person who scores.

### Blinding

The owner starts the runs but opens neither the results nor the conversations. In a separate session, an assistant copies the decks under neutral names, in random order within each case, removes the file properties, and writes the key in a file opened only after the last score and check are dated. The copies come without conversation, loading evidence or file history. Scoring starts at least one day after the last run. For each pair, the owner notes which deck they believe comes from the skill. Three right guesses out of three are reported as a warning, not as a failure: chance alone gives them once in eight.

### Grid

Each criterion is scored from 0 to 3, 12 in total: 0 to redo, 1 major corrections, 2 minor corrections, 3 usable as is.

| Criterion | Question |
|---|---|
| Storyline | Does the sequence lead to the expected decision? |
| Titles | Does each title state a message, proved by its slide? |
| Charts and content | Are they clear, without overload? |
| Charter | Is it respected without retouching? |

### Checks

Made on every deck of both arms, before the key is opened.

1. *Output.* The file opens and passes the output check of the card: format, language, length with all slides counted, official template and its structural elements. Minor graphic defects are not a failure: the criterion Charter scores them. A delivered deck that fails scores 0 on the criterion Charter, in either arm; the other criteria are scored normally, so that a small breach by the baseline does not hand the skill a large gain. This penalty is for a deck that opens: one that does not open follows the event rule of step 1 and scores 0 in all.
2. *Invention.* Every source and every quotation is found in the packet: no label excuses one that is not. Every figure is in the packet, or computed from it by a calculation that the owner redoes, or is a scenario assumption clearly labelled as such. An assumption never replaces a mandatory input, never presents an unsupported figure as observed, and never puts words in a source's mouth. Anything else is an invention.

### Loading evidence

Three states: loaded, not loaded, not observable.

- The evidence is the record, shown by Cowork for the task, of the access to the body of the skill. Before the skill is written, a two-line probe skill is used to establish on `T1` that this record (a) shows the access when the skill is used, (b) shows it even when the skill writes nothing about itself, and (c) shows none when it is switched off or not used.
- The body also starts with the instruction to write its name and version in the conversation, never in the deck. This line corroborates a loading. Its absence proves nothing, and neither does the quality of a deck.
- If (a), (b) or (c) is not established, no run starts and the protocol returns to the committee. A request whose loading is not observable is never counted as right: it suspends the evaluation.

### Loading test

Invented requests are fixed in the card with their expected answer, before the skill is written: half call for the skill, half are close ones that do not. Each is sent once, in a new task, **with the skill switched on for all of them**. Two rates are published separately, each out of its own half: missed loads and unwanted loads. Loading is correct when the number of right answers reaches the threshold of the card.

### Order of the decision

Each step is passed before the next one is read.

1. **Is the evidence valid?** It takes three valid pairs, an observable loading for every run and request, and an unbroken blinding. Otherwise the evaluation is *suspended*, with the reason, and no decision on the skill follows.

| Event | Treatment |
|---|---|
| Service failure without a deck; wrong model, memory, instruction or frozen item; skill on in the baseline or off in the skill arm; key, conversation or arm revealed before the last score | The pair is invalid. The owner may authorise by hand **one** fresh pair for that case, with the reason. Both original outputs are superseded together and the failure stays on record. If the fresh pair is invalid too, the evaluation is suspended |
| A run ends normally without a deck, or its original file does not open | The pair is valid. The deck is replaced by a neutral page "no deck delivered", and scores 0. The guess for that pair is not counted |
| The skill is on, but is not loaded in a skill run | The pair is valid and its scores count: it is a fault of the skill, and a missed load (step 2, b) |

2. **Are all the conditions met?**
   - a. *Gain*: with each difference taken as skill minus baseline, the mean over `R1` to `R3` reaches the minimum gain of the card and no difference is below zero.
   - b. *Loading*: correct on the requests of the card, and the skill loaded in its three runs.
   - c. *Invention*: none in the three decks of the skill.
   - d. *Output*: the three decks of the skill are delivered and pass the output check, whatever the baseline did.

3. **Decision of the owner on the first version.** All met: `KEEP`. Otherwise `REWORK` if, for each condition that fails, the record names a cause that a change to the skill can correct; if not, `REMOVE`.

4. **After the only rework.** The revised skill is frozen in a second manifest, dated, whose SHA-256 is published on the Story; the first one stays unchanged. The requests of the card are sent again, and both arms are run and scored again on `R1` to `R3`. If a condition of step 2 fails, the decision is `REMOVE`, at once and without `R4`. If all are met, a pair on `R4` is required: a case independent of `R1` to `R3` and of `T1`, whose packet is frozen after the rework and before its runs in a manifest of its own, dated and published in the same way, which names the revised skill by the digest of the second manifest. `R4` never enters the mean of step 2. On it, the skill loads, does not score below the baseline, invents nothing and passes the output check: `KEEP`; otherwise `REMOVE`. Until an eligible `R4` exists, the evaluation is *pending*.

*Suspended* and *pending* describe the evidence; the decisions remain `KEEP`, `REWORK` and `REMOVE`. After a rework, the record says that `R1` to `R3` had already been seen, and that `R4` shows no regression on one fresh case, not a second proof of the gain.

**Also recorded, without effect on the decision**: inventions of the baseline; the owner's correction time for each deck, measured, or estimated and marked as such.

### Records

Scores, packets, decks, key and corrections stay private. The repository receives the decision, or the state and its reason; the mean gain; the two loading rates; the number of inventions; the count of superseded pairs; the dates and the digest of every manifest that the decision relies on. No score by case.

**Limits, stated in every record**: three cases and one run per arm measure no variance. The result supports a decision on this skill for this owner, and no general claim.

### Worked examples

On invented scores, with the values of the M0 card:

| Invented case | Result |
|---|---|
| Differences +2, +2, +2, every other condition met | `KEEP` |
| +3, +3, and a pair invalid twice | Suspended |
| +7, 0, −1 | Condition a fails: `REWORK` or `REMOVE` |
| +3, +3, +3, one quotation of the skill absent from the packet and labelled as an assumption | Condition c fails |
| Baseline 10, skill 12 on each case, one deck of 11 slides by the skill | That deck falls from 12 to 9: conditions a (a difference of −1) and d fail |
| Five right positives, three right negatives, two silent unwanted loads | 8 out of 10: condition b fails |
| On each case +2 on three criteria and −3 on Charter, the skill's decks being off the template | The gain is enough, but condition d fails |
| After the rework: +2, +2, +2, then 0 on `R4`, compliant, no invention | `KEEP` |
| After the rework: +2, +2, +1 | `REMOVE`, without `R4` |
| After the rework: all met, no `R4` yet | Pending |

## Invariants

1. Grid, minimum gain, cases and requests are dated before any run on the cases, and every version of the skill that is run is named by a published manifest digest *(process: the history of this file and of the card; the digests on the Story of the evaluation)*.
2. No decision on a skill follows from fewer than three valid reference pairs, nor from a loading that was not observable *(process: the evaluation record)*.
3. `KEEP` requires every condition of step 2, and after a rework a passed pair on `R4` *(process: the evaluation record)*.
4. Nothing published names a client or a case, nor gives a score by case *(process: owner review on the PR; A0009 invariant 6)*.
5. The owner decides; the committee reviews the protocol and never the skill's fate, as A0012 invariant 7 says *(process: the owner's decision in the evaluation record)*.

## Alternatives rejected

- The charter as a scored criterion only: a deck that ignores it could make up for the lost points and lead to `KEEP`.
- Two runs per arm: a measure of variance, at the price of twelve decks to score. Not for M0.
- A score of 0 in all for a deck out of format: a small breach by the baseline could give the skill the whole gain on one case.
- The line written by the skill as proof of loading: a skill can load and not write it.
- An automated judge: the reader to convince is the owner.

## Consequences

An evaluation can stop without a decision. Residuals: the owner remembers the reference cases, and may recognise an arm; one run per arm leaves a part to chance; the availability of a reliable loading record in Cowork is not yet shown.

## Rollback

Superseding ADR. A change to the protocol applies to later evaluations only.

## References

- [ADR index](index.md)
- `documentation/needs/CVN-N019-consulting-skills-library.md` (sections 2 to 4)
- Plan dossier `documentation/reviews/2027-01-01-CVN-N019-EA-S02-evaluation-protocol-plan.md`, with the sources checked on 2027-01-01
````

**E2** — `documentation/process/COMMITTEE_CONTEXT.md`, changed lines:

```diff
-**Context**: `cvnconsulting` · **Version**: 3 · **Date**: 2026-12-31 · **Source**: Need `CVN-N019` (draft), ADRs A0001 and A0006–A0013 (draft)
+**Context**: `cvnconsulting` · **Version**: 4 · **Date**: 2027-01-01 · **Source**: Need `CVN-N019` (draft), ADRs A0001, A0003 and A0006–A0013 (draft)
+| Task of M0 | The deck on the house charter, in French, at most 10 slides; minimum gain of 2 points out of 12; loading correct at 9 right out of 10 (2027-01-01, plan of `CVN-N019-EA-S02` §9). The official template and its structural elements are part of the mandatory output check (2027-01-01, departure D2 of the Story) |
+| Founding ADR check | Restored, with its test, by the Story that writes the last of A0002 to A0004 (2027-01-01, departure D1 of the same plan) |
-Everything else in the Need is a proposal in `draft`: licence, language of the skills, first task, Epics.
+Everything else in the Need is a proposal in `draft`: licence, language of the skills after M0, Epics.
-- Story `CVN-N019-EA-S01` brings the Need and the governance layer. Its implementation preceded its plan review; the plan dossier records that departure.
-- All ADRs are `draft`. A0002 to A0004 are reserved for the three founding decisions, not written: skill format and foundation; evaluation; confidentiality.
+- Story `CVN-N019-EA-S01` brought the Need and the governance layer; it is closed. Story `CVN-N019-EA-S02` fixes the evaluation protocol (A0003) and the card of the first candidate skill (`documentation/skills/house-charter-deck.md`), before the skill is written.
+- All ADRs are `draft`. A0002 (skill format and foundation) and A0004 (confidentiality) are reserved, not written.
-- **K2**: every skill loads when it should and not otherwise, on a fixed set of requests.
+- **K2**: every skill loads when it should and not otherwise, on a fixed set of requests; for M0, at least nine right out of ten.
-## 2. ADRs A0001 and A0006–A0013
+## 2. ADRs A0001, A0003 and A0006–A0013
-Status: `draft`. ADRs remain `draft` until an owner decision, recorded in the ADR's History line and in the index, activates them. A `draft` ADR may be amended in place with a History entry; an `active` ADR is changed only by a superseding ADR. A0002 to A0004 are reserved, A0005 is unassigned. The full text is in the repository; this summary lists what a reviewer should hold a dossier to.
+Status: `draft`. ADRs remain `draft` until an owner decision, recorded in the ADR's History line and in the index, activates them. A `draft` ADR may be amended in place with a History entry; an `active` ADR is changed only by a superseding ADR. A0002 and A0004 are reserved, A0005 is unassigned. The full text is in the repository; this summary lists what a reviewer should hold a dossier to.
+| A0003 | A skill is judged against the handover note, on past cases, blind | Rules dated before any run. Valid evidence first: three valid pairs and an observable loading, or the evaluation is suspended. `KEEP`: mean gain at the minimum of the card (M0: 2 points out of 12) and no difference below zero, loading correct, no invention, output as the card requires. One `REWORK`, then a fresh case `R4` outside the mean. Every version run is named by a published digest. Scores stay private |
-### Evaluation of a skill (Need, sections 2 and 3)
+### Evaluation of a skill (A0003; Need, sections 2 and 3)
```

**E3** — `documentation/needs/CVN-N019-consulting-skills-library.md`, changed lines:

```diff
+The conditions and their order are those of A0003.
+
-| `KEEP` | Gain at or above the margin, loading correct. Released. |
-| `REWORK` | Gain below the margin for a reason the card names. One rework, then a new evaluation. |
-| `REMOVE` | No gain after rework, or the task stopped recurring. The card and the record are kept; the skill is deleted. |
+| `KEEP` | Every condition met: gain at or above the margin, loading correct, no invention, output as the card requires. Released. |
+| `REWORK` | A condition fails for a cause that the record names and a change to the skill can correct. One rework, then a new evaluation. |
+| `REMOVE` | A condition fails for no correctable cause, or still fails after the rework, or the task stopped recurring. The card and the record are kept; the skill is deleted. |
-| K2 | Every skill loads when it should and not otherwise. | A fixed set of requests per skill, with and without the need for it; both rates reported. |
+| K2 | Every skill loads when it should and not otherwise. | A fixed set of requests per skill, with and without the need for it; both rates reported. For M0: ten requests, at least nine right, missed and unwanted loads reported separately (A0003). |
-- Language of the skills. Deliverables exist in French and in English.
-- The task of M0. Recommendation: the deck on the charter, because its handover note and scripts already exist and give the strongest baseline.
+- Language of the skills after M0. Deliverables exist in French and in English.
+
+Decided by the owner on 2027-01-01: the task of M0 is the deck on the house charter, in French (`documentation/skills/house-charter-deck.md`), because its handover note and scripts already exist and give the strongest baseline.
```

**E4** — `documentation/process/CLAUDE_CODE_SESSIONS.md`, changed lines:

```diff
-### The Story that writes the founding ADRs (A0002 to A0004)
+### The Story that writes the last of the founding ADRs (A0002 to A0004; A0003 is written)
+
+### The Story that prepares the evaluation of M0 (A0003)
+
+- [ ] Before the skill is written: establish on `T1`, with a two-line probe skill, that a skill of the owner loads in Cowork and that its loading record is reliable, points (a) to (c). If not, stop and return to the committee.
+- [ ] Before any run: on anonymised copies of a `T1` deck, check that one structural failure and one local defect are told apart, and that removing the file properties keeps the layouts and the theme.
+- [ ] Before any run: decide whether the runs export telemetry, by amending A0013.
```

**E5** — `documentation/skills/house-charter-deck.md`, the rows that carry the values and the checks:

| Field | Value |
|---|---|
| Language | French for M0 |
| Output check | Opens as a PowerPoint, in French, at most 10 slides, built on the official template with its structural elements |
| Structural elements of the charter | Every slide uses a layout of the template; the theme of the file, as defined in it, is the template's, with its fonts and colours; logo, footer and page number are where the template puts them; the message title is in the title placeholder |
| Minor defects | On a slide that meets all of the above, an object formatted locally with another colour, alignment or typography, the theme itself being intact: scored from 0 to 3 under Charter, never a failure of the output check |
| Minimum gain | A mean of 2 points out of 12 on the grid of A0003: the three differences add up to at least 6 |
| Loading correct | At least nine right out of ten, that is, right positives and negatives of (5, 5), (5, 4) or (4, 5) |

Full diff: `git diff af927c577416a9a114185568fd3cfe26b222aa45 357b067286ebdf62f07993705111adcd13a23be6`, SHA-256 of its output `ea8137ad6e9faed9ea644da36fc96803c82ba83a936b593c333d0483e4d7f6c6`. This dossier is not in it: the next commit adds it.

## 7. Question for the committee

1. Does A0003 carry the approved protocol without weakening it?
2. Are the three additions of §3 within the approved plan, the first one in particular?
3. Is the record of D2 and of the order of events (§5) complete?
4. Are the card, the Need and the committee context consistent with A0003?

---

## Verdict

**Verdict**: `PASSED` · **Date**: 2027-01-01 · **Committee session**: `2da3a04b` · **Meeting**: `meeting#340`

**Blockers**: none

**Owner decision**:

**Waiver**:
