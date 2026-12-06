# Dev Harness

A local-first, human-supervised development workflow for Claude Code and Codex. The goal is practical reliability: clear requirements, scoped implementation, reproducible verification, independent review, and reusable learning.

**Status: design and repository foundation (M0).** The CLI, provider integrations, skill installation and automation are not implemented yet. There is no dependency on any private repository.

## Intended workflow

1. Clarify the task and approve its specification and plan.
2. Implement in an isolated workspace with Claude Code or the developer.
3. Run the project's checks and have Codex independently review the actual changes.
4. Resolve findings; approve the verified snapshot before separately authorizing submission.
5. Record evidence, learning and proposed improvements locally.

The core will target native Windows, macOS and Linux, use the official provider CLIs and existing authentication, and avoid an automatic paid API fallback. It is designed to be extensible through explicit, trusted, versioned profiles.

## Development

- [Architecture and invariants](docs/superpowers/specs/2026-12-06-dev-harness-design.md)
- [Roadmap](docs/ROADMAP.md)
- [First implementation plan](docs/superpowers/plans/2026-12-06-v0-foundation.md)
- [Contributing](CONTRIBUTING.md)

No agent credentials, private code, local task history or provider transcripts belong in this repository. This project is not a security sandbox and does not replace the providers' own permission controls.

## License

MIT. External skills and integrations retain their own licenses; no third-party skill content is bundled at this stage.
