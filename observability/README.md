# Observability — cvnconsulting

Status: **nothing runs here yet.** Decisions: A0008 (structured logging, no client material in logs) and A0013 (governance probe, fail-closed; run telemetry decided with the evaluation).

The only event today is the governance probe. `make obs-check` sends one synthetic `governance_probe` event, with the service name `cvnconsulting-governance`, through the owner's observability chain and reads it back; every governance skill starts with it (A0013 invariant 1). Contract and wiring: `documentation/process/GOVERNANCE_TOOLING.md`. The collector's address and credentials stay on the owner's machine.

| Event | When | Fields | Decision |
|---|---|---|---|
| `governance_probe` | `make obs-check`, emitted by the owner's tooling | `probe_id`, `result` | A0013 |

An event added by a Story is listed here with its fields (A0008 invariant 4). Never in a field: client material, the content of a reference case, a score, a key or a token.
