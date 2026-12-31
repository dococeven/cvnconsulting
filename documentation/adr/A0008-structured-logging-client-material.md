# A0008 — Structured logging; no client material or evaluation result in logs

**Status**: draft
**Date**: 2026-12-26
**Introduced by**: `CVN-N019-EA-S01`
**Supersedes**: none · **Superseded by**: none
**History**: New. Adapted from the ADR of the same number in the owner's other governed repositories.

## Context

Logs travel further than the material they describe: into terminals read by agents, into issues and pull requests, and into any telemetry export. A client's name or figure in a log line would leave the private side with it.

## Decision

One `log_event(name, **fields)` helper writes `event=<name> key=value` lines, from the first Story that adds code under `src/`. No `print` and no direct `logging` call in `src/` outside it. Logs are for operation; the evaluation records are the trace of a decision on a skill.

## Invariants

1. No `print` and no `logging` call in `src/` outside the helper (lint rule, from the first code Story).
2. The following are never in a field: a client name or figure; the content of a reference case, of a deliverable or of a correction; a score of an evaluation; a key or a token. Identifiers, counts, durations, versions, hashes and codes are allowed.
3. Error events carry a stable `code` and the exception's type name only, never its message or a traceback, because a data or validation error can quote its input.
4. Event names and their fields are listed in `observability/README.md`, not here (A0001 invariant 5).
5. A sentinel test plants a sentinel value in an invented reference case, forces each failure path, and asserts that the sentinel appears in no log line (from the Story that builds the evaluation).

## Alternatives rejected

Free-form messages and exception text (leak-prone); logging candidate metrics for convenience (opens the channel that the isolation rule closes).

## Consequences

Debugging an evaluation needs the private records, not the logs.

## Rollback

Not applicable.

## References

- [ADR index](index.md)
- `observability/README.md`
- Plan dossier `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md`
