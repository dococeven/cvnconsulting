# Security policy — cvnconsulting

## Reporting a vulnerability

Report vulnerabilities **privately** through GitHub: open the repository's **Security** tab and choose **Report a vulnerability** (private security advisory). Do not open a public issue, pull request or discussion for a suspected vulnerability.

Include what you found, how to reproduce it, and its impact. Do not include real secrets, keys or client material in the report; describe them instead.

Status: **governance only, nothing built.** There is no released version and nothing is deployed. Reports about the governance layer (guardrails, CI, hooks) are welcome.

## Threat model

The main risk is client material reaching this public repository, or a model provider through a review dossier.

| Threat | Controls |
|---|---|
| Client material is committed to this public repository | Reference cases, accepted deliverables and correction logs live outside the working tree; ignore rules; `private_files` in CI, which fails on data files, logs, Word and PowerPoint documents and PDFs, even force-added; local forbidden-strings hook; invented examples only (A0009) |
| Client material is sent to a model provider in a committee dossier | Dossiers are public documents by construction (A0012 invariant 4) |
| A skill invents a figure, a source or a quotation in a deliverable | A missing input stops the skill (A0007); a person signs every deliverable (Need, section 5) |
| A compromised or changed dependency reads private files | Exact pins and hashes in `uv.lock`; allowed list in `policy.toml`; updates only through a reviewed PR with `## Dependencies`; vulnerability audit (A0006) |
| A pull request weakens the checks that judge it | `scripts/guardrails_gate.py` requires both the base commit's evaluator and policy (applicable) and the PR's (candidate) to pass; G5 committee review of sensitive paths; owner checklist for control files; manual owner merge |
| The tracker's address or a credential leaks through a commit, a PR or a pasted log | Identifiers only; output masking in `scripts/gov.sh`; forbidden-strings hook; no secret in GitHub settings (A0011) |

## Residual risks accepted

| Risk | Why it is accepted | Source |
|---|---|---|
| Client material is committed under an accepted extension, such as Markdown | The check reads names, not content; the owner reviews examples | A0009 invariant 4 |
| The repository's forbidden-strings hook is local only (CI cannot hold the private list) and `--no-verify` bypasses it | CodeRabbit instructions and a search before each PR; `secrets_scan` and `private_files` run in CI | Governance layer |
| Claude Code can read `local/` through the shell despite the deny rules (they match command text only) | `local/` holds development material only; client material lives outside the working tree | A0009 |
| A PR can edit the workflow file that judges it | "Require workflows to pass" is an organization or enterprise ruleset rule, unavailable on a personal-account repository. Mitigation: the gate's applicable evaluation, the G5 review of `.github/` and `scripts/`, checks pinned to GitHub Actions, and the owner checklist of `documentation/process/GITHUB_SETUP.md`. A PR that disables the gate is caught only if the owner applies the checklist | `GITHUB_SETUP.md`, residual R10 |
| The bootstrap PR is judged without an applicable policy | Its base is the initial commit; the gate fails by construction and the owner's review is the control. It is the only such PR | `GITHUB_SETUP.md`, bootstrap exception |
| The owner can edit or disable the ruleset (empty bypass list notwithstanding) | Single-owner model; any bypass follows the break-glass procedure and is recorded within one working day | `GITHUB_SETUP.md` |
| Evidence and waiver lines are self-attested | CI checks format, Story, reviewed commits, dossier digest and verdict; the owner checks that the session exists before merging | A0012 invariant 3 |
