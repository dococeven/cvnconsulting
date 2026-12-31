# A0007 — No silent fallback

**Status**: draft
**Date**: 2026-12-26
**Introduced by**: `CVN-N019-EA-S01`
**Supersedes**: none · **Superseded by**: none
**History**: New. Adapted from the ADR of the same number in the owner's other governed repositories.

## Decision

Invalid configuration, an invalid skill card or evaluation input, a missing reference case or an interrupted run produces an explicit error or failure state, never a default. A skill with a missing input stops with a question.

## Invariants

1. Configuration is validated before anything runs; a missing required value stops the process naming the variable, never its value.
2. Skill cards and evaluation inputs are validated strictly; unknown fields are rejected (from the Story that defines their format).
3. A data defect (a failed checksum, a missing file, a schema mismatch, an unknown instrument, a gap outside the registered tolerance) stops the run with a code. Nothing is repaired, filled or dropped implicitly: any fill, exclusion or valuation rule is a registered protocol constant.
4. A run found interrupted is recorded as failed and is not resumed or retried automatically.
5. A missing evaluation record or a failed check blocks the decision on a skill; it is never downgraded to a warning.
6. No `except` swallows an error without emitting an event and re-raising or returning an error state. Ruff rules `BLE001` (blind except) and `S110` (`try`-`except`-`pass`) enforce the common cases from the first code Story; other cases *(process: code review on the PR)*.

## Alternatives rejected

Best-effort defaults (hide misconfiguration and missing inputs); filling a missing input with a plausible value (the skill would invent what the consultant did not give); automatic retry of a failed run (hides the failure).

## Consequences

More explicit failure states; an evaluation can stop on a defect that a tolerant pipeline would have absorbed.

## Rollback

Not applicable; individual optional defaults are registered protocol constants.

## References

- [ADR index](index.md)
- `documentation/needs/CVN-N019-consulting-skills-library.md` (sections 3 and 5)
- Plan dossier `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md`
