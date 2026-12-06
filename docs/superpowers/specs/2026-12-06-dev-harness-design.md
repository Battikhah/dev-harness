# Dev Harness — core architecture

Date: 2026-12-06. Status: approved direction; implementation staged by milestone.

## Intent and non-goals

A portable local-first CLI for human-controlled engineering with Claude Code and
Codex. Claude is the default planner/implementer; Codex is the default independent
reviewer, with the roles reversible when necessary. The developer can assist,
collaborate or delegate. Quick, standard, deep and critical workflows differ in
depth, not mandatory safeguards. The CLI uses native provider authentication
and existing subscriptions; quota/auth/capability failures pause, never silently
trigger paid API usage. No hosted fleet, autonomous merges, deployments,
credential collection or new model gateway.

Targets: native Windows (PowerShell, Git for Windows), macOS and Linux. WSL is
optional. Use pathlib, argv-based subprocess execution, OS-appropriate paths and
locking, and avoid assuming symlinks. Test quoting, spaces, Unicode, CRLF and
case differences, executable discovery and process cancellation.

## Architecture

```text
VS Code terminal / interactive agent
             |
       harness CLI
             |
 deterministic workflow controller
      |            |             |
  providers    local state    checks / context / plugins
 Claude/Codex    SQLite       Git and project profiles
```

Python 3.12+, uv, Typer/Rich, TOML, SQLite, Markdown, Git worktrees.
The public core is independently installable. Plugins discoverable through
versioned Python entry points require explicit operator trust and enablement.
They may contribute profiles, context providers, validators and review
checklists, but do not control gates. Installed plugin code is trusted local
executable code, not sandboxed by the harness. Do not activate it at discovery.

## Lifecycle and evidence

```text
NEW -> DISCOVERY -> SPEC_PROPOSED -> SPEC_APPROVED
 -> PLAN_PROPOSED -> PLAN_APPROVED -> IMPLEMENTING
 -> VERIFYING -> INDEPENDENT_REVIEW -> [REVISIONS]
 -> READY_FOR_HUMAN -> HUMAN_APPROVED
 -> separately approved commit/push/PR
```

The controller owns state transitions. Record approved scope, commands, tests,
risk and acceptance criteria. Material scope/plan changes reopen approval.
Connect new network destinations, install dependencies, or perform destructive
operations only with specific consent. Approval is an operator-trust workflow,
not proof of human presence or a tamper-proof operating-system boundary. Deny
approval commands in agent permissions; use native permissions and distinct
worktrees to constrain writes. Unexpected changes block readiness; preserve
pre-existing dirty work and never reset it automatically.

Verification and independent review bind to the base commit, staged and
unstaged changes and intentionally included untracked files. Changes invalidate
stale evidence. Record commands, exit status, timestamps and patch identity.
Missing/failed tests are not passes; no applicable test needs an explicit
operator-accepted rationale. Reviews see intent, actual diff, relevant code and
test results. Record severity, references, impact and proposed remedies.
Blocking findings require resolution/re-review or explicit recorded operator
disposition. Every implementation receives independent review; no review
waiver. Default two revision cycles, then ask for a decision. Human approval
binds to the reviewed snapshot; submission is separately authorized.

V1 uses existing interactive Claude Code in the VS Code terminal and compact
approved-task handoffs from the CLI. The controller invokes native Codex for a
structured, read-only final review, capability checks permitting. Disable
redundant automatic second-review loops; never launch unsupported flags or
impersonate a client. Mock native executables for CI. Fail closed on invalid
structured results, errors and missing capabilities. Later add automated
implementation or parallel disjoint roles only after proving the minimal flow.

## Context, memory and learning

Start with Git, ripgrep and IDE/language-server navigation. Define a context
provider returning bounded evidence (path, location, revision, source).
Key local caches by repository identity/revision, file hashes and schema.
Invalidate changed/deleted files. Compare plain retrieval with graph tooling
before adopting it; dynamic runtime semantics cannot be inferred from static
edges alone. MCPFS is an optional later experimental backend: assess platform
support, permissions and tool execution risks before any activation; it is not
a V1 dependency.

Store project preferences, decisions, approvals, learning, verification and
review history locally with provenance, timestamps and scope. Do not capture
secrets, full transcripts, raw customer records or private code by default.
Local artifacts, indexes and databases stay out of Git. Scoped retention and
cleanup are explicit. Give a learning recap with rationale, alternatives,
limitations and evidence, plus conceptual questions for nontrivial tasks.

## Controlled self-improvement

Capture only actually observed task outcomes, errors, tests, review findings
and human notes; mark unavailable provider metrics unavailable. A deterministic
retrospective proposes deduplicated changes with evidence, expected impact,
evaluation and rollback. Optional model-assisted analysis is budget-bounded.
Evaluate against a baseline, independently review a proposed patch, then ask
the operator. Reject attempts to bypass mandatory review/approval; no automatic
policy weakening, permission expansion, downloads or uploads. Apply approved
changes to versioned local configuration/branches; support rollback and record
results. Private learning never silently enters public patches.

## V1 engineering skill baseline

Select one primary workflow and load supporting skills progressively. Candidates
(subject to revision, license and permission review):

| Competency | Candidate sources |
|---|---|
| Requirements, scope, TDD, debugging, reviews, worktrees, verification | [Superpowers](https://github.com/obra/superpowers); [Matt Pocock skills](https://github.com/mattpocock/skills) |
| Git, change hygiene, ADRs, CI/CD, security, performance, observability, release/migration | [Addy Osmani agent skills](https://github.com/addyosmani/agent-skills); [Google engineering practices](https://google.github.io/eng-practices/); [Google SRE](https://sre.google/books/) |
| Provider and review utilities | [OpenAI plugins](https://github.com/openai/plugins); [Anthropic official plugins](https://github.com/anthropics/claude-plugins-official) |
| Containers and IaC | Official project documentation and reviewed portable checklists |
| Optional cloud-specific profiles | [AWS](https://github.com/aws/agent-toolkit-for-aws), [Google](https://github.com/google/skills), [Azure](https://github.com/microsoft/azure-skills) |

These are published engineering practices and candidate public skill sources,
not evidence of company-wide internal usage. Record upstream, pinned revision,
hash, license, activation, providers, dependencies, hooks/network requirements;
inspect and evaluate before installing. Do not bundle other projects' content
without redistribution permission. Skill updates obey improvement gates.

## Verification and release criteria

Test state, approval invalidation, plugin discovery/enablement and provider
errors with unit and toy-Git integration fixtures without credentials. CI spans
Windows, macOS and Linux with native Windows lifecycle coverage. A preview
requires synthetic CI success; stable release requires native authenticated
provider smoke tests on each advertised OS. Verify restart/resume, missing or
failed checks, stale review, out-of-scope edits, rejection, cancellation and
plugin opt-in. Demonstrate local learning and an approved reviewed improvement
with rollback. Benchmark correctness, review findings, elapsed time and human
interventions; record usage only if exposed. See the roadmap for milestone gates.
