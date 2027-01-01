# Plan — `CVN-N019-EA-S02` — Evaluation protocol and skill card for M0: the deck on the house charter

**Story**: `CVN-N019-EA-S02` (Epic A — Initialisation, governance and foundation, proposed) · **wp**: `wp#322` · **Issue**: #9 · **Date**: 2027-01-01 · **Revision**: 3

> Self-contained and public: nothing that may not be sent to an external model provider (A0012 invariant 4). No host, key, client material, personal data or content of a private repository. Every departure is marked **[DEPARTURE Dn]** and listed in §10.
>
> **History.** Revision 1: first version, never submitted. Revision 2, the first one submitted: the owner's decisions on Q1 to Q3 (§9); how loading is observed, its two error rates, and a new case after a rework (§3.3). `REJECTED`, manual session `0f7edf8e` (`meeting#336`). Revision 3 answers its four blockers (§12).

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

**Arms.** Both receive the same request, inputs, charter template, scripts, model and tools. The request states, for both, the format (PowerPoint), the language (French), the limit of 10 slides, and that the storyline is accepted in advance, so that no reply of the owner favours one arm. Only this differs:

| | Baseline | Skill |
|---|---|---|
| Handover note | The current note, pasted first as today | Not given |
| Library skill | Switched off | Switched on |

**Cases.** `R1`, `R2`, `R3` are the reference cases; `T1` is the tuning case; `R4` is a later case, used only after a rework. The skill is written from the handover note and the scripts, and tuned on `T1` or on invented examples. Nobody opens a reference case to write or tune it. The owner remembers these cases: this is a residual (§6, R3).

**Packets and freeze.** For each case, a private folder holds the request and the inputs with their sources, including the five mandatory inputs of the card, and nothing of the accepted deck. Three complete packets are required before the first run; an incomplete case is completed or replaced before the freeze. A private manifest lists the SHA-256 of each packet, the note, the template, the scripts and the skill, with the model and the settings. Its own SHA-256 is published, with the date, on the Story that runs the evaluation. Nothing in it changes afterwards.

**Runs.** Six: one per arm and per case, the order of the arms drawn at random for each case. Each is a new task, in a new folder holding only its packet, memory off, no global or folder instruction. If Claude asks a question, the only reply is: "Everything available is in the folder." The first deck delivered is the one scored; a poor result is never a reason to run again.

**Blinding.** The owner starts the runs but opens neither the results nor the conversations. In a separate session, an assistant copies the decks under neutral names, in random order within each case, removes the file properties, and writes the key in a file opened only after the last score and check are dated. The copies come without conversation, loading evidence or file history. Scoring starts at least one day after the last run. For each pair, the owner notes which deck they believe comes from the skill. Three right guesses out of three are reported as a warning, not as a failure: chance alone gives them once in eight.

**Grid.** Each criterion is scored from 0 to 3, 12 in total: 0 to redo, 1 major corrections, 2 minor corrections, 3 usable as is.

| Criterion | Question |
|---|---|
| Storyline | Does the sequence lead to the expected decision? |
| Titles | Does each title state a message, proved by its slide? |
| Charts and content | Are they clear, without overload? |
| Charter | Is it respected without retouching? |

**Checks made on every deck of both arms, before the key is opened.**

1. *Output.* The file opens as a PowerPoint, is in French and has at most 10 slides, all slides counted. A delivered deck that fails scores 0 on the criterion Charter, in either arm; the other criteria are scored normally, so that a small breach by the baseline does not hand the skill a large gain.
2. *Invention.* Every source and every quotation is found in the packet: no label excuses one that is not. Every figure is in the packet, or computed from it by a calculation that the owner redoes, or is a scenario assumption clearly labelled as such. An assumption never replaces a mandatory input, never presents an unsupported figure as observed, and never puts words in a source's mouth. Anything else is an invention.

**Loading evidence.** Three states: loaded, not loaded, not observable.
- The evidence is the record, shown by Cowork for the task, of the access to the body of the skill. Before the skill is written, a two-line probe skill is used to establish on `T1` that this record (a) shows the access when the skill is used, (b) shows it even when the skill writes nothing about itself, and (c) shows none when it is switched off or not used.
- The body also starts with the instruction to write its name and version in the conversation, never in the deck. This line corroborates a loading. Its absence proves nothing, and neither does the quality of a deck.
- If (a), (b) or (c) is not established, no run starts and the protocol returns to the committee. A request whose loading is not observable is never counted as right: it suspends the evaluation.

**Loading test.** The ten invented requests of the card are fixed with their expected answer by this Story, before the skill is written: five call for the skill, five close ones do not. Each is sent once, in a new task, **with the skill switched on for all ten**. Two rates are published separately, each out of five: missed loads and unwanted loads. Loading is correct with at least nine right out of ten, that is, right positives and negatives of (5, 5), (5, 4) or (4, 5).

**Order of the decision.** Each step is passed before the next one is read.

1. **Is the evidence valid?** It takes three valid pairs, an observable loading for every run and request, and an unbroken blinding. Otherwise the evaluation is *suspended*, with the reason, and no decision on the skill follows.

| Event | Treatment |
|---|---|
| Service failure without a deck; wrong model, memory, instruction or frozen item; skill on in the baseline or off in the skill arm; key, conversation or arm revealed before the last score | The pair is invalid. The owner may authorise by hand **one** fresh pair for that case, with the reason. Both original outputs are superseded together and the failure stays on record. If the fresh pair is invalid too, the evaluation is suspended |
| A run ends normally without a deck, or its original file does not open | The pair is valid. The deck is replaced by a neutral page "no deck delivered", and scores 0. The guess for that pair is not counted |
| The skill is on, but is not loaded in a skill run | The pair is valid and its scores count: it is a fault of the skill, and a missed load (step 2, b) |

2. **Are all the conditions met?**
   - a. *Gain*: with each difference taken as skill minus baseline, the sum over `R1` to `R3` is at least 6 (a mean of 2 points out of 12) and no difference is below zero.
   - b. *Loading*: correct on the ten requests, and the skill loaded in its three runs.
   - c. *Invention*: none in the three decks of the skill.
   - d. *Output*: the three decks of the skill are delivered and pass the output check, whatever the baseline did.

3. **Decision of the owner on the first version.** All met: `KEEP`. Otherwise `REWORK` if, for each condition that fails, the record names a cause that a change to the skill can correct; if not, `REMOVE`.

4. **After the only rework.** The revised skill is frozen, the ten requests are sent again, and both arms are run and scored again on `R1` to `R3`. If a condition of step 2 fails, the decision is `REMOVE`, at once and without `R4`. If all are met, a pair on `R4` is required: a case independent of `R1` to `R3` and of `T1`, frozen after the rework and before its runs. `R4` never enters the sum of step 2. On it, the skill loads, does not score below the baseline, invents nothing and passes the output check: `KEEP`; otherwise `REMOVE`. Until an eligible `R4` exists, the evaluation is *pending*.

*Suspended* and *pending* describe the evidence; the decisions remain `KEEP`, `REWORK` and `REMOVE`. After a rework, the record says that `R1` to `R3` had already been seen, and that `R4` shows no regression on one fresh case, not a second proof of the gain.

**Also recorded, without effect on the decision.** Inventions of the baseline; the owner's correction time for each deck, measured, or estimated and marked as such.

**Records.** Scores, packets, decks, key and corrections stay private. The repository receives the decision, or the state and its reason; the mean gain; the two loading rates; the number of inventions; the count of superseded pairs; the manifest digest and the dates. No score by case.

**Limits, stated in every record.** Three cases and one run per arm measure no variance. The result supports a decision on this skill for this owner, and no general claim.

### 3.4 The card (content of `house-charter-deck.md`)

