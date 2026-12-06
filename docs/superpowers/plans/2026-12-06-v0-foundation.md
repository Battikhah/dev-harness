# V0 CLI Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement M1, a small locally runnable CLI that initializes a synthetic Git repository, reports its configuration and local state, checks tools, and discovers explicitly enabled plugins without invoking an agent.

**Architecture:** Separate workspace, config, state, provider discovery and plugin discovery modules; a Typer CLI assembles them. Keep all local files under an ignored per-worktree directory, use SQLite with an explicit schema version, and make inspect-only operations read-only. Provider execution, task transitions and real context retrieval are later milestones.

**Tech Stack:** Python 3.12+, uv, Typer/Rich, TOML (stdlib tomllib), SQLite, Git, pytest, Ruff, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-06-dev-harness-design.md`

## Global Constraints

- Targets: native Windows (PowerShell, Git for Windows), macOS and Linux. WSL is optional.
- Use pathlib, argv-based subprocess execution, OS-appropriate paths and locking, and avoid assuming symlinks.
- The public core is independently installable. No private repositories, credentials, paid-provider calls or network calls in unit/synthetic tests.
- No automatic plugin activation, dependency/skill installation, credentials access or paid API usage. M1 reports presence only, not provider authentication or real integration compatibility.
- Operator authorizes dependency installation and scope, then independently reviews the actual patch and approves before any commit; commit steps below require separate operator approval.
- No changes outside public core and toy fixture repositories. Do not automatically change `.gitignore`, reflogs, other branches, or existing user state.
- Exit codes: 0 success, 1 missing/unavailable prerequisites or uninitialized/invalid project, 2 invalid CLI arguments.
- Supported Python CI targets 3.12 and 3.13, on Windows, macOS and Linux. Pin verified dependencies/actions and commit uv.lock; investigate before selecting exact revisions.

## File map

| File | Responsibility |
|---|---|
| pyproject.toml, uv.lock | Build and dependencies; `harness` entry point |
| src/dev_harness/cli.py | Typer commands init/doctor/status |
| src/dev_harness/workspace.py | Discover Git worktree and safe local directory |
| src/dev_harness/config.py | Typed project defaults, strict TOML validation |
| src/dev_harness/state.py | Versioned SQLite initialization and read-only inspection |
| src/dev_harness/providers.py | Local executable discovery |
| src/dev_harness/plugins.py | Versioned plugin descriptors and explicit opt-in |
| examples/sample-plugin/ | Separate synthetic entry-point distribution |
| tests/ | Unit and toy-Git lifecycle tests |
| .github/workflows/ci.yml | Synthetic 3-OS CI |
| README.md | Installation, command/limitation guide |

## Review Focus

1. Running init on a worktree whose path includes spaces and Unicode must stay in that worktree; no shell interpolation (Task 1).
2. Existing unignored local metadata must not accidentally become Git-tracked or be overwritten (Task 2).
3. Malformed TOML or unknown schema must fail without silently falling back to defaults or modifying state (Tasks 2–3).
4. Missing agent tools, or present binaries with unverified auth, must not be represented as authenticated or compatible (Task 4).
5. Untrusted installed entry points must not execute at discovery; incompatible/ambiguous explicitly enabled plugins fail closed (Task 5).

---

### Task 1: Package and safe workspace discovery

**Files:** Create `pyproject.toml`, `uv.lock`, `src/dev_harness/__init__.py`, `src/dev_harness/workspace.py`, `tests/conftest.py`, `tests/test_workspace.py`.

**Interfaces:** Produces `find_workspace(start: Path) -> Path` (absolute Git worktree root); `WorkspaceError(RuntimeError)`. Test fixture `repo: Path` created with argv-based `git init` in tmp_path.

- [ ] Establish approved build dependencies, Python floor 3.12, package name dev-harness, source layout, pytest and Ruff dev group. Set the command entry point when CLI is created; use uv lock.
- [ ] Write failing tests:

```python
def test_nested_workspace(repo):
    nested = repo / "space ü"
    nested.mkdir()
    assert find_workspace(nested) == repo.resolve()

def test_outside_git(tmp_path):
    with pytest.raises(WorkspaceError):
        find_workspace(tmp_path)
```

Add a linked-worktree test with a synthetic local commit; assert the linked root differs from main root and is returned.
- [ ] Run `uv run pytest tests/test_workspace.py -q`; expect failure for missing workspace module.
- [ ] Implement `find_workspace` with subprocess argv `git -C <start> rev-parse --show-toplevel`, timeout, checked return code, path validation and actionable errors for missing Git/non-Git input. Avoid parsing shell commands. Do not modify the Git repo.
- [ ] Run `uv run pytest tests/test_workspace.py -q`; expect all pass.
- [ ] Request review of the patch; after approval commit `feat: establish package and Git workspace discovery`.

### Task 2: Strict project config and safe local path

**Files:** Create `src/dev_harness/config.py`, `tests/test_config.py`; modify workspace module.

**Interfaces:** Consumes `find_workspace`. Produces frozen `ProjectConfig(schema_version: int, profile: str, enabled_plugins: tuple[str, ...])`, `ConfigError(RuntimeError)`, `load_config(path: Path) -> ProjectConfig`, `default_config_text() -> str`, `local_dir(root: Path) -> Path`.

- [ ] Write failing tests:

```python
def test_default_config(tmp_path):
    p = tmp_path / "config.toml"
    p.write_text(default_config_text(), encoding="utf-8")
    assert load_config(p) == ProjectConfig(1, "default", ())

@pytest.mark.parametrize("body", [
    'schema_version = 99\nprofile = "default"\nenabled_plugins = []',
    'schema_version = true\nprofile = "default"\nenabled_plugins = []',
    'schema_version = 1\nprofile = "default"\nenabled_plugins = "x"',
    'schema_version = 1\nprofile = "default"\nenabled_plugins = []\nunknown = true',
    'schema_version = [',
])
def test_invalid_config(tmp_path, body):
    p = tmp_path / "config.toml"
    p.write_text(body, encoding="utf-8")
    with pytest.raises(ConfigError):
        load_config(p)
    assert p.read_text(encoding="utf-8") == body

def test_unignored_path_refused(repo):
    with pytest.raises(WorkspaceError):
        local_dir(repo)
    assert not (repo / ".harness").exists()
```

Also test a tracked `.harness/config.toml` despite an ignore rule, duplicate enabled plugin IDs and a symlink/junction to a directory outside the workspace (skip only actual unsupported symlink creation).
- [ ] Run `uv run pytest tests/test_config.py -q`; expect missing config/module failures.
- [ ] Implement schema 1 with exact required keys, exact integer version (not bool), nonempty profile, unique nonempty plugin IDs and no unknown fields. Default text is `schema_version = 1\nprofile = "default"\nenabled_plugins = []\n`. Do not read credentials/env values.
- [ ] Implement `local_dir`: return root / ".harness" only when Git ignore rules actually cover local config/state paths; reject tracked entries under it (git ls-files), external redirection, existing symlink/junctions for local dir or config/state paths. Use no filesystem writes. If not safe, suggest the operator add an ignore rule themselves. This is accident prevention, not a security boundary.
- [ ] Run `uv run pytest tests/test_config.py tests/test_workspace.py -q`; expect all pass.
- [ ] After review and approval, commit `feat: add strict local configuration`.

### Task 3: Initialization, status and SQLite state

**Files:** Create `src/dev_harness/state.py`, `src/dev_harness/cli.py`, `tests/test_state.py`, `tests/test_cli.py`; modify `pyproject.toml`.

**Interfaces:** Consumes workspace/config. Produces `initialize(root: Path) -> None`, `inspect_state(root: Path) -> StateSummary`, frozen `StateSummary(schema_version: int, config: ProjectConfig)`, `StateError(RuntimeError)`, Typer `app`.

- [ ] Write tests against `initialize` and `inspect_state` using a repo fixture with approved local ignore rule `.harness/`:

```python
def test_init_status(ignored_repo):
    initialize(ignored_repo)
    assert inspect_state(ignored_repo) == StateSummary(1, ProjectConfig(1, "default", ()))
    assert (ignored_repo / ".harness" / "state.sqlite3").is_file()

def test_status_does_not_initialize(ignored_repo):
    with pytest.raises(StateError):
        inspect_state(ignored_repo)
    assert not (ignored_repo / ".harness").exists()

def test_repeat_init_preserves_config(ignored_repo):
    initialize(ignored_repo)
    p = ignored_repo / ".harness" / "config.toml"
    body = 'schema_version = 1\nprofile = "custom"\nenabled_plugins = []\n'
    p.write_text(body, encoding="utf-8")
    initialize(ignored_repo)
    assert p.read_text(encoding="utf-8") == body
    assert inspect_state(ignored_repo).config.profile == "custom"
```

Also test unsupported DB user_version, bad SQLite bytes, partial initial state (one file exists), and an existing invalid config; each fails without overwrite. Test two simultaneous init attempts: no corrupt data, one success and either a later idempotent success or a clear busy error. Add Typer CliRunner tests for `init` and `status` with `--root <path>`: 0 success, 1 uninitialized/non-Git/invalid config, status includes profile and schema and never creates data.
- [ ] Run `uv run pytest tests/test_state.py tests/test_cli.py -q`; expect failure for missing modules.
- [ ] Implement state with SQLite user_version 1 and `metadata(key TEXT PRIMARY KEY, value TEXT NOT NULL)`, one creation timestamp (UTC ISO 8601); no task schema yet. Validate schema and required metadata. Inspection opens SQLite in read-only mode; close connections via context managers. Use exclusive initialization lock creation with bounded timeout; write new config exclusively, don't overwrite, and reject incomplete/invalid state with recovery guidance. No automatic cleanup of existing state, no migrations.
- [ ] Implement `app` commands `init --root PATH` and `status --root PATH` (default current directory); map expected domain errors to concise messages and exit 1; set `harness = "dev_harness.cli:app"` in pyproject. Document manual intervention for stale locks/partial initialization; never delete uncertain state automatically.
- [ ] Run `uv run pytest -q` and `uv run harness --help`; expect all pass and init/status present.
- [ ] After review and approval commit `feat: initialize and inspect local project state`.

### Task 4: Doctor and local tool discovery

**Files:** Create `src/dev_harness/providers.py`, `tests/test_providers.py`; modify `src/dev_harness/cli.py`, `tests/test_cli.py`.

**Interfaces:** Produces frozen `ToolCheck(name: str, available: bool, auth: str)`, `check_tools() -> tuple[ToolCheck, ...]` in order Git, uv, claude, codex. Uses `shutil.which` platform behavior, with auth "not_checked" for agents and "not_applicable" for Git/uv.

- [ ] Write failing tests (mock executable discovery, never launch provider):

```python
def test_missing_tools(monkeypatch):
    monkeypatch.setattr("dev_harness.providers.shutil.which", lambda _: None)
    checks = check_tools()
    assert [c.name for c in checks] == ["git", "uv", "claude", "codex"]
    assert not any(c.available for c in checks)

def test_auth_unverified(monkeypatch):
    monkeypatch.setattr("dev_harness.providers.shutil.which", lambda name: name)
    assert [c.auth for c in check_tools()] == [
        "not_applicable", "not_applicable", "not_checked", "not_checked"
    ]
```

CLI tests: doctor outside a repo lists all four checks; exit 1 if any missing. If all present, exit 0 and output explicitly says auth/capabilities unchecked; do not print executable paths. If root is explicitly supplied, validate initialized config/state read-only and exit 1 on error.
- [ ] Run `uv run pytest tests/test_providers.py tests/test_cli.py -q`; expect fail for missing command/module.
- [ ] Implement check and doctor; missing native tools get actionable installation guidance (no downloads). No provider subprocesses, token inspection, auto-install or authentication claims.
- [ ] Run `uv run pytest -q`; expect all pass. Run `uv run harness doctor`; document actual environment limitations.
- [ ] After review and approval commit `feat: add non-invasive doctor`.

### Task 5: Explicit sample plugin contract

**Files:** Create `src/dev_harness/plugins.py`, `examples/sample-plugin/pyproject.toml`, `examples/sample-plugin/src/harness_sample/__init__.py`, `tests/test_plugins.py`; modify CLI/status and docs.

**Interfaces:** Produces frozen `PluginDescriptor(name: str, api_version: int, profile: str)`, `PluginError(RuntimeError)`, `discover_plugins() -> tuple[importlib.metadata.EntryPoint, ...]`, `load_enabled_plugins(config: ProjectConfig) -> tuple[PluginDescriptor, ...]`. Entry-point group `dev_harness.plugins`; callable factory returns PluginDescriptor; API version 1. No lifecycle callbacks or gate methods.

- [ ] Write failing tests using test doubles assigned to `importlib.metadata.entry_points`. A fake entry point with name "sample" and load counter starts at 0. Assert discovery leaves count at 0; disabled config leaves count at 0; enabled sample returns `PluginDescriptor("sample", 1, "sample")` with exactly one load. Assert unknown ID, duplicate discovered ID, factory exception, invalid descriptor/name/version and incompatible API version raise PluginError. Status lists installed/enabled IDs without calling load.
- [ ] Run `uv run pytest tests/test_plugins.py -q`; expect failure for missing plugin module.
- [ ] Implement deterministic discovery by entry-point name without load/import. Load only explicitly enabled IDs when a future consumer invokes `load_enabled_plugins`; reject ambiguity before loading any selected factory. Treat loading as execution of trusted local code; the API is compatibility validation, not a sandbox. Provide a separate sample distribution with a factory returning the descriptor and no side effects; test installation in an isolated synthetic environment after dependency approval.
- [ ] Run `uv run pytest -q`; expect pass. Verify sample discoverable but disabled until explicitly configured.
- [ ] After review and approval commit `feat: define opt-in plugin discovery`.

### Task 6: Cross-platform synthetic CI and documentation

**Files:** Create `.github/workflows/ci.yml`, `tests/test_lifecycle.py`; modify README, contributing and roadmap.

**Interfaces:** Uses existing CLI. No new core API.

- [ ] Write integration test (toy Git repo, path with spaces and Unicode, ignored state): run installed CLI init and status twice via argv in subprocess; assert success, same config and state, `git status --porcelain` contains no local state; run status on invalid config, assert exit 1 and unchanged corrupt config. Use fake/mocked executable checks, never live providers in CI.
- [ ] Run `uv run pytest tests/test_lifecycle.py -q`; verify the test detects missing/incorrect behavior (temporarily use a bad ignored repo fixture to observe the expected rejection, then restore fixture).
- [ ] Implement CI using approved pinned checkout/uv setup actions; matrix ubuntu-latest, macos-latest, windows-latest × Python 3.12, 3.13; `uv sync --locked --dev`, `uv run ruff check .`, `uv run pytest -q`. Set read-only contents permissions, no secrets and no provider calls. Keep shell-neutral commands.
- [ ] Document plain PowerShell/POSIX installation and commands, project ignore prerequisite, config keys, local state recovery, doctor limitations and optional sample plugin. Explain no task automation or actual agent integration yet.
- [ ] Run `uv run ruff check .`, `uv run pytest -q`, `uv run harness --help`; expect pass. If CI is unavailable, label OS coverage pending; do not claim real provider support. Review complete actual change, verify evidence, request final operator approval.
- [ ] After explicit approval commit `ci: verify CLI foundation on three operating systems`.

## M1 exit criteria and exclusions

A fresh public clone can install and initialize a toy Git repo with the ignore
rule; status is read-only, repeated init preserves valid state, doctor accurately
reports presence with authentication unverified, plugin discovery is side-effect
free, and the sample is installable independently. Synthetic tests run across
three OSes when CI is available; report any untested OS. No claims of completed
M2–M4 behavior. Task state machine, snapshot approval, agent handoffs, live
provider review/auth checks, self-improvement, skill syncing, context/graph
backends and framework-specific adapter implementation are separately planned milestones.

**Operator checkpoint:** Review this plan before code. For this tightly coupled
foundation, native execution with a separate final whole-patch reviewer is
recommended, unless the operator wants per-task independent screening. Do not
claim a review by Claude if no authenticated Claude reviewer is available.
