# Architecture decision records

One file per decision (A0001). ADRs remain `draft` until an owner decision, recorded in the ADR's History line and in this index, activates them; merging a Story does not activate an ADR. A `draft` ADR may be amended in place with a History entry; an `active` ADR is changed only by a superseding ADR (A0001 invariant 2).

A0001 and A0006 to A0013 are the governance decisions shared with the owner's other governed repositories, where they carry the same numbers. They were cloned from `cvntradeAg` on 2026-12-31 and adapted to a repository that holds a library of skills and no service. A0002 to A0004 are the three founding decisions of the Need (section 6): A0003 is written; A0002 (skill format and foundation) and A0004 (confidentiality) are reserved, still to write. A0005 is unassigned.

CI checks that this list equals the set of `A*.md` files (`adr_index`); a PR that changes an ADR also changes this index and `documentation/process/COMMITTEE_CONTEXT.md` (G4).

| ADR | Title | Status |
|---|---|---|
| [A0001](A0001-adrs-file-numbered-written-english.md) | ADRs are per-file, numbered, and written in English | draft |
| [A0003](A0003-evaluation-skill-against-baseline.md) | A skill is judged against the handover note, on past cases, without knowing which is which | draft |
| [A0006](A0006-minimal-exact-pinned-dependencies-release.md) | Minimal, exact-pinned dependencies; no release automation; Actions pinned by SHA | draft |
| [A0007](A0007-silent-fallback.md) | No silent fallback | draft |
| [A0008](A0008-structured-logging-client-material.md) | Structured logging; no client material or evaluation result in logs | draft |
| [A0009](A0009-public-repository-hygiene.md) | Public repository hygiene | draft |
| [A0010](A0010-story-driven-process-gated-reviews.md) | Story-driven process with gated reviews | draft |
| [A0011](A0011-openproject-orchestrator-identifiers-only.md) | OpenProject is the orchestrator; identifiers only; the repository never contacts it | draft |
| [A0012](A0012-committee-reviews-apply-this-repository.md) | Committee reviews apply to this repository, through the owner's governance tooling | draft |
| [A0013](A0013-governance-observability-probe-fail-closed.md) | Governance observability probe, fail-closed; run telemetry is decided with the evaluation | draft |
