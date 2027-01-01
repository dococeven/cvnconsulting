# CVN-N019 — Skills library for the consulting practice

**need_id**: `CVN-N019` · **wp**: `wp#319` · **Issue**: #3
**Status**: `draft`
**Created**: 2026-12-31
**Owner**: the repository owner
**Repository**: `cvnconsulting` (public)
**Related**: `CVN-N018` (M0: compare with the simplest method before keeping an agent), the owner's method for designing agentic systems (skill card, progressive loading)

> The repository is public. Use identifiers only. No client name, client figure or client document in it.

## 1. Need and impact

The consultant produces the same kinds of deliverable again and again: a scoping note, a diagnosis, a storyline, a deck on the house charter, an executive summary, a workshop, an answer to an opportunity, a case study. Today each one starts from an empty conversation. The house rules travel in a handover note pasted at the top, and the first draft still has to be corrected for voice, structure and charter.

The need is that a deliverable starts at the level of a draft ready for review. The method, the voice and the charter are written once, loaded only when the task calls for them, and improved from the corrections the owner makes.

A skill is a procedure, not a definition and not a prompt collection. The count of skills is not a result: public packs advertise seventeen. **A skill that does no better than a plain request is removed, and that removal is a successful outcome.**

Two questions stay separate: does the library save the owner's time on real work, and is any of it worth offering to others.

## 2. What earns a place in the library

A skill is admitted only if all four hold:

| Condition | Meaning |
|---|---|
| Recurrence | The task came up at least three times in the last twelve months of real work. |
| Procedure | The owner already applies a method for it and can state it in one page. A skill writes down a practice; it does not invent one. |
| Reference cases | At least three past cases exist, with the request, the inputs and the deliverable the owner finally accepted. They are kept outside the repository. |
| Measured gain | On those cases the skill beats the baseline by the margin fixed before the comparison. |

The **baseline** is the same request, the same inputs and the same model, without the skill, with the current handover note. The owner scores both outputs blind, on a grid written before the run. The comparison is small and descriptive: it supports a decision to keep or remove, never a general claim.

A candidate that fails a condition is recorded with the reason and costs nothing more.

## 3. Life of a skill

1. **Propose.** One skill card: the task, when it must load and when it must not, the inputs, the output and its format, the reference cases, the grid and the minimum gain.
2. **Write.** One folder per skill, to the authoring standard. Shared rules (voice, charter, glossary) live in the foundation and are referred to, never copied.
3. **Evaluate.** Two measures: the skill loads on the requests that need it and stays out of the others; its output beats the baseline on the reference cases.
4. **Release.** A version, a changelog line, the evaluation record identifier.
5. **Use and review.** Each real use records the corrections the owner made. Repeated corrections become a change to the skill or to the foundation, evaluated again.

The conditions and their order are those of A0003.

| Decision | Evidence and consequence |
|---|---|
| `KEEP` | Every condition met: gain at or above the margin, loading correct, no invention, output as the card requires. Released. |
| `REWORK` | A condition fails for a cause that the record names and a change to the skill can correct. One rework, then a new evaluation. |
| `REMOVE` | A condition fails for no correctable cause, or still fails after the rework, or the task stopped recurring. The card and the record are kept; the skill is deleted. |

## 4. Acceptance criteria

| ID | Requirement | Evidence |
|---|---|---|
| K1 | Every released skill has a prior evaluation against the baseline, on at least three reference cases, with grid and margin dated before the run. | The evaluation record of each skill; reconciliation of the released skills with the records. |
| K2 | Every skill loads when it should and not otherwise. | A fixed set of requests per skill, with and without the need for it; both rates reported. For M0: ten requests, at least nine right, missed and unwanted loads reported separately (A0003). |
| K3 | No client material in the repository. | In CI and at commit: a secret scan and a refusal of private file types (data, logs, archives, Word, PowerPoint, PDF). At commit only, on the owner's machine: a search for a private list of forbidden strings, which never enters a public workflow. No check reads the meaning of a text: the owner reviews every example, invented or rewritten. |
| K4 | Voice, charter and glossary have one home. | A check that no skill repeats a rule of the foundation. |
| K5 | The library serves real work. | Ten real deliverables produced with it. For each: the owner's time and the corrections made, beside the owner's estimate without it. Descriptive. |
| K6 | One source installs in every Claude client the owner uses. | An installation test per client, repeated at each release. |

## 5. Boundaries