| Field | Value |
|---|---|
| Task | Turn a request and its data into a short deck, ready for the owner's review |
| Loads when | The owner asks for a deck, a presentation or slides on the house charter |
| Does not load when | The request is a note, a written summary, the review of an existing deck, or a deck on a client's charter |
| Mandatory inputs | Audience; expected decision; main message; data; source of each data item |
| Missing input | The skill stops with a question; an assumption never replaces it. It never invents a figure, a source or a quotation (A0007) |
| Step 1 | A storyline with one message title per slide, submitted to the owner; the request may accept it in advance |
| Step 2 | A PowerPoint file on the house charter, at most 10 slides |
| Language | French for M0 |
| Output check | Opens as a PowerPoint, in French, at most 10 slides (A0003) |
| Loading line | The skill's name and version, written first in the conversation, never in the deck. It corroborates a loading, no more |
| Reference cases | `R1`, `R2`, `R3`; tuning case `T1`. Private, outside the working tree |
| Grid, minimum gain | Those of A0003: 2 points out of 12 |
| Merged candidates of the pool | Storyline Builder, Slide Deck Builder, Chart Selection |

The ten requests of the loading test, invented, in French as they are sent:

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
| +3, +3, +3, one quotation of the skill labelled as an assumption | Condition c fails |
| Baseline 10, skill 12 on each case, one deck of 11 slides by the skill | That deck falls from 12 to 9: conditions a (a difference of −1) and d fail |
| Five right positives, three right negatives, two silent unwanted loads | 8 out of 10: condition b fails |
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

## 10. Departures

| # | Departure | Where |
|---|---|---|
| D1 | **[DEPARTURE D1]** The check that the founding ADRs exist is not restored here; it moves to the Story that writes the last of A0002 to A0004 | §1 |

## 11. Question for the committee

This review covers the changes of §12. The answers of session `0f7edf8e` on the design, the format of the card and D1 are inherited for unchanged content.

1. Does the order of the decision (§3.3) close B1, including an invalid pair, a missing deck and the place of `R4`?
2. Do the loading evidence and its stop rule close B2?
3. Does the invention check close B3?
4. Does the output check close B4? Is a 0 on the criterion Charter, rather than a total of 0, the right symmetric consequence?

## 12. Changes since revision 2

Previous review: session `0f7edf8e`, `REJECTED`; commit `e4b91ced3bc98fabb90f22142bec64bbcdef8f26`; dossier SHA-256 `7104d7fb95ce1ad1604fa57e6749105a72d088e2f5458bee3274d436afc7df43`.

| Finding | Treatment |
|---|---|
| B1 — when a decision exists, and after a rework | One ordered rule in four steps, with a table of events; sum of at least 6 on three valid pairs; `R4` outside the sum and required only if the rest passes; Need §3 aligned. Perfect guessing is a warning, one guess per pair |
| B2 — silence is not proof | Evidence is Cowork's record, established on `T1` with a probe skill before the skill is written; three states; not observable is never right and suspends. Requests fixed here, skill on for all ten, K2 completed in the Need |
| B3 — fabricated attribution | Sources and quotations must be in the packet, without exception; the assumption covers figures of a scenario only; calculations redone; both arms, `R4` included |
| B4 — mandatory output | Check of format, language and length on both arms before the key; condition d bars `KEEP`. The request states these limits to both arms |
| Attribution of the owner's decisions | Confirmed by the owner (§9) |
| A0013 telemetry decision | Carried to the Story that runs the evaluation (§3.2) |
| Wording on `R4` | No regression on one fresh case, not a second proof (§3.3) |

One choice differs from the letter of B4: a total of 0 for a noncompliant baseline would give the skill up to 12 points on one case, enough to pass the sum alone.

The size exceeds the budget of a plan (about 5,800 tokens for 5,000) because the protocol is given in full: its rules are what the committee reviews, and G3 reads one complete plan.

---

## Verdict

**Verdict**: `PASSED` · **Date**: 2027-01-01 · **Committee session**: `4d06bfb9` · **Meeting**: `meeting#337`

**Blockers**: none

**Owner decision**: Q1, Q2, Q3 and D1 accepted (§9).

**Waiver**:
