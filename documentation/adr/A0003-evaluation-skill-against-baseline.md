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
