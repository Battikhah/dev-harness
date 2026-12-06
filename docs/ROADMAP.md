# Roadmap

| Milestone | Deliverable | Exit criterion |
|---|---|---|
| M0 | Repository and approved design | Public-safe documentation, initial Git history, private adapter boundary, M1 plan reviewed by operator |
| M1 | CLI foundation | Package, init/doctor/status, strict project config, local SQLite state, explicit sample plugin; synthetic tests |
| M2 | Gated task lifecycle | Spec/plan approval, resumable state, scoped snapshot and test evidence; invalidation tests |
| M3 | Provider review loop | Interactive Claude handoff; native Codex read-only review, bounded revisions, human final approval; mock-provider lifecycle |
| M4 | First V1 preview | Windows/macOS/Linux synthetic CI, essential DevOps skills, teaching, local memory, approved improvement/rollback loop |
| M5 | Context backend evaluation | Plain-search baseline, compare code intelligence and incremental cache; optionally evaluate MCPFS where supported |
| M6 | Evaluation | Held-out synthetic regressions, usage/error metrics where actually available, optional experimental backends |
| M7 | Parallel roles | Explicit disjoint worktrees and ownership, independent review of each author, conflict resolution |
| M8 | External framework profiles | Separately maintained framework-specific plugins validated against public fixtures |

Stable V1 requires real native-provider smoke tests on every advertised OS;
synthetic CI alone is insufficient. M5–M8 are not prerequisites for the first
usable preview. Do not treat proposed integrations as installed or verified.

## CI plan

Use GitHub Actions on Windows, macOS and Linux with a supported Python matrix,
locked dependencies, Ruff and pytest. Run unit and synthetic integration tests,
including paths with spaces/Unicode, config and state persistence, cancellation,
invalid output and gate invalidation as the relevant features land. No secrets,
private packages, live paid-provider calls or production credentials in CI.
Pin approved dependencies/actions after reviewing their provenance. Real CLI
smoke tests are separately documented, manual and authenticated by the operator.
