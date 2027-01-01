# Plan — `CVN-N019-EA-S02` — Evaluation protocol and skill card for M0: the deck on the house charter

**Story**: `CVN-N019-EA-S02` (Epic A — Initialisation, governance and foundation, proposed) · **wp**: `wp#322` · **Issue**: #9 · **Date**: 2027-01-01 · **Revision**: 1

> Self-contained and public: nothing that may not be sent to an external model provider (A0012 invariant 4). No host, key, client material, personal data or content of a private repository. Every departure is marked **[DEPARTURE Dn]** and listed in §10.
>
> **History.** Revision 1: first version.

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
- That a skill uploaded by the owner loads in Cowork: the pages say so for shared skills and plugins only. Tried on the tuning case; if it does not load, no run starts and the protocol returns to the committee.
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
| `documentation/process/CLAUDE_CODE_SESSIONS.md` | Wording of the carried obligation (D1) |
| `documentation/needs/CVN-N019-consulting-skills-library.md` | Section 6: task of M0 decided, French for M0 |
| `documentation/stories/CVN-N019-EA-S02.md` | The Story |

### 3.3 The protocol (content of A0003)

**Arms.** Both receive the same request, inputs, charter template, scripts, model and tools. Only this differs:

| | Baseline | Skill |
|---|---|---|
| Handover note | The current note, pasted first as today | Not given |
| Library skill | Switched off | Switched on |

**Cases.** `R1`, `R2`, `R3` are the reference cases; `T1` is the tuning case. The skill is written from the handover note and the scripts, and tuned on `T1` or on invented examples. Nobody opens `R1` to `R3` to write or tune it. The owner remembers these cases: this is a residual (§6, R3).

**Case packet.** For each case, a private folder holds the request, the inputs with their sources, and nothing of the accepted deck. The five mandatory inputs of the card are all present: a case that lacks one is completed before the freeze, for both arms, or excluded.

**Freeze.** Before the first run, a private manifest lists the SHA-256 of each packet, the note, the template, the scripts and the skill, with the model and the settings. Its own SHA-256 is published on the Story that runs the evaluation, with the date. The note is not edited after the freeze. A change to any item cancels the runs made with it.

**Runs.** Six: one per arm and per case.
1. Each run is a new task, in a new folder holding only its packet, memory off, no global or folder instruction. The order of the two arms is drawn at random for each case.
2. The request states, in both arms, that the storyline is accepted in advance, so that no reply of the owner favours one arm.
3. If Claude asks a question, the only reply is: "Everything available is in the folder."
4. The first deck delivered is the one scored. No run is repeated because its result is poor. A run that stops without a deck for a technical reason is recorded as failed and never resumed; the owner may start the pair of that case again, once, with the reason.
5. A run that delivers no deck for any other reason scores 0.

**Blinding.** The owner starts the runs but does not open the results. In a separate session, an assistant copies the six decks under neutral names, in random order within each case, removes the author, dates and other file properties, and writes the key in a file that the owner opens only after the last score is dated. Scoring starts at least one day after the last run. After each score, the owner notes which arm they believe it is: six right guesses out of six mean that the blinding failed, and the record says so.

**Grid.** Each criterion is scored from 0 to 3, 12 in total: 0 to redo, 1 major corrections, 2 minor corrections, 3 usable as is.

| Criterion | Question |
|---|---|
| Storyline | Does the sequence lead to the expected decision? |
| Titles | Does each title state a message, proved by its slide? |
| Charts and content | Are they clear, without overload? |
| Charter | Is it respected without retouching? |

**Invention check.** Before the key is opened, every figure, source and quotation of each deck is compared with the packet. One that is neither in it, nor computed from it, nor marked as an assumption is an invention.

**Also recorded, without effect on the decision.** The owner's correction time for each deck, measured, or estimated and marked as such.

