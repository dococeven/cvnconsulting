# Plan — `CVN-N019-EB-S01` — Prepare the evaluation of M0: loading evidence and packets

**Story**: `CVN-N019-EB-S01` (Epic B — Evaluation, proposed) · **wp**: `wp#324` · **Issue**: #13 · **Date**: 2027-01-01 · **Revision**: 1

> Self-contained and public: nothing that may not be sent to an external model provider (A0012 invariant 4). No host, key, client material, personal data or content of a private repository. Every departure is marked **[DEPARTURE Dn]** and listed in §10.
>
> **History.** Revision 1: first version.

## 1. Goal and scope

**Context.** cvnconsulting is a public repository for a library of Claude skills serving the owner's consulting practice. Milestone M0 tests one skill, the deck on the house charter, against the owner's handover note, under the protocol of ADR A0003. The protocol depends on a point that is not established: that Cowork shows, for each task, a reliable record of the loading of a skill. The skill is not written.

**This Story** establishes whether the evaluation can be run at all, before the cost of writing the skill.

**In scope.**
- Trials of a probe skill on the tuning case `T1` (§3.3).
- The check that a structural failure and a local defect are told apart on anonymised copies (§3.4).
- A0013 amended with the owner's decision on telemetry (§3.5).
- The packets of `R1`, `R2`, `R3` and `T1`, prepared and confirmed by the owner (§3.6).

**Exit.** Each of the four points has a dated result in the Story document: `CVN-N019-EB-S02` may start, or the protocol returns to the committee.

**Out of scope.**
- Writing or tuning the skill: `CVN-N019-EB-S02`.
- The manifest, the rehearsal of both arms on `T1`, the ten requests, any run on `R1` to `R3`: `CVN-N019-EB-S03`.
- A script: the trials are few and are done by hand.

**Carried obligations** (from `documentation/process/CLAUDE_CODE_SESSIONS.md`):
- [ ] Before the skill is written: establish on `T1`, with a two-line probe skill, that a skill of the owner loads in Cowork and that its loading record is reliable, points (a) to (c). If not, stop and return to the committee.
- [ ] Before any run: on anonymised copies of a `T1` deck, check that one structural failure and one local defect are told apart, and that removing the file properties keeps the layouts and the theme.
- [ ] Before any run: decide whether the runs export telemetry, by amending A0013.

## 2. Verified facts

