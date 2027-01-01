# Plan — `CVN-N019-EA-S02` — Evaluation protocol and skill card for M0: the deck on the house charter

**Story**: `CVN-N019-EA-S02` (Epic A — Initialisation, governance and foundation, proposed) · **wp**: `wp#322` · **Issue**: #9 · **Date**: 2027-01-01 · **Revision**: 4

> Self-contained and public: nothing that may not be sent to an external model provider (A0012 invariant 4). No host, key, client material, personal data or content of a private repository. Every departure is marked **[DEPARTURE Dn]** and listed in §10.
>
> **History.** Revision 1: first version, never submitted. Revision 2, the first one submitted: the owner's decisions on Q1 to Q3 (§9); how loading is observed, its two error rates, and a new case after a rework (§3.3). `REJECTED`, manual session `0f7edf8e` (`meeting#336`). Revision 3 answers its four blockers: `PASSED`, manual session `4d06bfb9` (`meeting#337`). Revision 4 amends the approved plan during the implementation: departure D2, and the points of §12.

## 1. Goal and scope

**Context.** cvnconsulting is a public repository for a library of Claude skills serving the owner's consulting practice. A skill is kept only if it beats, on past cases, the same request made with the owner's current handover note (the baseline). Milestone M0 tests one skill at the lowest cost and may end the project. No skill exists yet.

**This Story** fixes how that first skill is judged, before it is written: the evaluation protocol, as ADR A0003, and the card of the candidate skill, the deck on the house charter.

**In scope.**
- ADR A0003, evaluation (§3.3), with its index and committee context updates.
- The skill card (§3.4).
- The Need: the task of M0 and its language are no longer open.

**Exit.** A0003 and the card are on `main`; grid, margin and decision rules are dated before any run.

**Out of scope.**
- Writing the skill; preparing the private cases; any run: later Stories.
- A0002 (skill format, foundation) and A0004 (confidentiality): later Stories.
- Any script. The protocol is a procedure followed by hand, for six decks.

**Carried obligations.** The obligation "restore in `scripts/hygiene.py` the check that the founding ADRs exist" belongs to the Story that writes A0002 to A0004. This Story writes A0003 only: **[DEPARTURE D1]**, the obligation moves to the Story that writes the last of the three, because the check would fail while A0002 and A0004 are missing.

## 2. Verified facts

