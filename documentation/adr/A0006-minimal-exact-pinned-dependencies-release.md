# A0006 — Minimal, exact-pinned dependencies; no release automation; Actions pinned by SHA

**Status**: draft
**Date**: 2026-12-31
**Introduced by**: `CVN-N019-EA-S01`
**Supersedes**: none · **Superseded by**: none
**History**: New. Adapted from the ADR of the same number in the owner's other governed repositories.

## Context

Skills and scripts of this repository run next to the owner's client material. A compromised or silently changed dependency could read that material or alter an evaluation. An evaluation record is only meaningful if the environment is the one that produced it.

## Decision

Exact versions in `pyproject.toml` and a committed, hash-locked `uv.lock`. Installs with `uv sync --locked`. No publishing workflow, third-party Actions pinned by SHA, base images pinned.

## Invariants

1. Every dependency in `pyproject.toml`, runtime and development, is pinned with `==`.
2. `uv.lock` is committed with hashes, and CI fails when it is out of sync (`uv sync --locked`).
3. No workflow has `packages: write`, `id-token: write` or a publish or push step (CI: `publish_permission`).
4. Every third-party `uses:` references a 40-character SHA (CI: `actions_unpinned`).
5. A direct runtime dependency is a distribution that provides a module imported by `src/`; the standard library and `cvnconsulting` itself are excluded. The allowed runtime and development dependencies are listed in `policy.toml` only, not copied here; a change to either list needs an ADR in the same PR (G4). CI enforces them (`not_allowed`). From the first code Story, an import check fails if `src/` imports a module whose distribution is not declared.
6. A PR that changes dependencies has a `## Dependencies` section (CI: G6) explaining why *(process: owner review of the content)*.
7. CI runs a vulnerability audit of the lockfile from the first code Story.

## Alternatives rejected

Version ranges with automatic updates (silent drift, verdicts no longer replayable); a workflow that publishes packages or images (a release pipeline to protect).

## Consequences

Manual updates. An evaluation record can name the lockfile it was produced under.

## Rollback

Superseding ADR stating the compensating control.

## References

- [ADR index](index.md)
- `documentation/needs/CVN-N019-consulting-skills-library.md` (section 5, Simplicity)
- Plan dossier `documentation/reviews/2026-12-31-CVN-N019-EA-S01-bootstrap-plan.md`