- **Authority.** The owner decides what is kept. A person signs every deliverable; no skill sends anything to a client.
- **Confidentiality.** Reference cases, accepted deliverables and correction logs are private and live outside the working tree. The repository holds procedures, templates, invented examples and evaluation aggregates only.
- **Honest outputs.** A skill never invents a figure, a source or a quotation. It marks what is an assumption, where a number comes from and what is uncertain. A missing input stops the skill with a question; nothing is filled silently.
- **Scope.** The owner's practice first: data and AI transformation, diagnosis, operating model, agentic systems design. No target number of skills. No generic consulting pack. The repository is public, as the owner's other projects are; an audience is not a goal of this Need.
- **Simplicity.** Markdown first. A script only where a deliverable needs one (the deck generated from the charter template). No service, no database, no new dependency without a decision.
- **Portability.** Procedures are written so that a person can follow them without the tool. They must survive a change of model or of provider.
- **Governance.** Proportionate to a library of text: the Story process applies, the committee reviews the founding decisions and the evaluation protocol, not each skill.

## 6. Delivery and founding decisions

| Milestone | Purpose | Exit evidence |
|---|---|---|
| **M0 — One skill, measured** | Show at the lowest cost whether a skill beats the handover note | The evaluation protocol frozen; one skill chosen on the task that recurs most; `KEEP`, `REWORK` or `REMOVE` recorded. The owner decides whether the library goes on. |
| M1 — Foundation and three skills | Give the library its base | Foundation (voice, charter, glossary reference); three skills with their records; K1 to K4 pass. |
| M2 — Real use | Verify the value on engagements | K5 and K6 pass; the skills that did not serve are removed. |
| M3 — Reuse decision | Answer the second question | The owner records which part is offered for reuse, under which licence and after which review. |

Rules of the sequence:

- M0 comes first and may end the project. If the handover note does as well, the Need closes with that finding.
- Grid, margin and reference cases are frozen before any run on those cases.
- No skill is written before its card is accepted.

Proposed Epics:

- `EA` — Initialisation, governance and foundation.
- `EB` — Evaluation: reference cases, grid, baseline, loading tests.
- `EC` — Deliverable skills: storyline, deck on the charter, deck review, executive summary.
- `ED` — Engagement skills: scoping, diagnosis, workshops of the agentic design method.
- `EE` — Business development skills: answer to an opportunity, case study, tailored profile.

The skills named under `EC` to `EE` are candidates. Each still has to pass section 2.

### Candidate pool

Fifty task names taken on 2026-12-31 from a public consulting toolkit, by its five families. Only the names are recorded, none of its content. The pool is a checklist for finding recurrent tasks: it is neither a target nor a commitment, and section 5 still excludes a generic pack. The sort by Epic is a proposal; the owner decides.

| Family | Close to a proposed Epic | Others |
|---|---|---|
| Strategy and problem solving | `ED`: Problem Framing, Issue Tree, MECE Structuring, Hypothesis Builder | Market Sizing, Market Mapping, Industry Analysis, PESTLE Analysis, Five Forces, Competitor Mapping |
| Growth and business design | none | SWOT Analysis, Growth Strategy, Go-to-Market, Pricing Strategy, Product Strategy, Customer Segmentation, Value Proposition, Portfolio Strategy, Scenario Planning, Strategic Roadmap |
| Research and data | `ED`: Interview Guide, Insight Synthesis | Research Brief, Source Validation, Expert Synthesis, Survey Design, Benchmarking, Data Cleaning, Data Analysis, KPI Dashboard |
| Finance and diligence | `ED`: Operating Model | Revenue Model, Cost Analysis, Unit Economics, DCF Valuation, Sensitivity Analysis, Financial Forecast, Business Case, Due Diligence, Risk Assessment |
| Execution and deliverables | `EC`: Executive Summary, Storyline Builder, Pyramid Principle, Slide Deck Builder, Chart Selection, QA Review, Executive Briefing. `ED`: Process Mapping, Transformation Plan, Change Management | none |

A name leaves the pool in one of three ways: it gets a skill card once the owner shows that it meets the first three conditions of section 2, it is merged into another candidate, or it is dropped with the reason.

Founding decisions to write as ADRs:

- Skill format, authoring standard and the single foundation.
- Evaluation: baseline, blind scoring, margin, the three decisions.
- Confidentiality: what may enter the repository and where the private material lives.

Open, for the owner:

- Licence. Without one, the public repository grants no right of reuse; the decision is due at M3 at the latest.
- Language of the skills after M0. Deliverables exist in French and in English.

Decided by the owner on 2027-01-01: the task of M0 is the deck on the house charter, in French (`documentation/skills/house-charter-deck.md`), because its handover note and scripts already exist and give the strongest baseline.

## 7. Closure

The owner may mark this Need delivered only when K1 to K6 pass. Record two conclusions separately.

- **Library.** Which skills were kept, which were removed, and what the ten real deliverables show about time and corrections. Ten uses establish no general productivity gain.
- **Reuse.** What is offered for reuse, if anything, and why.

Closing at M0 with the finding that a skill adds nothing to the handover note is a valid delivery of this Need.