**Loading test.** Ten invented requests, written before the skill: five that call for it, five close ones that do not (a note, a written summary, the review of an existing deck, a deck on a client's charter, a question about slides). Each is sent once, in a new task. Both rates are reported. Loading is correct with at least nine right out of ten.

**Decision**, by the owner:

| Decision | Condition |
|---|---|
| `KEEP` | Mean gain of at least 2 points out of 12, **and** no case where the skill scores below the baseline, **and** no invention by the skill, **and** loading correct |
| `REWORK` | One of these conditions fails for a reason that the record names and a change to the skill can correct. Once only |
| `REMOVE` | Otherwise, or after a rework that fails |

After a rework, both arms are run again on all the cases. Since `R1` to `R3` have then been seen, new cases are preferred; if they are reused, the record says that the evidence is weaker.

**Records.** Scores, packets, decks, key and corrections stay private. The repository receives the decision, the mean gain, the two loading rates, the number of inventions, the manifest digest and the dates; no score by case.

**Limits, stated in every record.** Three cases and one run per arm measure no variance. The result supports a decision on this skill for this owner, and no general claim.

### 3.4 The card (content of `house-charter-deck.md`)

| Field | Value |
|---|---|
| Task | Turn a request and its data into a short deck, ready for the owner's review |
| Loads when | The owner asks for a deck, a presentation or slides on the house charter |
| Does not load when | The request is a note, a written summary, the review of an existing deck, or a deck on a client's charter |
| Mandatory inputs | Audience; expected decision; main message; data; source of each data item |
| Missing input | The skill stops with a question. It never invents a figure, a source or a quotation (A0007) |
| Step 1 | A storyline with one message title per slide, submitted to the owner; the request may accept it in advance |
| Step 2 | A PowerPoint file on the house charter, at most 10 slides |
| Language | French for M0 |
| Reference cases | `R1`, `R2`, `R3`; tuning case `T1`. Private, outside the working tree |
| Grid, minimum gain | Those of A0003: 2 points out of 12 |
| Merged candidates of the pool | Storyline Builder, Slide Deck Builder, Chart Selection |

The card is one Markdown page reviewed by the owner. Its fields are not declared a general format: that is A0002's subject, with the strict validation that A0007 invariant 2 requires from the Story defining the format.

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
| R1 | The owner recognises an arm | Neutral copies, delay, recorded guesses. The result is then reported as not blind |
| R2 | One run per arm: luck decides | No case may regress, and the gain must reach 2 points. Accepted for M0: two runs would mean twelve decks to score |
| R3 | The skill fits the reference cases | Written from the note, tuned on `T1`; the owner's memory of the cases remains |
| R4 | Memory or instructions contaminate an arm | New task and folder, memory off, no instruction; checked on `T1` |
| R5 | The product changes between two runs | All runs within two days; model and date recorded for each |
| R6 | Client material enters the repository | Private folders outside the working tree; `private_files`, forbidden-strings hook, owner review |

**Rollback.** A PR that removes A0003 and the card. Nothing depends on them yet.

## 7. Test plan

1. No script changes, so no new test. The existing checks apply: `adr_index` fails if A0003 is missing from the index; G4 fails if the index or the committee context is not updated.
2. Before the frozen runs, in the later Story, one rehearsal of both arms on `T1`: the skill loads when on and not when off, the model is the same, no memory or instruction appears. `T1` is never scored.

No test reads client material, calls the network or needs a real key.

## 8. Success criteria

- [ ] A0003 states the baseline, the blind scoring, the margin and the three decisions; it is in the index and the committee context.
- [ ] The card states loading, inputs, output, grid and minimum gain as the owner accepted them.
- [ ] Grid, margin and the identifiers of the reference cases are dated before any run.
- [ ] No client name, figure, document or content of a reference case in the repository.
- [ ] The `plan_review` is obtained before the implementation.

**Sensitive paths**: yes (`COMMITTEE_CONTEXT.md`): the PR needs a committee `pr_review` and the `committee_review` evidence block (G5).

## 9. Questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | The storyline is accepted in advance, in the request, instead of by a reply during the run. Agreed? | Yes: reading it would reveal the arm |
| Q2 | Is loading correct with nine right out of ten? | Yes |
| Q3 | Is D1 accepted? | Yes |

## 10. Departures

| # | Departure | Where |
|---|---|---|
| D1 | **[DEPARTURE D1]** The check that the founding ADRs exist is not restored here; it moves to the Story that writes the last of A0002 to A0004 | §1 |

## 11. Question for the committee

1. Does the protocol give a fair comparison between the handover note and the skill, at the cost of six decks?
2. Are the blinding and its recorded limit sufficient for a decision to keep or remove?
3. Are the decision rules complete and free of overlap?
4. Is leaving the general card format to A0002 acceptable under A0007 invariant 2?
5. Is D1 acceptable?

---

## Verdict

**Verdict**:

**Blockers**:

**Owner decision**:

**Waiver**:
