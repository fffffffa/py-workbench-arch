# Platform Architecture & Thin Base (`src/app/`) Specification

This reference covers the side-effect-free unified launcher, decoupled platform base responsibilities, PID+UUID atomic namespace persistence, explicit registry & acyclic DAG, JSON hot-reload caching, and optional UI/desktop adapters.

Organize files under `src/app/` freely according to project size — the rules below define **responsibility boundaries**, not fixed file counts or a mandatory UI stack.

---

## 1. Unified Entrypoint (`<app>.py` / `<AppName>.pyw`)

The root entrypoint routes headless CLI subcommands **before** importing any UI framework, and optionally launches a UI shell (desktop GUI, web server, or TUI) when invoked without CLI subcommands.

### Key Requirements
1. **Zero Import-Time Side Effects**: Perform runtime setup (e.g., Windows windowless stdio/subprocess guards) inside `main()`, never at module top level, so in-process tests importing the launcher never pollute process state.
2. **Strict CLI Routing & Safe Fallback**: Handle `-h`/`--help` at top level, dispatch known `<module_id>` commands to their headless CLI, and reject unknown commands/flags with exit code `2` (never silently importing a UI stack on a CLI typo).
3. **Pure-CLI vs UI-Enabled Projects**: Pure-CLI projects simply print usage and return `0` when called with no arguments; UI-enabled projects forward `args` (empty or a single `.<ext>` project container path) to `ui_main(args)`.

### Reference Pattern
```python
"""Unified entrypoint (headless CLI forwarding + optional UI launch)."""

from __future__ import annotations

import importlib
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent
if str(ROOT) not in sys.path:
    sys.path.insert(0, str(ROOT))


def _cli_routes() -> dict[str, str]:
    """Derive CLI dispatch routes from the single-source pure-Python MODULE_PACKAGE_MAP."""
    from src.app.registry import MODULE_PACKAGE_MAP

    routes: dict[str, str] = {}
    for mid, pkg in MODULE_PACKAGE_MAP.items():
        cli_mod = f"src.modules.{pkg}.cli.cli"
        routes[mid] = cli_mod
        routes[pkg] = cli_mod
    return routes


def main(argv: list[str] | None = None) -> int:
    # For Windows .pyw desktop apps, call _init_windowless_runtime() here (see Section 6).
    from src.app.registry import MODULE_PACKAGE_MAP

    args = sys.argv[1:] if argv is None else list(argv)
    if args:
        if args[0] in ("-h", "--help"):
            mods = ", ".join(sorted(MODULE_PACKAGE_MAP))
            print(f"Usage: {Path(__file__).name} [<module_id> <subcmd> ... | <project_file>]\nModules: {mods}")
            return 0
        routes = _cli_routes()
        if args[0] in routes:
            cli_mod = importlib.import_module(routes[args[0]])
            return int(cli_mod.main(args[1:]) or 0)
        # Only forward to optional UI when given a project container path (not an unknown flag/subcommand)
        is_project_arg = len(args) == 1 and not args[0].startswith("-") and Path(args[0]).suffix.lower() == ".<ext>"
        if not is_project_arg:
            print(f"Unknown command or option: {args[0]} (use --help to list CLI modules)", file=sys.stderr)
            return 2

    # Pure-CLI projects: print help & return 0 here instead of importing a UI shell.
    from src.app.shell import main as ui_main

    return int(ui_main(args) or 0)


if __name__ == "__main__":
    sys.exit(main())
```

---

## 2. Platform Base Responsibility Boundaries (`src/app/`)

Keep `src/app/` strictly limited to cross-cutting infrastructure; never place single-module business logic here. Keep persistence, config, and module registry **100% UI-free** so pure-CLI runs and headless tests never touch UI dependencies:

| Logical Layer | UI Imports Allowed? | Responsibility |
| :--- | :---: | :--- |
| **Registry & DAG** (`registry.py` or `project.py`) | **NO** | `MODULE_REGISTRY`, `MODULE_DEPENDENCIES`, `resolve_module_package()`, `get_downstream_modules()` |
| **Project & Config** (`project.py`) | **NO** | Project container (ZIP & dir), atomic namespace I/O, global metadata normalization, user config (`~/.<app>/config.json`), exception hooks |
| **UI Shell & Shared Components** *(optional)* | Yes | Presentation shell (`shell.py` / `web.py`), theming/tokens + public `clear_caches()`, shared widgets/components, lazy module mounting |

---

## 3. Project Container & Atomic Namespace Persistence

### Container Structure (Supports Single-File ZIP and Directory Modes)
```text
my_project.<ext>/
├── project.json                      # Canonical flat global metadata + module_baselines map
├── shared/                           # Optional cross-module shared payloads (single designated writer per file)
└── modules/<module_id>/              # Exclusively written by that module (scenarios.json, <scheme_id>/result.json)
```

### Atomic Write & Windows File-Lock Helper
Always use **PID + UUID unique** temp filenames (preventing intra-process concurrent collisions) and retry briefly on transient Windows `PermissionError` file locks:
```python
import os
import time
import uuid
from pathlib import Path


def atomic_write_bytes(dst: Path, data: bytes, *, retries: int = 4) -> None:
    """Write bytes atomically using a PID+UUID temp sibling with bounded Windows lock retries."""
    dst.parent.mkdir(parents=True, exist_ok=True)
    tmp = dst.with_name(f".{dst.name}.{os.getpid()}.{uuid.uuid4().hex[:8]}.tmp")
    try:
        tmp.write_bytes(data)
        attempts = max(1, retries)
        for attempt in range(attempts):
            try:
                os.replace(tmp, dst)
                return
            except PermissionError:
                if attempt + 1 >= attempts:
                    raise PermissionError(
                        f"Target file is read-only or locked by another application: {dst}"
                    ) from None
                time.sleep(0.05 * (2**attempt))
    except Exception:
        if tmp.exists():
            try:
                tmp.unlink()
            except OSError:
                pass
        raise
```
Use the exact same PID+UUID temp naming + bounded retry pattern when replacing ZIP containers.

### Namespace Persistence Rules
- **Dirty Tracking & Exclusive Write API**: Track dirty modules/shared files/meta separately; modules persist ONLY via `write_module_namespace(module_id, files_dict)` and `set_module_baseline(module_id, scheme_id)`.
- **Byte-for-Byte Preservation**: Copy untouched `modules/<other>/` and `shared/` entries verbatim when rewriting a ZIP archive.
- **Path Sanitization**: Normalize `/` separators and reject `..` traversal in relative keys.
- **Upstream Read Order (`read_upstream_result`)**: `<explicit_or_baseline_scheme_id>/result.json` -> `<scenarios.json active_scheme_id>/result.json` -> `result.json`.
- **Global User Config & Exception Hooks**: Store user prefs & recent projects in `~/.<app_slug>/config.json` (overridable by env var) via `atomic_write_bytes`; hook `sys.excepthook` & `threading.excepthook` (ignoring `KeyboardInterrupt`) cleanly without creating stray log files on disk.

---

## 4. Explicit Registry & Unidirectional Acyclic DAG

Never derive package names from `module_id` by string concatenation:
```python
MODULE_REGISTRY: tuple[tuple[str, str, str], ...] = (
    ("overview", "", "Overview"),
    ("mod_a", "m1_mod_a", "1. Module A"),
    ("mod_b", "m2_mod_b", "2. Module B"),
)
MODULE_PACKAGE_MAP: dict[str, str] = {mid: pkg for mid, pkg, _ in MODULE_REGISTRY if pkg}

MODULE_DEPENDENCIES: dict[str, tuple[str, ...]] = {
    "mod_a": (),
    "mod_b": ("mod_a",),
}
```
- Implement `get_downstream_modules(src_id)` via actual DAG traversal (BFS/DFS + `graphlib.TopologicalSorter`, never assuming `MODULE_REGISTRY` display order is pre-sorted) so downstream staleness propagation is always complete.
- Break domain feedback loops explicitly via downstream `sync_upstream` | `local_override` mode without ever writing back to an upstream namespace. Terminal aggregation/export modules are strictly read-only across upstream namespaces.

---

## 5. Externalized JSON Hot-Reload Cache & Schema Evolution

Drive domain catalogs, rules, and defaults from external JSON files with provenance metadata:
```python
def _load_json_cached(path: Path, cache: dict[str, Any]) -> dict[str, Any]:
    st = path.stat()
    key = (str(path.resolve()), st.st_mtime_ns, st.st_size)
    if cache["key"] != key:
        cache["data"] = json.loads(path.read_text(encoding="utf-8"))
        cache["key"] = key
    return copy.deepcopy(cache["data"])
```
- Expose a public `clear_caches() -> None` for deterministic test isolation.
- **Schema Evolution**: Keep zero legacy compatibility branches pre-1.0 (update code and `contracts/mock_*.json` in lockstep). Once released, declare one explicit policy for `schema_version` upgrades in root `AGENTS.md`: either **fail fast** on version mismatch or isolate upgrades in a dedicated `migrations.py`, never sprinkling ad-hoc legacy checks across core logic.

---

## 6. Optional UI Shell & Desktop Adapter Patterns

Apply the patterns below **only when the project includes an interactive UI** (web UI, TUI, or desktop GUI):

### UI-Agnostic Shell Patterns
- **Event Bus (`ProjectBus`)**: Coordinate live state across mounted modules via 4 canonical events: `meta_changed(meta)`, `upstream_published(src_id, baseline_id, result)`, `module_status_changed(module_id, status)` (`empty|ready|stale|pass|fail`), and `dirty_changed(module_id, is_dirty)`.
- **Uniform Module Workspace Lifecycle (`BaseModuleWorkspace`)**: `bind_project`, `on_activated`, `on_deactivated`, `on_upstream_updated`, `handle_dropped_file`, `run_primary_action`, `export_report`, `save_to_project`, `has_running_tasks`, `cancel_running_tasks`, `module_status`.
- **Strict Lazy Loading**: Never import `src.modules.*` at top level of the UI shell; instantiate each module's UI inside a lazy factory on first activation (use a `PlaceholderPage` for unbuilt modules).
- **Async Worker Safety**: Never block the UI event loop; deep-copy inputs (`model_copy(deep=True)` / JSON copy) before spawning background tasks (`ThreadPoolExecutor` / `asyncio` / Qt `QRunnable`), guard results with a generation counter + `threading.Event` cancel flag, and implement `has_running_tasks()` / `cancel_running_tasks()`.
- **Public Cache Cleanup**: Expose `clear_caches() -> None` on theme/asset modules so test teardowns never access private attributes.

### Desktop GUI & Windows `.pyw` Pitfall Hardening *(e.g., Qt / Tkinter / wx)*
- **Windows Windowless Runtime (`_init_windowless_runtime`)**: Under `pythonw.exe`, `sys.stdout`/`sys.stderr` may be `None` (redirect to `os.devnull`) and child CLI processes flash console windows unless patched idempotently via `inspect.signature`:
  ```python
  def suppress_windowless_subprocesses() -> None:
      """Prevent child CLI processes from flashing console windows under pythonw.exe on Windows."""
      if os.name != "nt":
          return
      try:
          import ctypes, inspect, subprocess

          if ctypes.windll.kernel32.GetConsoleWindow() != 0:
              return
          if getattr(subprocess.Popen.__init__, "_workbench_no_window_patched", False):
              return

          orig_init = subprocess.Popen.__init__
          sig = inspect.signature(orig_init)
          no_win = getattr(subprocess, "CREATE_NO_WINDOW", 0x08000000)
          new_con = getattr(subprocess, "CREATE_NEW_CONSOLE", 0x00000010)
          detached = getattr(subprocess, "DETACHED_PROCESS", 0x00000008)

          def _patched_init(self: Any, *args: Any, **kwargs: Any) -> None:
              try:
                  bound = sig.bind_partial(self, *args, **kwargs)
              except TypeError:
                  orig_init(self, *args, **kwargs)
                  return
              flags = bound.arguments.get("creationflags", 0) or 0
              if not (flags & (no_win | new_con | detached)):
                  bound.arguments["creationflags"] = flags | no_win
              orig_init(*bound.args, **bound.kwargs)

          _patched_init._workbench_no_window_patched = True  # type: ignore[attr-defined]
          subprocess.Popen.__init__ = _patched_init  # type: ignore[method-assign]
      except Exception:
          pass
  ```
- **Layout Bounds & Shortcut Governance**: Bound workspace minimum width (e.g., `<= 1100 px` inside a `1440x880` shell) so switching modules never resizes the outer window. Forbid modules from registering private shortcuts; manage any global shortcuts centrally in the main window via an explicit `ALLOWED_GLOBAL_SHORTCUTS` whitelist (in cross-platform `PortableText` format for Qt).
- **Leak-Safe Theme Binding**: Attach theme listeners to widget lifecycle ownership (e.g., a child `QObject` `_ThemeHook` in Qt, or weakref/unmount cleanup in web/Tkinter) so destroyed widgets never leave dangling callbacks.
- **Deferred 3D / OpenGL Contexts**: Lazily initialize 3D viewports with safe headless/offscreen fallback; for Qt OpenGL on Windows, set `AA_ShareOpenGLContexts` before app creation and warm up a hidden 1×1 transparent OpenGL widget before `show()` to prevent top-level HWND recreation on first 3D mount.

---

## Appendix: Optional Domain Patterns

- **Spatial / CAD Domains**: Auto-detect drawing units/extents in `project.py` (`internal` vs `external_cad`, no manual WCS inputs), restore WCS on persist/export, and isolate incompatible Z-axis semantics via pure 2D interchange where needed.
- **External Converters & PDF Fallback**: Never bundle proprietary `.exe` converters (locate via CLI arg -> env -> config -> system paths); use a graceful fallback chain for PDF rendering (e.g., native converter -> `soffice` -> pure-Python fallback).