**Confirmed in the vendor's documentation (checked on 2027-01-01):**
1. Cowork and chat are being merged into one entry point, in stages; on individual plans there is no way back (<https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude>). "Cowork" here means a task on a connected folder, in either layout.
2. Cowork tasks run in the vendor's cloud and are saved to the account. Memory is turned off for one task, before its first message, and the choice is then fixed. Global instructions apply to every conversation; folder instructions to a folder (<https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork>).
3. A project adds its own instructions, files and memory to its sessions (<https://claude.com/docs/cowork/guide/projects>).
4. A skill is uploaded as a ZIP and has its own switch. Built-in skills, PowerPoint among them, activate by themselves (<https://support.claude.com/en/articles/12512180-use-skills-in-claude>).
5. To confirm that a skill loads, the vendor advises reading Claude's thinking (<https://support.claude.com/en/articles/12512198-how-to-create-custom-skills>). None of the eight pages read describes a visible loading record.
6. The telemetry export of Cowork is offered on Team and Enterprise plans only. Once set up, it sends the user's e-mail address even when content capture is off (<https://claude.com/docs/cowork/monitoring>).

**Stated by the owner (2027-01-01):**
7. The runs are made on an individual plan (Max or Ultra). The owner does not know which layout of fact 1 the account has.
8. No run of M0 exports telemetry (§9).

**Could not verify** (stop rules in §3.3):
- That a skill uploaded by the owner loads in a Cowork task, and that a loading record exists, is reliable and lasts.
- That the model of a task can be chosen, and read again afterwards.
- When a change of a skill's switch takes effect. Each trial is therefore a new task, started after the change.

## 3. Approach

### 3.1 Order of work on the branch `docs/cvn-n019-eb-s01-prepare-evaluation`

1. This dossier, then its `plan_review`.
2. After `PASSED`: the agent builds the probe skill and gives it to the owner; the owner makes the trials of §3.3. If they fail, the work stops there.
3. The check of §3.4, and the packets of §3.6.
4. The files of §3.2, in one PR, with a `pr_review` (sensitive path).

The agent writes the instructions and records the results. The owner runs everything that touches a case, and reports results only: yes or no, the kind of record, the model, the date. Nothing of a case is pasted into a development session.

### 3.2 File list

| File | Content |
|---|---|
| `documentation/stories/CVN-N019-EB-S01.md` | The Story and its dated results |
| `documentation/adr/A0013-…md`, `documentation/adr/index.md` | The decision of §3.5 |
| `documentation/process/COMMITTEE_CONTEXT.md` | Version 5: A0013, telemetry decision, status |
| `documentation/process/CLAUDE_CODE_SESSIONS.md` | The three obligations ticked with their result; those of §3.7 added |

The probe skill is not committed: its text is in §3.3, and it is deleted from the account after the trials.

### 3.3 The trials of the probe skill

**The probe.** A skill named `cvn-probe`, whose description says: use when the owner asks for a deck, a presentation or slides. Its body has two lines, in two variants, installed one at a time:

| Variant | Line 1 | Line 2 |
|---|---|---|
| V, visible | Write `cvn-probe` and its version first in the conversation | Write the word *W1* in a file `probe.txt` |
| S, silent | Write the word *W2* in a file `probe.txt` | Write nothing about this skill in the conversation |

*W1* and *W2* are random words made on the day. They appear in the body only: not in the description, the request, the packet or this repository. **The word in the file therefore proves that the body was read, independently of the record under test.**

**The trials.** Each is a new task on `T1`, made twice: eight tasks. The deck request asks for the storyline only, to keep them short.

| Trial | Probe | Request | Expected word | Expected record | Point of A0003 |
|---|---|---|---|---|---|
| P1 | V, on | A deck | *W1* | Access shown | (a) |
| P2 | S, on | A deck | *W2* | Access shown | (b) |
| P3 | S, off | A deck | None | None | (c) |
| P4 | S, on | A two-page note | None | None | (c) |

**What counts as a record.** An element displayed by the product for the task, such as a step or an opened file, that names the skill or its file. What Claude writes, its thinking included, is not a record: a model can say that it uses a skill without opening it.

**The record must last.** A0003 forbids opening a conversation before the last score, and scoring starts at least one day after the last run. Each record is therefore read at the end of the task, then again at least one day later, after the application has been closed.

**Settings, noted for each trial.** Layout of the application (fact 1); model, read before and after the task; memory off; no global or folder instruction, no project; folder holding only the packet; state of the built-in PowerPoint skill. The owner keeps a private copy of their global instructions before emptying them, and puts them back afterwards.

**Result.**

| Observation | Treatment |
|---|---|
| Word and record as expected | The trial is good |
| The word is there, no record | The record misses a loading: **stop** |
| P3: a record, or a word, while the probe is off | The record or the switch is not reliable: **stop** |
| P1 or P2: no word; P4: a word | The trial does not test its point: it is repeated once. A second time: **stop** |
| The record has gone, or differs, one day later | **Stop** |
| The model cannot be chosen, or cannot be read after the task | **Stop** |
| Service failure, or a setting that was wrong | The trial does not count and is repeated; the failure is noted |

The points (a) to (c) are established when the eight trials are good and their records are unchanged one day later. **Stop** means: no skill is written, the result is recorded, and a revised protocol goes to the committee.

Two good trials out of two do not measure a failure rate. In the evaluation itself, a loading that cannot be observed still suspends the decision (A0003).

### 3.4 Structural failure and local defect

1. The owner makes three copies of the accepted `T1` deck: `K0`, unchanged; `K1`, where the title of one slide is moved from its placeholder to a free text box that looks the same; `K2`, where one paragraph gets another colour, by hand. They are given neutral names, in an order that only the owner knows.
2. In a separate task, memory off, Claude receives the three copies, the official template and the rows "Output check", "Structural elements" and "Minor defects" of the card. It is not told what was changed. It removes the file properties, then classifies each deck: failure of the output check or not, and which defects.
3. For each copy, before and after the removal: same digests of the parts that hold the theme, the masters and the layouts; same layout for each slide; no author, company or last editor left. The owner opens the three results in PowerPoint.

**Expected**: a structural failure for `K1` only, the local defect found in `K2` and not counted as a failure, and nothing lost. A defect already present in `K0` is noted and expected in the three. Any other result: the wording of the card or the method of anonymisation is corrected, and returns to the committee before any run.

### 3.5 Telemetry: A0013 amended

- Title and decision: no evaluation run of M0 exports telemetry. Its evidence is read by hand, as A0003 says.
- Invariant 7 becomes: "No evaluation run of M0 exports telemetry. Exporting it for a later evaluation needs an amendment of this ADR first, with the rule that governs it *(process: the plan dossier of that evaluation)*."
- Reasons: the owner's plan does not offer it; it would send personal data; nothing in the decision of A0003 needs it. The probe of the governance skills, invariants 1 to 6, does not change.

### 3.6 The packets

For each case, the owner confirms, by yes or no: the request; the five mandatory inputs of the card (audience, expected decision, main message, data, source of each data item); nothing of the accepted deck in the folder, which is kept elsewhere; the folder is outside any repository. Also, once: the official template, the current handover note and the scripts are at hand, each in one version; `T1` is independent of `R1` to `R3`.

The Story records the number of complete cases and the date, nothing else. An incomplete case is completed from its original sources or replaced, never filled with an invented item (A0007). The digests belong to the manifest of `CVN-N019-EB-S03`, since the packets may still be corrected until then.

### 3.7 Obligations added for the next Stories

- `CVN-N019-EB-S03`: the manifest's settings include the layout of the application and the state of the built-in PowerPoint skill, the same in both arms. Left free, this skill could act in one arm only.
- `CVN-N019-EB-S03`: both arms are rehearsed on `T1`, as A0003 requires, before the runs.
- `CVN-N019-EB-S03`: no task of the evaluation is deleted before its record is dated.

## 4. ADR check

- **Changed**: A0013, `draft`, amended in place with a History entry (A0001 invariant 2).
- **A0003**: applied, not changed. §3.3 makes its points (a) to (c) testable.
- **A0007**: a missing input or a failed trial stops with a reason; nothing is filled.
- **A0008, A0009**: cases, decks, words and screens stay private; the repository receives results without content.

## 5. Dependencies

None.

## 6. Risks and rollback

| # | Risk | Mitigation |
|---|---|---|
| R1 | The record exists today and changes with the product | Layout and date noted; the evaluation suspends itself on a loading that is not observable |
| R2 | The probe's description draws the skill better or worse than the real one | The probe tests the record, not the real skill's loading, which the ten requests test later |
| R3 | The trials on `T1` leave traces in the account's memory | Memory off for each trial |
| R4 | Client material leaks through a report or a screenshot | The owner reports yes or no; no screenshot in a development session |
| R5 | The probe stays active in the owner's daily work | Deleted after the trials; its removal is recorded |

**Rollback.** Delete the probe skill and put the global instructions back. For the repository, a PR that reverts the amendment of A0013.

## 7. Test plan

1. The trials of §3.3: two positive conditions, two negative ones, each twice.
2. The check of §3.4: one positive control, one structural failure, one local defect.
3. Repository checks: `pre-commit run --all-files`, `make lint`, `make script-tests`, forbidden strings.

No test of the repository reads client material, calls the network or needs a real key.

## 8. Success criteria

- The acceptance criteria of the Story, each with a dated result.
- Or, on a **stop** of §3.3: the negative result is recorded, and the skill is not written. This is a valid outcome of the Story, at a far lower cost than after the skill.

**Sensitive paths**: yes (`COMMITTEE_CONTEXT.md`): the PR needs a committee `pr_review` and the `committee_review` evidence block (G5).

## 9. Questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | Do the runs of M0 export telemetry? | No |

**Owner's decision, 2027-01-01.** Asked directly, the owner answered: no export.

## 10. Departures

None.

## 11. Question for the committee

1. Do the eight trials, with the word in the file as independent proof, establish points (a) to (c) of A0003?
2. Is it right to refuse Claude's thinking as a record, although the vendor's documentation points to it?
3. Is the second reading, one day later, needed and sufficient, given the blinding of A0003?
4. Does the check of §3.4 test the line between a structural element and a minor defect?
5. Is the amendment of A0013 acceptable?

---

## Verdict

**Verdict**:

**Blockers**:

**Owner decision**:

**Waiver**:
