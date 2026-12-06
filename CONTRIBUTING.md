# Contributing

Start with the roadmap and architecture. Describe a problem, alternatives,
acceptance criteria and scope before implementation. Keep changes small and
test them with synthetic fixtures. Never copy private material into an issue,
pull request, sample configuration or CI log.

For code changes, use a dedicated branch/worktree, an approved test-first plan,
and independent review of the actual patch. Document any tests not run and why.
Do not claim a supported OS or provider configuration without evidence.

Propose third-party skills/plugins separately, with source, exact revision,
license, hashes, permission requirements, hooks, network behavior and evaluation.
Do not add credentials or auto-enable external connections.

Planned tooling: Python 3.12+, uv, Typer/Rich, pytest, Ruff, typed TOML and SQLite.
Setup and verification commands will be documented when the package exists.