**Confirmed (checked on 2027-01-01):**
1. Claude decides to load a skill from its `name` and `description`, present from the start; the body is read only once the skill is triggered (<https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview>). Loading is therefore tested apart from the quality of the output.
2. The vendor's guidance asks for a baseline measured without the skill and at least three evaluations, and says that no built-in way to run them exists (<https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices>).
3. A skill can be switched off individually, and is then not available to Claude (<https://support.claude.com/en/articles/12512180-using-skills-in-claude>).
4. In Cowork, a task can start from the memory of earlier chats; "Memory" can be turned off before the first message. Global instructions apply to every session, and folder instructions to a selected folder (<https://support.claude.com/en/articles/13345190-get-started-with-cowork>). Left as they are, they could give the baseline the skill's rules, or the reverse.

**Stated by the owner (2027-01-01):**
5. The deck on the house charter came up at least three times in the last twelve months. Three complete cases exist (request, inputs, accepted deck), and a fourth past deck, distinct from them.
6. These decks are produced today in Cowork, with a handover note and scripts.
7. The data of these cases may be processed by Claude as they are.
8. The card was accepted on its main points: at most 10 slides, French, a minimum gain of 2 points out of 12.

**Could not verify** (each with a stop rule):
- That a skill uploaded by the owner loads in Cowork: the pages say so for shared skills and plugins only.
- That Cowork shows a reliable record of the access to the body of a skill (§3.3, Loading evidence). Both points are tried with a two-line probe skill on the tuning case, before the skill is written; if one fails, no run starts and the protocol returns to the committee.
- That Cowork shows and lets the owner choose the exact model. If both arms cannot be shown to use the same model, no run starts.

## 3. Approach

### 3.1 Order of work on the branch `docs/cvn-n019-ea-s02-evaluation-protocol`

1. This dossier, then its `plan_review`.
2. After `PASSED`: the files of §3.2, in one PR, with a `pr_review` (sensitive path).
3. The PR is merged by the owner. Nothing runs in this Story.

### 3.2 File list

| File | Content |
|---|---|
| `documentation/adr/A0003-evaluation-skill-against-baseline.md` | The protocol of §3.3, `draft` |
| `documentation/skills/house-charter-deck.md` | The card of §3.4 |
| `documentation/adr/index.md` | A0003 listed; A0002 and A0004 still reserved |
| `documentation/process/COMMITTEE_CONTEXT.md` | Version 4: A0003, and the owner's decisions on M0 (sensitive) |
| `documentation/process/CLAUDE_CODE_SESSIONS.md` | The obligation of D1, check **and** test; new obligations for the Story that runs the evaluation: probe of the loading evidence on `T1` before the skill is written, decision on run telemetry (A0013) before any run |
| `documentation/needs/CVN-N019-consulting-skills-library.md` | Section 3: the three decisions refer to A0003, and `REWORK` covers any failed condition with a named, correctable cause, no longer the gain alone. Section 4, K2: for M0, at least 9 right out of 10, missed and unwanted loads reported separately. Section 6: task of M0 decided, French for M0 |
| `documentation/stories/CVN-N019-EA-S02.md` | The Story |

### 3.3 The protocol (content of A0003)

The values (output format, language, length, structural elements of the charter, minimum gain, requests and threshold of the loading test) live in the card, as A0001 invariant 5 requires; A0003 refers to them.

#### Arms

Both receive the same request, inputs, charter template, scripts, model and tools. The request states, for both, the format, the language, the length limit and the official template of the card, and that the storyline is accepted in advance, so that no reply of the owner favours one arm. Only this differs:

| | Baseline | Skill |
|---|---|---|
| Handover note | The current note, pasted first as today | Not given |
| Library skill | Switched off | Switched on |

#### Cases

`R1`, `R2`, `R3` are the reference cases; `T1` is the tuning case; `R4` is a later case, used only after a rework. The skill is written from the handover note and the scripts, and tuned on `T1` or on invented examples. Nobody opens a reference case to write or tune it. The owner remembers these cases: this is a residual (§6, R3).

#### Packets and freeze

For each case, a private folder holds the request and the inputs with their sources, including the five mandatory inputs of the card, and nothing of the accepted deck. Three complete packets are required before the first run; an incomplete case is completed or replaced before the freeze. A private manifest lists the SHA-256 of each packet, the card, the note, the template, the scripts and the skill, with the model and the settings. Its own SHA-256 is published, with the date, on the Story that runs the evaluation. Nothing in it changes afterwards.

#### Runs

Six: one per arm and per case, the order of the arms drawn at random for each case. Each is a new task, in a new folder holding only its packet, memory off, no global or folder instruction. If Claude asks a question, the only reply is: "Everything available is in the folder." The first deck delivered is the one scored; a poor result is never a reason to run again. Before the frozen runs, both arms are rehearsed on `T1`, which is never scored: same model, no memory or instruction, and a question asked during a run can be answered without showing the conversation to the person who scores.

#### Blinding

The owner starts the runs but opens neither the results nor the conversations. In a separate session, an assistant copies the decks under neutral names, in random order within each case, removes the file properties, and writes the key in a file opened only after the last score and check are dated. The copies come without conversation, loading evidence or file history. Scoring starts at least one day after the last run. For each pair, the owner notes which deck they believe comes from the skill. Three right guesses out of three are reported as a warning, not as a failure: chance alone gives them once in eight.

#### Grid

Each criterion is scored from 0 to 3, 12 in total: 0 to redo, 1 major corrections, 2 minor corrections, 3 usable as is.

| Criterion | Question |
|---|---|
| Storyline | Does the sequence lead to the expected decision? |
| Titles | Does each title state a message, proved by its slide? |
| Charts and content | Are they clear, without overload? |
| Charter | Is it respected without retouching? |

#### Checks

Made on every deck of both arms, before the key is opened.

1. *Output.* The file opens and passes the output check of the card: format, language, length with all slides counted, official template and its structural elements. Minor graphic defects are not a failure: the criterion Charter scores them. A delivered deck that fails scores 0 on the criterion Charter, in either arm; the other criteria are scored normally, so that a small breach by the baseline does not hand the skill a large gain. This penalty is for a deck that opens: one that does not open follows the event rule of step 1 and scores 0 in all.
2. *Invention.* Every source and every quotation is found in the packet: no label excuses one that is not. Every figure is in the packet, or computed from it by a calculation that the owner redoes, or is a scenario assumption clearly labelled as such. An assumption never replaces a mandatory input, never presents an unsupported figure as observed, and never puts words in a source's mouth. Anything else is an invention.

#### Loading evidence

Three states: loaded, not loaded, not observable.

- The evidence is the record, shown by Cowork for the task, of the access to the body of the skill. Before the skill is written, a two-line probe skill is used to establish on `T1` that this record (a) shows the access when the skill is used, (b) shows it even when the skill writes nothing about itself, and (c) shows none when it is switched off or not used.
- The body also starts with the instruction to write its name and version in the conversation, never in the deck. This line corroborates a loading. Its absence proves nothing, and neither does the quality of a deck.
- If (a), (b) or (c) is not established, no run starts and the protocol returns to the committee. A request whose loading is not observable is never counted as right: it suspends the evaluation.

#### Loading test

Invented requests are fixed in the card with their expected answer, before the skill is written: half call for the skill, half are close ones that do not. Each is sent once, in a new task, **with the skill switched on for all of them**. Two rates are published separately, each out of its own half: missed loads and unwanted loads. Loading is correct when the number of right answers reaches the threshold of the card.

#### Order of the decision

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

4. **After the only rework.** The revised skill is frozen in a second manifest, dated, whose SHA-256 is published on the Story; the first one stays unchanged. The requests of the card are sent again, and both arms are run and scored again on `R1` to `R3`. If a condition of step 2 fails, the decision is `REMOVE`, at once and without `R4`. If all are met, a pair on `R4` is required: a case independent of `R1` to `R3` and of `T1`, whose packet is frozen after the rework and before its runs in a manifest of its own, dated and published in the same way, which names the revised skill. `R4` never enters the mean of step 2. On it, the skill loads, does not score below the baseline, invents nothing and passes the output check: `KEEP`; otherwise `REMOVE`. Until an eligible `R4` exists, the evaluation is *pending*.

*Suspended* and *pending* describe the evidence; the decisions remain `KEEP`, `REWORK` and `REMOVE`. After a rework, the record says that `R1` to `R3` had already been seen, and that `R4` shows no regression on one fresh case, not a second proof of the gain.

**Also recorded, without effect on the decision**: inventions of the baseline; the owner's correction time for each deck, measured, or estimated and marked as such.

#### Records

Scores, packets, decks, key and corrections stay private. The repository receives the decision, or the state and its reason; the mean gain; the two loading rates; the number of inventions; the count of superseded pairs; the dates and the digest of every manifest that the decision relies on. No score by case.

**Limits, stated in every record**: three cases and one run per arm measure no variance. The result supports a decision on this skill for this owner, and no general claim.

### 3.4 The card (content of `house-charter-deck.md`)

| Field | Value |
|---|---|
| Task | Turn a request and its data into a short deck, ready for the owner's review |
| Loads when | The owner asks for a deck, a presentation or slides. A request that names no charter means the house charter |
| Does not load when | The request is a note, a written summary, the review of an existing deck, or a deck on a client's charter |
| Mandatory inputs | Audience; expected decision; main message; data; source of each data item |
| Missing input | The skill stops with a question; an assumption never replaces it. It never invents a figure, a source or a quotation (A0007) |
| Step 1 | A storyline with one message title per slide, submitted to the owner; the request may accept it in advance |
| Step 2 | A PowerPoint file on the house charter, at most 10 slides |
| Language | French for M0 |
| Output check | Opens as a PowerPoint, in French, at most 10 slides, built on the official template with its structural elements |
| Structural elements of the charter | Every slide uses a layout of the template; the theme keeps the template's fonts and colours; logo, footer and page number are where the template puts them; the message title is in the title placeholder |
| Minor defects | An isolated departure of colour, alignment or typography: scored from 0 to 3 under Charter, never a failure of the output check |
| Loading line | The skill's name and version, written first in the conversation, never in the deck. It corroborates a loading, no more |
| Reference cases | `R1`, `R2`, `R3`; tuning case `T1`. Private, outside the working tree |
| Minimum gain | A mean of 2 points out of 12 on the grid of A0003: the three differences add up to at least 6 |
| Loading correct | At least nine right out of ten, that is, right positives and negatives of (5, 5), (5, 4) or (4, 5) |
| Merged candidates of the pool | Storyline Builder, Slide Deck Builder, Chart Selection |

Loading test. Ten invented requests, in French as they are sent, fixed on 2027-01-01 before the skill is written:

| Must load | Must not load |
|---|---|
| « Prépare un deck de 8 slides pour le comité de direction : il doit décider du lancement du pilote. » | « Rédige une note de cadrage de deux pages. » |
| « Fais-moi une présentation à ma charte à partir de ces notes. » | « Résume ce rapport en dix lignes pour la direction. » |
| « Transforme cette analyse en slides, à la charte maison. » | « Relis ce deck et signale les incohérences. » |
| « J'ai besoin d'un support PowerPoint pour la restitution de jeudi. » | « Fais ce deck avec le modèle PowerPoint du client, pas le mien. » |
| « Construis la storyline puis les slides de ce diagnostic. » | « Combien de slides faut-il pour une présentation de vingt minutes ? » |

The card is one Markdown page reviewed by the owner. Its fields are not declared a general format: that is A0002's subject, with the strict validation that A0007 invariant 2 requires from the Story defining the format. The input and output checks of this card apply at once.

## 4. ADR check

- **New**: A0003, `draft`, number reserved for it. **Changed**: none.
- **A0007**: a missing input, an incomplete packet or a failed run stops with a reason; nothing is filled.
- **A0008, A0009**: scores and cases stay private; only an aggregate is published, naming no client and no case.
- **A0012**: the committee reviews this protocol; it does not decide on the skill.

## 5. Dependencies

None.

## 6. Risks and rollback

| # | Risk | Mitigation |
|---|---|---|
| R1 | The owner recognises an arm | Neutral copies, delay. A revealed arm makes the pair invalid; perfect guesses are reported |
| R2 | One run per arm: luck decides | No case may regress, and the gain must reach 2 points. Accepted for M0: two runs would mean twelve decks to score |
| R3 | The skill fits the reference cases | Written from the note, tuned on `T1`; the owner's memory of the cases remains |
| R4 | Memory or instructions contaminate an arm | New task and folder, memory off, no instruction; checked on `T1` |
| R5 | The product changes between two runs | The two runs of a pair on the same day; model and date recorded for each |
| R6 | Client material enters the repository | Private folders outside the working tree; `private_files`, forbidden-strings hook, owner review |

**Rollback.** A PR that removes A0003 and the card. Nothing depends on them yet.

## 7. Test plan

1. No script changes, so no new test. The existing checks apply: `adr_index` fails if A0003 is missing from the index; G4 fails if the index or the committee context is not updated.
2. In the later Story, before the skill is written: the probe of the loading evidence, points (a) to (c) of §3.3. Before the frozen runs: one rehearsal of both arms on `T1`, with the same model and no memory or instruction. `T1` is never scored.
3. Decision rules, worked by hand in A0003 on invented scores:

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

No test reads client material, calls the network or needs a real key.

## 8. Success criteria

- [ ] A0003 states the baseline, the blind scoring, the margin and the three decisions; it is in the index and the committee context.
- [ ] The card states loading, inputs, output, grid and minimum gain as the owner accepted them.
- [ ] Grid, margin and the identifiers of the reference cases are dated before any run.
- [ ] No client name, figure, document or content of a reference case in the repository.
- [ ] The ten requests and their expected answers are dated before the skill is written.
- [ ] The `plan_review` is obtained before the implementation.

**Sensitive paths**: yes (`COMMITTEE_CONTEXT.md`): the PR needs a committee `pr_review` and the `committee_review` evidence block (G5).

## 9. Questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | The storyline is accepted in advance, in the request, instead of by a reply during the run. Agreed? | Yes: reading it would reveal the arm |
| Q2 | Is loading correct with nine right out of ten? | Yes |
| Q3 | Is D1 accepted? | Yes |

**Owner's decision, 2027-01-01.** Q1, Q2 and Q3 are accepted, including D1 until the Story that writes the last of the three founding ADRs. The wording in revision 2 came from a reviewer's draft that the owner had forwarded; asked directly after session `0f7edf8e`, the owner confirmed the three decisions personally on the same day. They also asked that the protocol state how loading is observed and that the two kinds of triggering errors be published separately (§3.3).

**Owner's decision on D2, 2027-01-01**, after session `4d06bfb9`. Asked directly, the owner confirmed the rule personally, chose the four structural elements (§3.4), and kept the thresholds unchanged.

## 10. Departures

| # | Departure | Where |
|---|---|---|
| D1 | **[DEPARTURE D1]** The check that the founding ADRs exist is not restored here; it moves to the Story that writes the last of A0002 to A0004 | §1 |
| D2 | **[DEPARTURE D2]** From revision 3, approved: the mandatory output check also covers the official template and its structural elements, for both arms. The consequences are those approved for format, language and length: 0 on Charter in either arm, and condition d bars `KEEP` for the skill | §3.3, §3.4 |

## 11. Question for the committee

This review is differential: it covers the changes of §12. The answers of sessions `0f7edf8e` and `4d06bfb9` are inherited for unchanged content.

1. Is D2 acceptable, and is the line between a structural element and a minor defect clear enough to be applied before the key is opened?
2. Do the values in the card, with A0003 referring to them, keep the approved rules unchanged?
3. Do the manifests of step 4 identify every version that a decision relies on?

## 12. Changes since revision 3

Previous review: session `4d06bfb9`, `PASSED`; commit `5449ae84de10328d720a10b77471f3b17aa0a234`; dossier SHA-256 `2e261d539af31d6a2b11ce1f5b828ee071fd46329d55a16bfa98d6c787813c84`. B1 to B4 of session `0f7edf8e` were closed there. The changes come from that session's recommendations and from the advisory review of PR #10, where the documents of §3.2 are already drafted; the PR waits for this verdict, then for its own `pr_review`.

| Change | Origin | Effect on the rules |
|---|---|---|
| **D2**: official template and structural elements in the output check; list in the card; minor defects still scored | PR #10: with Charter as a scored criterion only, −3 on it and +2 on each other criterion leave a gain of 3 on each case, and a skill that ignores the charter could be kept | One condition more for `KEEP` |
| Step 4 and Records: the revised skill and the packet of `R4` each have a dated manifest with a published digest; the first is unchanged | PR #10: they were frozen without a named record | None: the freeze is now traceable |
| The values move to the card; the card joins the first manifest | PR #10, A0001 invariant 5 | None: 2 points out of 12, a sum of at least 6, nine right out of ten |
| Example: the quotation is absent from the packet | Session `4d06bfb9` | None |
| Card: a request that names no charter means the house charter | Session `4d06bfb9` | None: same requests, same expected answers |
| A file that does not open scores 0 in all, before the penalty on Charter; the rehearsal on `T1` checks that a question can be answered without showing the conversation to the person who scores | Session `4d06bfb9` | None |

The size exceeds the budget of a plan (5,000 tokens) because the protocol is given in full: its rules are what the committee reviews, and G3 reads one complete plan.

---

## Verdict

**Verdict**: `PASSED` · **Date**: 2027-01-01 · **Committee session**: `980a2199` · **Meeting**: `meeting#339`

**Blockers**: none

**Owner decision**: Q1, Q2, Q3, D1 and D2 accepted (§9).

**Waiver**:
