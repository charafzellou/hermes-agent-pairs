# Model Pairs plugin for Hermes Agent: Implementation Plan

> For Hermes: implement task by task, in order. Every code block below was written while planning and has
> NOT been run; the RED/GREEN steps are the first thing that exercises it. Adapt to the real Hermes code if
> a snippet is wrong, and report each deviation.
>
> Git rule (user's standing rule): no `git add`, `git commit`, `git push` or branch creation anywhere.
> The plugin lives outside any repository. This PLAN.md sits untracked in the DictatorsDelivery repo; leave it untracked.

Goal: Opus 5.5 as the main model with Haiku 5.5 subagents by default, and a one-command, session-only
switch to GLM-5.4 with GLM-5.3-Flash subagents, all driven by a pair list in config.yaml.

Architecture: a local plugin `model-pairs` registers a delegation backend `pairs`. A `pre_api_request`
hook records the model each session is running. When `delegate_task` spawns a child, the backend looks up the
delegating session's current main model, finds the pair whose `main` matches, and routes the child to that
pair's `sub` model. The main model itself is switched with Hermes's built-in `/model ... --session`, wrapped
in one quick-command alias per pair (`/pair-glm`, `/pair-claude`). So switching the main model also switches
the subagents, and nothing is written to config.yaml.

Tech stack: Python plugin for Hermes Agent v1.0.4 (install: `C:\Users\chara\AppData\Local\hermes\hermes-agent`),
public plugin APIs only: `ctx.register_delegation_provider`, `ctx.register_hook`, `ctx.register_command`,
`ctx.register_cli_command`. Tests: pytest, run through `uv` on top of the Hermes venv.

---

## Decisions

| # | Question | Decision | Why |
|---|----------|----------|-----|
| D1 | How does a switch change the main model? | Built-in `/model <main> --provider <p> --session`, exposed as a quick-command alias `/pair-<name>` per pair. | On Hermes 1.0.4 the classic CLI runs plugin slash commands in the gateway process (`hermes_cli/gateway_plugin_commands.py`), away from the CLI object that owns `/model` (`hermes_cli/cli_model_switch_mixin.py:_handle_model_switch`). A plugin command cannot switch the main model through a public API. `/model --session` is the supported session-only switch. |
| D2 | How does the subagent model follow? | Derived from the delegating session's current main model (recorded by `pre_api_request`), not stored as separate session state. | One source of truth. `/model reset`, `/model x --once` and the picker all keep the subagent in step with no extra code. |
| D3 | Where do the pairs live? | `delegation.backends.pairs` in config.yaml (`pairs:` mapping + `default:`). | The `DelegationProvider.settings()` convention. Core passes this block to `route_task` on every spawn, so config edits apply without a restart. |
| D4 | Main model with no pair (e.g. a fallback provider took over, or a manual `/model gpt-x`)? | The child uses the `delegation` section, exactly like the built-in `default` backend. | Never silently picks a model from a different pair. |
| D5 | Persistent ("global") switch? | `hermes pairs default <name>` writes `model.default` / `model.provider` and the pair default. Not offered from inside a chat. | Matches the request: chat switches are session-only; changing the startup pair is a deliberate CLI action. |
| D6 | Command names | Slash `/pairs` (status), quick commands `/pair-<name>`, CLI `hermes pairs`. | No collision found: built-in CLI has `pairing`, not `pairs`. Task 0.4 re-checks. |
| D7 | Verification depth | Unit tests for the pure rules and the backend, one real-plugin-manager test, one CLI subprocess test, then live checks. No extra review rounds. | User preference: proportionate verification. |

Earlier proposal changed: the reply before this plan suggested `/pair glm` as a plugin command that switches
both models. D1 explains why that is not possible through the plugin API, so the switch is `/pair-glm`
(a quick command, hyphenated) and `/pairs` only shows status.

## Facts this plan relies on (checked 2026-12-15 against the installed Hermes)

- Hermes Agent v1.0.4, stable. Plugins dir: `C:\Users\chara\AppData\Local\hermes\plugins\`. Enabled plugins are
  listed in `plugins.enabled`; `hermes plugins enable <name>` exists.
- Current config: `model.default: claude-opus-5-5`, `model.provider: anthropic`, `model.reasoning_effort: high`;
  `delegation.model: glm-5.4`, `delegation.provider: zai`, `delegation.reasoning_effort: max`,
  `delegation.backend: default`, no `delegation.backends`, no `quick_commands`.
- `agent/delegation_provider.py`: `DelegationProvider.route_task(task, config)` returns a route dict
  (`model`, `provider`, `base_url`, `api_mode`, `reasoning_effort`, `label`, ...). `config` is the `delegation`
  section; `self.settings(config)` is `delegation.backends.<name>`. Keys outside `ROUTE_KEYS` are dropped by
  `agent/subagents/routes.py:_clean_route`.
- `plugins/delegation/default/__init__.py`: the default backend returns `{k: v for k, v in config.items() if k != "service_tier"}`.
- `agent/delegation_backends.py:pinned_backend`: a session keeps the backend its tools were built with.
  Changing `delegation.backend` takes effect from the next session (`/new`).
- `agent/turn_api_request.py:85-110`: `pre_api_request` hook kwargs include `session_id`, `model`, `provider`.
- `agent/delegation_context.py:43`: `is_delegated_child_context()` is True while a child runs.
- `gateway/session_context.py:269`: `get_session_env("HERMES_SESSION_ID", "")` reads the bound session id.
- `cli.py:1256-1265`: quick command `type: alias` re-dispatches `"{target} {user_args}"`.
- `cli_model_switch_mixin.py:1018-1033`: `/model <name> --provider <p> --session` switches for this session only.
- `/model reset` goes back to config.yaml's model.
- `hermes_cli/config.py`: `is_managed`, `format_managed_message`, `get_config_path`,
  `require_readable_config_before_write`, `atomic_config_write`, `load_config_readonly`. There is no
  `update_user_config` in 1.0.4.
- Plugin handler for `hermes <cmd>` returns an int that becomes the exit code (advanced-delegation's
  `test_register.py` relies on it).
- The Hermes venv has no pytest. This works (proven on advanced-delegation, 3 passed):
  `PYTHONPATH=<hermes-agent> uv run --no-project --python <hermes-agent>/venv/Scripts/python.exe --with pytest python -m pytest ...`
- `hermes chat -q "..." --oneshot -m MODEL --provider PROVIDER` exists for one-shot live checks.
- INFO logs land in `C:\Users\chara\AppData\Local\hermes\logs\` (`logging.level: INFO`).

Unverified until Phase 0: the model id `glm-5.3-flash` on provider `zai`, and that `HERMES_SESSION_ID` is bound
to the delegating session while `route_task` runs (the code falls back to "latest main model" if not).

## Shell setup used by every command below (git-bash)

```bash
unset PYTHONPATH
export TMPDIR="$LOCALAPPDATA/hermes/cache/scratch"
export HA="C:/Users/chara/AppData/Local/hermes/hermes-agent"
export MP="C:/Users/chara/AppData/Local/hermes/plugins/model-pairs"
mp_test() { (cd "$MP" && PYTHONPATH="$HA" uv run --no-project --python "$HA/venv/Scripts/python.exe" --with pytest python -m pytest -q -p no:cacheprovider "$@"); }
```

## Files

All new, under `C:\Users\chara\AppData\Local\hermes\plugins\model-pairs\`:

| File | Role |
|------|------|
| `plugin.yaml` | Manifest |
| `__init__.py` | `register(ctx)` |
| `pairs.py` | Pure rules: parse, match, subagent route, switch command |
| `tracker.py` | Session -> main model record (hook callback) |
| `provider.py` | `PairsDelegationProvider` (`delegation.backend: pairs`) |
| `slash.py` | `/pairs` status text |
| `cli.py` | `hermes pairs show / check / install / default NAME` |
| `README.md` | Usage and rollback |
| `pytest.ini`, `tests/conftest.py`, `tests/test_pairs.py`, `tests/test_provider.py`, `tests/test_register.py` | Tests |

Modified (Phase 4 only): `C:\Users\chara\AppData\Local\hermes\config.yaml` through `hermes config set` and
`hermes pairs install`. A backup is taken first.

---

## Phase 0: Baseline and facts

### Task 0.1: Back up config.yaml

Run:
```bash
cp "$LOCALAPPDATA/hermes/config.yaml" "$TMPDIR/config.yaml.before-model-pairs"
ls -l "$TMPDIR/config.yaml.before-model-pairs"
```
Expected: the file exists with the same size as the original.

### Task 0.2: Confirm both subagent model ids answer

Run:
```bash
hermes chat -q "Reply with the single word OK" --oneshot -m claude-haiku-5-5 --provider anthropic
hermes chat -q "Reply with the single word OK" --oneshot -m glm-5.3-flash --provider zai
```
Expected: `OK` from each. If `glm-5.3-flash` is rejected, open `/model` in an interactive session, read the
exact Flash id from the zai list, and use it everywhere this plan says `glm-5.3-flash` (Task 4.2 and the
config only; the tests use their own fixture values). Stop and ask the user if no Flash model is listed.

### Task 0.3: Prove the test runner

Run: `cd "$LOCALAPPDATA/hermes/plugins/advanced-delegation" && PYTHONPATH="$HA" uv run --no-project --python "$HA/venv/Scripts/python.exe" --with pytest python -m pytest -q -p no:cacheprovider tests/test_register.py`
Expected: `3 passed`.

### Task 0.4: Check names are free

Run:
```bash
hermes --help | grep -E "^\s+pairs\b" || echo "hermes pairs: free"
grep -rnE "\"pairs\"|'pairs'" "$HA/hermes_cli/commands.py" || echo "/pairs: free"
ls "$LOCALAPPDATA/hermes/skills" | grep -E "^pair" || echo "no pair* skill"
```
Expected: the three "free" lines. If `commands.py` doesn't exist, run
`grep -rln "CommandDef(" "$HA/hermes_cli" | head` to find the command registry and grep that file instead.

---

## Phase 1: Plugin skeleton and pure rules

### Task 1.1: Manifest, register() and test bootstrap

Objective: an importable, loadable plugin package with a test harness.

Create `plugin.yaml`:
```yaml
name: model-pairs
label: Model Pairs
kind: standalone
version: 0.1.0
author: local
description: >
  Pairs each main model with a subagent model. delegation.backend: pairs
  routes every delegate_task child to the model paired with the delegating
  session's current main model. Switch the main model for one session with the
  /pair-<name> quick commands (built-in /model --session); subagents follow.
requires_hermes: ">=1.0.4"
provides_tools: []
provides_hooks:
  - pre_api_request
```

Create `__init__.py`:
```python
"""Model Pairs: each main model brings its own subagent model (``delegation.backend: pairs``).

* ``provider.py``: the ``pairs`` delegation backend.
* ``tracker.py``: the ``pre_api_request`` hook that records each session's current main model.
* ``slash.py``: ``/pairs`` (status). ``cli.py``: ``hermes pairs show|check|install|default``.

The main model is switched by Hermes's own ``/model ... --session`` (quick commands ``/pair-<name>``,
written by ``hermes pairs install``); this plugin never changes it.
"""

from __future__ import annotations

import logging

logger = logging.getLogger(__name__)


def register(ctx) -> None:
    try:
        from .provider import PairsDelegationProvider
    except ModuleNotFoundError as exc:
        if exc.name != "agent.delegation_provider":
            raise
        logger.warning("model-pairs needs a Hermes core with pluggable delegation providers; inactive.")
        return
    from . import cli, slash, tracker
    ctx.register_delegation_provider(PairsDelegationProvider())
    ctx.register_hook("pre_api_request", tracker.on_pre_api_request)
    ctx.register_command("pairs", slash.handle, description="Show model pairs and the pair this session follows",
                         args_hint="")
    ctx.register_cli_command(name="pairs", help="Main/subagent model pairs", setup_fn=cli.setup_parser,
                             handler_fn=cli.handle,
                             description="show | check | install | default NAME")
```

Create `pytest.ini`:
```ini
[pytest]
testpaths = tests
addopts = --import-mode=importlib
```

Create `tests/conftest.py`:
```python
"""Load the plugin directory as package ``model_pairs_plugin`` (as Hermes does) and isolate HERMES_HOME."""

from __future__ import annotations

import copy
import importlib.util
import sys
from pathlib import Path

import pytest

PACKAGE = "model_pairs_plugin"
_ROOT = Path(__file__).resolve().parents[1]

# Keep the plugin root off sys.path so its modules never shadow Hermes core modules.
sys.path[:] = [p for p in sys.path if Path(p or ".").resolve() != _ROOT]

PAIRS = {
    "default": "claude",
    "pairs": {
        "claude": {"main": {"provider": "anthropic", "model": "claude-opus-5-5"},
                   "sub": {"provider": "anthropic", "model": "claude-haiku-5-5"}},
        "glm": {"main": {"provider": "zai", "model": "glm-5.4"},
                "sub": {"provider": "zai", "model": "glm-5.3-flash", "reasoning_effort": "low"}},
    },
}


def _load_plugin_package():
    if PACKAGE in sys.modules:
        return sys.modules[PACKAGE]
    spec = importlib.util.spec_from_file_location(
        PACKAGE, _ROOT / "__init__.py", submodule_search_locations=[str(_ROOT)])
    module = importlib.util.module_from_spec(spec)
    sys.modules[PACKAGE] = module
    spec.loader.exec_module(module)
    return module


_load_plugin_package()


@pytest.fixture
def plugin_root() -> Path:
    return _ROOT


@pytest.fixture
def pairs_settings() -> dict:
    return copy.deepcopy(PAIRS)


@pytest.fixture
def delegation(pairs_settings) -> dict:
    """A ``delegation`` section shaped like the user's real one, with the pairs block added."""
    return {"backend": "pairs", "model": "glm-5.4", "provider": "zai", "base_url": "", "api_key": "",
            "reasoning_effort": "max", "max_iterations": 90, "service_tier": "fast",
            "backends": {"pairs": pairs_settings}}


@pytest.fixture(autouse=True)
def _hermes_home(tmp_path, monkeypatch):
    """Every test gets its own HOME and profile home, so nothing reads the real config."""
    monkeypatch.setenv("HOME", str(tmp_path / "os-home"))
    monkeypatch.setenv("HERMES_HOME", str(tmp_path / "os-home" / ".hermes"))
    (tmp_path / "os-home" / ".hermes").mkdir(parents=True)


class _RootIsNotATestPackage:
    """The root has an ``__init__.py`` with relative imports; collect it as a plain directory."""

    @pytest.hookimpl(tryfirst=True)
    def pytest_collect_directory(self, path, parent):
        if Path(path).resolve() == _ROOT:
            return pytest.Dir.from_parent(parent, path=path)
        return None


def pytest_configure(config):
    if not config.pluginmanager.has_plugin("model-pairs-root"):
        config.pluginmanager.register(_RootIsNotATestPackage(), "model-pairs-root")
```

Verify: `mp_test` -> `no tests ran` (exit code 5) with no import error.

### Task 1.2: Pure rules (`pairs.py`)

Objective: parse the settings, match a main model, build the child route, build the switch command.

Step 1, write the failing tests: create `tests/test_pairs.py`:
```python
"""Pure rules: parse, match, subagent route, switch command."""

from __future__ import annotations

from model_pairs_plugin import pairs as rules


def test_parse_reads_both_pairs_and_the_default(pairs_settings):
    pairs, default, problems = rules.parse(pairs_settings)
    assert [p.name for p in pairs] == ["claude", "glm"]
    assert default == "claude" and problems == []


def test_parse_reports_incomplete_pairs_and_unknown_default():
    pairs, _default, problems = rules.parse({"default": "x", "pairs": {"bad": {"main": {"model": "m"}}}})
    assert pairs == []
    assert problems == ["pair 'bad' needs main.model and sub.model", "default pair 'x' is not defined"]


def test_parse_reports_a_missing_block():
    assert rules.parse({}) == ([], "", ["delegation.backends.pairs.pairs is missing or empty"])


def test_match_uses_model_and_provider_case_insensitively(pairs_settings):
    pairs, _, _ = rules.parse(pairs_settings)
    assert rules.match(pairs, "GLM-5.4", "ZAI").name == "glm"
    assert rules.match(pairs, "glm-5.4", "openrouter") is None
    assert rules.match(pairs, "gpt-x", "openai") is None


def test_sub_route_replaces_the_endpoint_and_keeps_the_rest(pairs_settings, delegation):
    pairs, _, _ = rules.parse(pairs_settings)
    route = rules.sub_route(pairs[1], delegation)
    assert (route["provider"], route["model"]) == ("zai", "glm-5.3-flash")
    assert route["reasoning_effort"] == "low"          # the pair's own effort wins
    assert route["max_iterations"] == 90               # lifecycle settings are kept
    assert "base_url" not in route and "api_key" not in route and "service_tier" not in route
    assert route["label"] == "pair glm: zai/glm-5.3-flash"


def test_sub_route_keeps_the_delegation_effort_when_the_pair_sets_none(pairs_settings, delegation):
    pairs, _, _ = rules.parse(pairs_settings)
    assert rules.sub_route(pairs[0], delegation)["reasoning_effort"] == "max"


def test_sub_route_without_a_sub_provider_uses_the_parent_provider():
    pairs, _, _ = rules.parse({"pairs": {"p": {"main": {"model": "a"}, "sub": {"model": "b"}}}})
    assert rules.sub_route(pairs[0], {}, parent_provider="zai")["provider"] == "zai"


def test_switch_command_is_session_only(pairs_settings):
    pairs, _, _ = rules.parse(pairs_settings)
    assert rules.switch_command(pairs[1]) == "/model glm-5.4 --provider zai --session"
```

Step 2: `mp_test tests/test_pairs.py` -> FAIL: `ImportError: cannot import name 'pairs'`.

Step 3, create `pairs.py`:
```python
"""Pure rules for model pairs: read the settings, find the pair whose main model is running, build the
subagent route, and the session-only /model command that switches to a pair. No Hermes imports."""

from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any, Mapping, Optional

#: Optional per-side keys passed through to the subagent route.
EXTRA_KEYS = ("base_url", "api_mode", "reasoning_effort")
#: Keys of the delegation section that describe its own endpoint; a matched pair replaces them.
ENDPOINT_KEYS = frozenset({"provider", "model", "base_url", "api_key", "api_mode", "request_overrides"})


@dataclass(frozen=True)
class Side:
    model: str
    provider: str = ""
    extra: Mapping[str, str] = field(default_factory=dict)

    def label(self) -> str:
        return f"{self.provider}/{self.model}" if self.provider else self.model


@dataclass(frozen=True)
class Pair:
    name: str
    main: Side
    sub: Side


def _text(value: Any) -> str:
    return value.strip() if isinstance(value, str) else ""


def _side(raw: Any) -> Optional[Side]:
    if not isinstance(raw, Mapping) or not _text(raw.get("model")):
        return None
    extra = {key: _text(raw.get(key)) for key in EXTRA_KEYS if _text(raw.get(key))}
    return Side(_text(raw.get("model")), _text(raw.get("provider")), extra)


def parse(settings: Mapping[str, Any]) -> tuple[list[Pair], str, list[str]]:
    """``(pairs, default pair name, problems)`` from ``delegation.backends.pairs``."""
    raw = settings.get("pairs") if isinstance(settings, Mapping) else None
    if not isinstance(raw, Mapping) or not raw:
        return [], "", ["delegation.backends.pairs.pairs is missing or empty"]
    pairs: list[Pair] = []
    problems: list[str] = []
    for name, entry in raw.items():
        main = _side(entry.get("main")) if isinstance(entry, Mapping) else None
        sub = _side(entry.get("sub")) if isinstance(entry, Mapping) else None
        if main is None or sub is None:
            problems.append(f"pair {name!r} needs main.model and sub.model")
            continue
        pairs.append(Pair(str(name), main, sub))
    default = _text(settings.get("default"))
    if default and default not in {pair.name for pair in pairs}:
        problems.append(f"default pair {default!r} is not defined")
    return pairs, default, problems


def match(pairs: list[Pair], model: str, provider: str = "") -> Optional[Pair]:
    """The first pair whose main side is ``model`` (and ``provider``, when the pair names one)."""
    model, provider = _text(model).lower(), _text(provider).lower()
    for pair in pairs:
        if pair.main.model.lower() == model and (not pair.main.provider or pair.main.provider.lower() == provider):
            return pair
    return None


def sub_route(pair: Pair, delegation: Mapping[str, Any], parent_provider: str = "") -> dict[str, Any]:
    """The ``delegation`` section's non-endpoint settings with the pair's subagent model on top."""
    route = {k: v for k, v in delegation.items() if k not in ENDPOINT_KEYS and k != "service_tier"}
    route["model"] = pair.sub.model
    provider = pair.sub.provider or _text(parent_provider)
    if provider:
        route["provider"] = provider
    route.update(pair.sub.extra)
    route["label"] = f"pair {pair.name}: {pair.sub.label()}"
    return route


def switch_command(pair: Pair) -> str:
    """The built-in, session-only /model command that makes ``pair`` this session's main model."""
    command = f"/model {pair.main.model}"
    if pair.main.provider:
        command += f" --provider {pair.main.provider}"
    return command + " --session"
```

Step 4: `mp_test tests/test_pairs.py` -> all passed.

---

## Phase 2: Tracker and delegation backend

### Task 2.1: Tracker and `PairsDelegationProvider`

Objective: record each session's main model; route children by it.

Step 1, create `tests/test_provider.py`:
```python
"""The backend routes each child by the delegating session's current main model."""

from __future__ import annotations

import pytest

pytest.importorskip("agent.delegation_provider", reason="Hermes core without pluggable delegation providers")

from model_pairs_plugin import tracker  # noqa: E402
from model_pairs_plugin.provider import PairsDelegationProvider  # noqa: E402


@pytest.fixture(autouse=True)
def _fresh_tracker():
    tracker.clear()
    yield
    tracker.clear()


def _bind(monkeypatch, session_id: str) -> None:
    monkeypatch.setattr(tracker, "bound_session_id", lambda: session_id)


def _route(delegation):
    return PairsDelegationProvider().route_task({"goal": "g", "index": 0}, delegation)


def test_the_glm_session_gets_glm_flash(monkeypatch, delegation):
    tracker.on_pre_api_request(session_id="s-glm", model="glm-5.4", provider="zai")
    tracker.on_pre_api_request(session_id="s-claude", model="claude-opus-5-5", provider="anthropic")
    _bind(monkeypatch, "s-glm")
    route = _route(delegation)
    assert (route["provider"], route["model"]) == ("zai", "glm-5.3-flash")


def test_the_claude_session_gets_haiku(monkeypatch, delegation):
    tracker.on_pre_api_request(session_id="s-claude", model="claude-opus-5-5", provider="anthropic")
    tracker.on_pre_api_request(session_id="s-glm", model="glm-5.4", provider="zai")
    _bind(monkeypatch, "s-claude")
    route = _route(delegation)
    assert (route["provider"], route["model"]) == ("anthropic", "claude-haiku-5-5")


def test_a_switch_mid_session_moves_the_subagent_too(monkeypatch, delegation):
    _bind(monkeypatch, "s")
    tracker.on_pre_api_request(session_id="s", model="claude-opus-5-5", provider="anthropic")
    assert _route(delegation)["model"] == "claude-haiku-5-5"
    tracker.on_pre_api_request(session_id="s", model="glm-5.4", provider="zai")   # after /pair-glm
    assert _route(delegation)["model"] == "glm-5.3-flash"


def test_an_unbound_session_falls_back_to_the_latest_main_model(monkeypatch, delegation):
    tracker.on_pre_api_request(session_id="s-glm", model="glm-5.4", provider="zai")
    _bind(monkeypatch, "")
    assert _route(delegation)["model"] == "glm-5.3-flash"


def test_an_unpaired_main_model_uses_the_delegation_section(monkeypatch, delegation):
    tracker.on_pre_api_request(session_id="s", model="gpt-x", provider="openai")
    _bind(monkeypatch, "s")
    route = _route(delegation)
    assert (route["provider"], route["model"]) == ("zai", "glm-5.4")


def test_subagent_calls_are_not_recorded(monkeypatch):
    monkeypatch.setattr(tracker, "_in_delegated_child", lambda: True)
    tracker.on_pre_api_request(session_id="child", model="claude-haiku-5-5", provider="anthropic")
    assert tracker.lookup("child") is None
```

Step 2: `mp_test tests/test_provider.py` -> FAIL: `ImportError` for `tracker`.

Step 3, create `tracker.py`:
```python
"""Which main model each session last called, recorded from the ``pre_api_request`` hook.

Kept in memory in the process that runs the agents (the gateway on a rewired CLI), never written
anywhere: a restart forgets it, and the session's next model call records it again. A delegating
session has always made a model call (the one that asked for ``delegate_task``) before a child is routed.
"""

from __future__ import annotations

import threading
from collections import OrderedDict
from typing import Any, Optional

_MAX_SESSIONS = 256
_lock = threading.Lock()
_seen: "OrderedDict[str, tuple[str, str]]" = OrderedDict()


def _in_delegated_child() -> bool:
    try:
        from agent.delegation_context import is_delegated_child_context
        return bool(is_delegated_child_context())
    except Exception:
        return False


def record(session_id: str, model: str, provider: str = "") -> None:
    if not session_id or not model:
        return
    with _lock:
        _seen[session_id] = (str(model), str(provider or ""))
        _seen.move_to_end(session_id)
        while len(_seen) > _MAX_SESSIONS:
            _seen.popitem(last=False)


def on_pre_api_request(session_id: str = "", model: str = "", provider: str = "", **_: Any) -> None:
    """Hook callback. A subagent's own calls are skipped, so only main models are recorded."""
    if not _in_delegated_child():
        record(session_id, model, provider)


def lookup(session_id: str) -> Optional[tuple[str, str]]:
    with _lock:
        return _seen.get(session_id) if session_id else None


def latest() -> Optional[tuple[str, str]]:
    with _lock:
        return next(reversed(_seen.values()), None)


def bound_session_id() -> str:
    try:
        from gateway.session_context import get_session_env
        return get_session_env("HERMES_SESSION_ID", "") or ""
    except Exception:
        return ""


def current_parent() -> tuple[Optional[tuple[str, str]], str]:
    """``((model, provider) or None, how)`` for the session delegating right now."""
    seen = lookup(bound_session_id())
    if seen is not None:
        return seen, "session"
    return latest(), "latest"


def clear() -> None:
    with _lock:
        _seen.clear()
```

Create `provider.py`:
```python
"""``delegation.backend: pairs``: each subagent runs on the model paired with the session's main model."""

from __future__ import annotations

import logging
from typing import Any, Mapping

from agent.delegation_provider import DelegationProvider

from . import pairs as rules
from . import tracker

logger = logging.getLogger(__name__)
NAME = "pairs"


def default_route(config: Mapping[str, Any]) -> dict[str, Any]:
    """The built-in default backend's answer: the ``delegation`` section as-is."""
    return {k: v for k, v in config.items() if k != "service_tier"}


class PairsDelegationProvider(DelegationProvider):
    @property
    def name(self) -> str:
        return NAME

    @property
    def display_name(self) -> str:
        return "Model pairs"

    @property
    def summary(self) -> str:
        return "Each subagent uses the model paired with the session's current main model."

    def route_task(self, task: Mapping[str, Any], config: Mapping[str, Any]) -> dict[str, Any]:
        pair_list, _default, problems = rules.parse(self.settings(config))
        for problem in problems:
            logger.warning("model-pairs: %s", problem)
        seen, how = tracker.current_parent()
        pair = rules.match(pair_list, *seen) if seen else None
        if pair is None:
            logger.info("model-pairs: no pair for main model %s (found by %s); using the delegation section",
                        seen, how)
            return default_route(config)
        logger.info("model-pairs: task %s -> pair %s, sub %s (main found by %s)",
                    task.get("index"), pair.name, pair.sub.label(), how)
        return rules.sub_route(pair, config, parent_provider=seen[1])
```

Step 4: `mp_test` -> all tests in `test_pairs.py` and `test_provider.py` pass.

---

## Phase 3: `/pairs` status and `hermes pairs` CLI

### Task 3.1: `slash.py` and `cli.py`

Create `slash.py`:
```python
"""``/pairs``: the configured pairs, and which one this session's subagents follow."""

from __future__ import annotations

from typing import Any, Mapping, Optional

from . import pairs as rules
from . import tracker


def _mapping(parent: Mapping[str, Any], key: str) -> Mapping[str, Any]:
    value = parent.get(key) if isinstance(parent, Mapping) else None
    return value if isinstance(value, Mapping) else {}


def settings_of(config: Mapping[str, Any]) -> Mapping[str, Any]:
    return _mapping(_mapping(_mapping(config, "delegation"), "backends"), "pairs")


def status_text(config: Mapping[str, Any], seen: Optional[tuple[str, str]]) -> str:
    pair_list, default, problems = rules.parse(settings_of(config))
    lines = ["Model pairs"]
    if _mapping(config, "delegation").get("backend") != "pairs":
        lines.append("  ! delegation.backend is not 'pairs': subagents ignore these pairs "
                     "(run `hermes pairs install`, then /new).")
    for pair in pair_list:
        mark = "  (default)" if pair.name == default else ""
        lines.append(f"  {pair.name:<10} main {pair.main.label():<30} -> sub {pair.sub.label()}{mark}")
    lines += [f"  ! {problem}" for problem in problems]
    if seen is None:
        lines.append("This session has not called a model yet.")
    else:
        pair = rules.match(pair_list, *seen)
        main = f"{seen[1]}/{seen[0]}" if seen[1] else seen[0]
        lines.append(f"This session: main {main} -> " + (
            f"subagents use {pair.sub.label()} (pair {pair.name})" if pair
            else "no pair matches; subagents use the delegation section"))
    if pair_list:
        lines.append("Switch this session: " + ", ".join(f"/pair-{p.name}" for p in pair_list)
                     + "   Back to config.yaml's model: /model reset")
    return "\n".join(lines)


def handle(raw_args: str = "", session_key: str = "", **_: Any) -> str:
    from hermes_cli.config import load_config_readonly
    seen = tracker.lookup(session_key) or tracker.lookup(tracker.bound_session_id())
    return status_text(load_config_readonly() or {}, seen)
```

Create `cli.py`:
```python
"""``hermes pairs show | check | install | default NAME``."""

from __future__ import annotations

import sys
from typing import Any, Callable, Mapping

from . import pairs as rules
from .slash import settings_of, status_text

_USAGE = "usage: hermes pairs {show,check,install,default NAME}"


def setup_parser(parser) -> None:
    sub = parser.add_subparsers(dest="pairs_command", metavar="<command>")
    sub.add_parser("show", help="Print the pairs")
    sub.add_parser("check", help="Check the setup (exit 1 on problems)")
    sub.add_parser("install", help="Set delegation.backend: pairs and add a /pair-<name> quick command per pair")
    default = sub.add_parser("default", help="Make NAME the pair new sessions start on (writes model.default)")
    default.add_argument("name", metavar="NAME")
    parser.set_defaults(func=handle)


def _config() -> Mapping[str, Any]:
    from hermes_cli.config import load_config_readonly
    return load_config_readonly() or {}


def _child(parent: dict, key: str) -> dict:
    if not isinstance(parent.get(key), dict):
        parent[key] = {}
    return parent[key]


def _write(mutate: Callable[[dict], None]) -> None:
    """Hermes's own guarded writer: keeps comments and every other setting."""
    from hermes_cli import config
    if config.is_managed():
        raise RuntimeError(config.format_managed_message("change model pairs"))
    path = config.get_config_path()
    data = config.require_readable_config_before_write(path)
    mutate(data)
    path.parent.mkdir(parents=True, exist_ok=True)
    config.atomic_config_write(path, data)


def problems(config: Mapping[str, Any]) -> list[str]:
    pair_list, default, found = rules.parse(settings_of(config))
    delegation = config.get("delegation") if isinstance(config.get("delegation"), Mapping) else {}
    if delegation.get("backend") != "pairs":
        found.append("delegation.backend is not 'pairs' (run `hermes pairs install`)")
    quick = config.get("quick_commands") if isinstance(config.get("quick_commands"), Mapping) else {}
    for pair in pair_list:
        entry = quick.get(f"pair-{pair.name}")
        if not isinstance(entry, Mapping) or entry.get("target") != rules.switch_command(pair):
            found.append(f"quick command /pair-{pair.name} is missing or stale (run `hermes pairs install`)")
    model = config.get("model") if isinstance(config.get("model"), Mapping) else {}
    start = rules.match(pair_list, model.get("default", ""), model.get("provider", ""))
    if default and (start is None or start.name != default):
        found.append(f"model.default/model.provider is not pair {default!r}'s main model "
                     f"(run `hermes pairs default {default}`)")
    return found


def handle(args) -> int:
    command = getattr(args, "pairs_command", None)
    if command in (None, "show"):
        print(status_text(_config(), None))
        return 0
    if command == "check":
        found = problems(_config())
        for problem in found:
            print(f"  ! {problem}")
        print("model-pairs: OK" if not found else f"model-pairs: {len(found)} problem(s)")
        return 1 if found else 0
    pair_list, _default, parse_problems = rules.parse(settings_of(_config()))
    if parse_problems or not pair_list:
        print("\n".join(f"  ! {p}" for p in parse_problems) or "  ! no pairs defined", file=sys.stderr)
        return 1
    if command == "install":
        def install(data: dict) -> None:
            _child(data, "delegation")["backend"] = "pairs"
            quick = _child(data, "quick_commands")
            for pair in pair_list:
                quick[f"pair-{pair.name}"] = {"type": "alias", "target": rules.switch_command(pair)}
        _write(install)
        print("delegation.backend: pairs; quick commands: "
              + ", ".join(f"/pair-{p.name}" for p in pair_list) + ". Start a new session (/new) to use them.")
        return 0
    if command == "default":
        pair = next((p for p in pair_list if p.name == args.name), None)
        if pair is None:
            print(f"Unknown pair {args.name!r}; pairs: {', '.join(p.name for p in pair_list)}", file=sys.stderr)
            return 1

        def make_default(data: dict) -> None:
            model = _child(data, "model")
            model["default"] = pair.main.model
            if pair.main.provider:
                model["provider"] = pair.main.provider
            _child(_child(_child(data, "delegation"), "backends"), "pairs")["default"] = pair.name
        _write(make_default)
        print(f"New sessions start on pair {pair.name}: main {pair.main.label()}, subagents {pair.sub.label()}.")
        return 0
    print(_USAGE)
    return 0
```

### Task 3.2: Registration and CLI tests

Step 1, create `tests/test_register.py`:
```python
"""The real plugin manager loads the plugin; ``hermes pairs`` works end to end in a temp HERMES_HOME."""

from __future__ import annotations

import os
import shutil
import subprocess
import sys

import pytest

pytest.importorskip("agent.delegation_provider", reason="Hermes core without pluggable delegation providers")

import hermes_yaml as yaml  # noqa: E402


def _install(tmp_path, plugin_root, extra: dict):
    home = tmp_path / "os-home" / ".hermes"
    shutil.copytree(plugin_root, home / "plugins" / "model-pairs",
                    ignore=shutil.ignore_patterns("tests", "__pycache__", ".pytest_cache"))
    (home / "config.yaml").write_text(
        yaml.safe_dump({"plugins": {"enabled": ["model-pairs"]}, **extra}), encoding="utf-8")
    return home


def test_the_plugin_manager_registers_the_backend_and_the_slash_command(tmp_path, plugin_root, delegation):
    from agent.delegation_registry import backend_status
    from hermes_cli.plugins import PluginManager

    _install(tmp_path, plugin_root, {"delegation": delegation})
    manager = PluginManager()
    manager.discover_and_load()
    try:
        provider, reason = backend_status("pairs")
        assert reason == "" and provider.name == "pairs"
        text = manager._plugin_commands["pairs"]["handler"]("")
        assert "glm" in text and "/pair-glm" in text
    finally:
        manager.unload()


def test_hermes_pairs_install_check_and_default(tmp_path, plugin_root, delegation):
    home = _install(tmp_path, plugin_root, {
        "delegation": {**delegation, "backend": "default"},
        "model": {"default": "claude-opus-5-5", "provider": "anthropic"}})
    env = {**os.environ, "HOME": str(tmp_path / "os-home"), "HERMES_HOME": str(home)}

    def run(*args):
        return subprocess.run([sys.executable, "-m", "hermes_cli.main", "pairs", *args], env=env,
                              capture_output=True, text=True, encoding="utf-8", timeout=120,
                              stdin=subprocess.DEVNULL)

    def saved():
        return yaml.safe_load((home / "config.yaml").read_text(encoding="utf-8"))

    before = run("check")
    assert before.returncode == 1 and "delegation.backend is not 'pairs'" in before.stdout
    assert run("install").returncode == 0
    after = run("check")
    assert after.returncode == 0, after.stdout + after.stderr
    assert saved()["quick_commands"]["pair-glm"] == {
        "type": "alias", "target": "/model glm-5.4 --provider zai --session"}
    assert run("default", "glm").returncode == 0
    assert (saved()["model"]["default"], saved()["model"]["provider"]) == ("glm-5.4", "zai")
    assert run("check").returncode == 0
```

Step 2: `mp_test` -> every test passes. If `manager._plugin_commands["pairs"]` has another shape, read
`hermes_cli/plugins_context.py:543` (`register_command`) and adapt the lookup. Don't change the plugin to fit the test.

---

## Phase 4: Install on the real profile

### Task 4.1: Enable the plugin

Run: `hermes plugins enable model-pairs && hermes plugins list | grep -i model-pairs`
Expected: model-pairs listed as enabled, no load error. If it shows an error, read the newest lines of
`$LOCALAPPDATA/hermes/logs/agent.log` and fix the plugin before going further.

### Task 4.2: Add the pairs to config.yaml

Run (use the Flash id confirmed in Task 0.2):
```bash
hermes config set delegation.backends.pairs.default claude
hermes config set delegation.backends.pairs.pairs.claude.main.provider anthropic
hermes config set delegation.backends.pairs.pairs.claude.main.model claude-opus-5-5
hermes config set delegation.backends.pairs.pairs.claude.sub.provider anthropic
hermes config set delegation.backends.pairs.pairs.claude.sub.model claude-haiku-5-5
hermes config set delegation.backends.pairs.pairs.glm.main.provider zai
hermes config set delegation.backends.pairs.pairs.glm.main.model glm-5.4
hermes config set delegation.backends.pairs.pairs.glm.sub.provider zai
hermes config set delegation.backends.pairs.pairs.glm.sub.model glm-5.3-flash
hermes config get delegation.backends --json
```
Expected: the JSON shows both pairs and `default: claude`. If `config set` won't create nested keys, add this
block by hand under the existing `delegation:` key in `C:\Users\chara\AppData\Local\hermes\config.yaml`:
```yaml
  backends:
    pairs:
      default: claude
      pairs:
        claude:
          main: {provider: anthropic, model: claude-opus-5-5}
          sub:  {provider: anthropic, model: claude-haiku-5-5}
        glm:
          main: {provider: zai, model: glm-5.4}
          sub:  {provider: zai, model: glm-5.3-flash}
```

### Task 4.3: Install and check

Run: `hermes pairs install && hermes pairs check && hermes pairs show`
Expected: `model-pairs: OK`, and `show` lists `claude ... (default)` and `glm`.
`model.default` is already `claude-opus-5-5` on `anthropic`, so `hermes pairs default` isn't needed.

Then: `diff "$TMPDIR/config.yaml.before-model-pairs" "$LOCALAPPDATA/hermes/config.yaml"`
Expected: only `delegation.backend`, `delegation.backends.pairs` and `quick_commands.pair-*` differ. Comments are kept.

---

## Phase 5: Live verification

Each check starts a new session, so the session's `delegate_task` is built with the `pairs` backend.
These checks use real tokens; keep the prompts tiny.

Prompt used below (call it P):
`Call delegate_task exactly once with goal "Reply with the single word PONG". Then print the route field of its result verbatim, and nothing else.`

### Task 5.1: Default pair (Opus main -> Haiku sub)

Run: `hermes chat -q "<P>" --oneshot`
Expected: the output contains `pair claude: anthropic/claude-haiku-5-5`, and
`grep -rh "model-pairs: task" "$LOCALAPPDATA/hermes/logs" | tail -1` shows `pair claude` and
`main found by session`.

If the log says `found by latest`, the session id isn't bound in `route_task`. Routing is still right for
one session at a time. Write this in the README's limits section and tell the user in the final summary;
don't try to fix it here.

### Task 5.2: GLM pair (GLM-5.4 main -> GLM-5.3-Flash sub)

Run: `hermes chat -q "<P>" --oneshot -m glm-5.4 --provider zai`
Expected: `pair glm: zai/glm-5.3-flash`.

### Task 5.3: Interactive switch is session-only

In an interactive `hermes` session (driven by the user, or by `terminal(background=True, pty=True)` +
`process_manage submit`):
1. `/pairs`: shows the claude pair as this session's pair after the first message (send `hi` first).
2. `/pair-glm`: the CLI prints the `/model` switch confirmation with "this session only".
3. Send P: the route is `pair glm: zai/glm-5.3-flash`.
4. `/model reset`, then P again: the route is `pair claude: anthropic/claude-haiku-5-5`.
5. `/new`, then P: the route is `pair claude: ...` (new sessions start on the default pair).
6. `diff` config.yaml against its state after Task 4.3 (copy it to `$TMPDIR/config.yaml.after-install` at the
   end of Task 4.3). Expected: no difference. Nothing in steps 1-5 wrote to config.yaml.

### Task 5.4: Regression check for the other delegation plugin

Run: `cd "$LOCALAPPDATA/hermes/plugins/advanced-delegation" && PYTHONPATH="$HA" uv run --no-project --python "$HA/venv/Scripts/python.exe" --with pytest python -m pytest -q -p no:cacheprovider tests/test_register.py`
Expected: `3 passed` (as in Task 0.3).

---

## Phase 6: README and rollback

### Task 6.1: Write `README.md`

Contents (plain, short):
- What it does: the three commands (`/pair-<name>`, `/pairs`, `hermes pairs ...`) and the config block from Task 4.2.
- Session-only: the main model switch is built-in `/model --session`, and subagents follow the main model.
  `hermes pairs default NAME` is the only command that changes what new sessions start on.
- Adding a pair: add a `delegation.backends.pairs.pairs.<name>` entry, run `hermes pairs install`, then `/new`.
- Limits:
  - A main model with no pair (fallback provider, manual `/model`) sends subagents to the `delegation` section
    (today `glm-5.4` on `zai`).
  - Only one delegation backend can be active, so advanced-delegation's `model_map` routes are unused while
    `backend: pairs` is set.
  - Quick commands are a classic-CLI feature; in the TUI or desktop app, use the `/model ... --session` line
    that `/pairs` prints.
  - Note the `found by latest` result from Task 5.1, if it happened.
- Rollback:
  ```bash
  hermes config set delegation.backend default
  hermes plugins disable model-pairs
  ```
  Optional: restore `$TMPDIR/config.yaml.before-model-pairs`, which also removes the pairs block and the quick
  commands. Restore it before the scratch dir prunes it (24 h idle), or copy it somewhere permanent first.

### Task 6.2: Final summary to the user

Report: files created, test result line from `mp_test`, results of 5.1-5.4, any deviations from this plan,
and the session-binding result (`found by session` or `latest`). No git commands.

---

## Risks and open questions

1. Reasoning effort: the `delegation` section sets `reasoning_effort: max`. Children inherit it unless a pair
   sets `sub.reasoning_effort`. If Haiku or Flash rejects `max`, the task is refused with a clear error. Then
   add `reasoning_effort: high` (or `low`) to that pair's `sub` and re-run Task 5.1/5.2.
2. Session binding: covered by Task 5.1. The "latest" fallback is only wrong when two sessions delegate at the
   same moment on different pairs.
3. Prompt cache: `/pair-<name>` breaks the prompt cache once, like any `/model` switch. The `pairs` backend
   adds no schema parameters, so `delegate_task`'s schema is the same as with the default backend.
4. Hermes updates: the plugin uses public plugin APIs only. `hermes pairs check` and the test suite are the
   first things to run after an update.
5. hermes-autoretry-limit: when it moves the main session to a fallback provider, that model has no pair, so
   children go to the `delegation` section. That's acceptable (D4), but the user should know.
