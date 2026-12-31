# A0009 — Public repository hygiene

**Status**: draft
**Date**: 2026-12-31
**Introduced by**: `CVN-N019-EA-S01`
**Supersedes**: none · **Superseded by**: none
**History**: New. Adapted from the ADR of the same number in the owner's other governed repositories.

## Decision

No secret, real host name, cluster name, account identifier, key or personal identifier is ever committed. No client material is ever committed either: no client name, figure or document, no reference case, accepted deliverable or correction log. Secret scanning runs before each commit and in CI.

## Invariants

1. `.env`, `local/`, database files and data files are git-ignored; only `env.example` with fake values is committed.
2. Pre-commit runs secret detection with a committed baseline, private-key detection and the forbidden-strings hook.
3. Examples use `example.invalid`.
4. Test fixtures and examples are invented or written by hand, never cut from a client document *(process: owner review; the `private_files` check of CI fails on a committed data file, Word or PowerPoint document or PDF)*.
5. CI checks that no secret and no private file is tracked (`secrets_scan`, `private_files`), independently of local hooks.
6. The repository publishes only procedures, templates, code, invented examples and evaluation aggregates. An evaluation result is published only as an aggregate that names no client and no case *(process: owner review on the PR)*.

## Alternatives rejected

A private repository (the owner chose public; hygiene is needed either way); relying on review alone (one missed commit is irreversible).

## Consequences

Reference cases, accepted deliverables and correction logs are kept on the private side.

## Rollback

On a leak of a secret: rotate first, then rewrite history. On a commit of client material: rewrite history and record the incident.

## References

- [ADR index](index.md)
- `documentation/needs/CVN-N019-consulting-skills-library.md` (section 5, Confidentiality)
- Plan dossier `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md`
