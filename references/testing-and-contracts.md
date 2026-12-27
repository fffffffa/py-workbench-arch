# Testing Architecture, Platform Contracts & Verification Discipline

This reference defines the zero-duplication testing pyramid for any multi-module Python project: centralized `tests/test_platform_contracts.py` assertions, optional UI/desktop test adapters, and module-level testing discipline.

---

## 1. Root `pyproject.toml`

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
```

---

## 2. Universal Platform Contracts (`tests/test_platform_contracts.py`)

Verify shared architectural invariants **once** across every module in `MODULE_REGISTRY` instead of duplicating boilerplate inside each module's `tests/`.

### 1. Direct & Indirect Headless Isolation AST Scan (`test_all_modules_core_and_cli_headless_ast`)
Scan pure-Python platform layers (`src/app/project.py`, `src/app/registry.py`) and every `.py` file under each module's `core/` & `cli/`. Resolve relative `ast.ImportFrom` (`node.level > 0`) against `py_path.relative_to(root)` first so intra-package relative imports (e.g., `from .shell import ...`) cannot slip through, while avoiding false positives on harmless symbol names (e.g., `from .schemas import ui`):

```python
# Tailor to your project's UI/web stack (keep all desktop/web UI libraries forbidden in core/ & cli/).
FORBIDDEN_THIRD_PARTY_UI = frozenset({
    "PySide6", "PyQt5", "PyQt6", "pyqtgraph", "qtpy", "shiboken6", "OpenGL",
    "tkinter", "customtkinter", "wx", "kivy", "flet",
    "streamlit", "gradio", "nicegui", "fastapi", "flask", "django",
})
# Add any UI/shell/theme modules under src/app/ used by your project.
FORBIDDEN_INTERNAL_UI_PREFIXES = (
    "src.app.theme",
    "src.app.widgets",
    "src.app.shell",
    "src.app.web",
)
FORBIDDEN_UI_SUBPKGS = frozenset({"gui", "ui", "web"})


def _is_module_ui_layer(parts: list[str]) -> bool:
    """Match UI subpackages inside a module (src.modules.<pkg>.<ui_layer>) without flagging
    unrelated third-party packages or business packages named e.g. src.modules.web.core.
    Adjust index 3 if your project nests modules differently under src/modules/."""
    return len(parts) >= 4 and parts[0] == "src" and parts[1] == "modules" and parts[3] in FORBIDDEN_UI_SUBPKGS


def _is_forbidden_module_path(dotted: str) -> bool:
    parts = [p for p in dotted.split(".") if p]
    if not parts:
        return False
    if parts[0] in FORBIDDEN_THIRD_PARTY_UI:
        return True
    if any(dotted == p or dotted.startswith(p + ".") for p in FORBIDDEN_INTERNAL_UI_PREFIXES):
        return True
    return _is_module_ui_layer(parts)


def _resolve_import_from(py_path: Path, root: Path, node: ast.ImportFrom) -> str:
    mod = node.module or ""
    if not node.level:
        return mod
    pkg_parts = list(py_path.relative_to(root).parent.parts)
    up = node.level - 1
    base = pkg_parts[:-up] if up else pkg_parts
    return ".".join([*base, *(mod.split(".") if mod else [])])


def _is_existing_module_or_pkg(root: Path, dotted: str) -> bool:
    rel = Path(*dotted.split("."))
    return (root / rel).is_dir() or (root / rel).with_suffix(".py").is_file()


def _scan_forbidden_imports(py_path: Path, root: Path) -> list[str]:
    tree = ast.parse(py_path.read_text(encoding="utf-8"), filename=str(py_path))
    hits: list[str] = []
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                if _is_forbidden_module_path(alias.name):
                    hits.append(f"{py_path.relative_to(root)}:{node.lineno} import {alias.name}")
        elif isinstance(node, ast.ImportFrom):
            resolved_mod = _resolve_import_from(py_path, root, node)
            if _is_forbidden_module_path(resolved_mod):
                hits.append(f"{py_path.relative_to(root)}:{node.lineno} from {resolved_mod}")
                continue
            for alias in node.names:
                combined = f"{resolved_mod}.{alias.name}" if resolved_mod else alias.name
                is_internal_ui_prefix = any(
                    combined == p or combined.startswith(p + ".") for p in FORBIDDEN_INTERNAL_UI_PREFIXES
                )
                is_ui_subpkg = (
                    _is_module_ui_layer(combined.split("."))
                    and _is_existing_module_or_pkg(root, combined)
                )
                if is_internal_ui_prefix or is_ui_subpkg:
                    hits.append(f"{py_path.relative_to(root)}:{node.lineno} from {resolved_mod} import {alias.name}")
    return hits
```

### 2. Registry & Unidirectional DAG Integrity (`test_module_registry_and_dag_integrity`)
Verify with stdlib `graphlib.TopologicalSorter`:
- **Bidirectional registry parity**: `set(MODULE_DEPENDENCIES) == set(MODULE_PACKAGE_MAP)` (no orphan registered modules missing from `MODULE_DEPENDENCIES`, and no ghost keys), and every upstream dependency in `MODULE_DEPENDENCIES.values()` exists in `MODULE_PACKAGE_MAP`.
- `TopologicalSorter(MODULE_DEPENDENCIES).prepare()` raises no `CycleError` (strictly acyclic).
- `get_downstream_modules(src_id)` returns all direct and transitive dependents regardless of `MODULE_REGISTRY` display order.

### 3. Project ZIP & Directory Namespace Isolation (`test_project_zip_and_dir_namespace_isolation`)
Parametrize over `as_dir in [False, True]`: save `shared/` + two module namespaces + baselines, reopen, mutate ONLY one module + baseline, re-save, and assert untouched module files, baselines, and `shared/` payloads match **byte-for-byte**.

### 4. Static Lazy-Loading AST Check *(when a UI shell/router exists)*
`test_shell_no_top_level_module_imports`: Walk top-level statements in the UI shell (`tree.body`, descending into top-level `if`/`try` while explicitly **skipping `if TYPE_CHECKING:` / `if typing.TYPE_CHECKING:`** as well as `FunctionDef`/`AsyncFunctionDef`/`ClassDef`) and assert zero imports of `src.modules` or `src.modules.*`.

### 5. Unified Launcher CLI Forwarding (`test_launcher_cli_forwarding_all_modules`)
- Run **1 real subprocess smoke test** on `<app>.py --help` (and one registered `<sample_cmd> --help`) asserting `returncode == 0`.
- Load the root launcher in-process via `importlib.machinery.SourceFileLoader` (safe because it has zero import-time side effects), derive the expected command list directly from `MODULE_PACKAGE_MAP` (ensuring registry/launcher parity), and loop over `["--help"]` + every `[cmd, "--help"]` catching `argparse`'s `SystemExit`; also assert an unknown command `["__unknown_cmd__"]` returns non-zero (`2`) without importing the UI shell:
  ```python
  for argv in (["--help"], *([cmd, "--help"] for cmd in commands)):
      try:
          rc = launcher.main(argv)
      except SystemExit as exc:
          rc = 0 if exc.code is None else exc.code
      assert rc == 0, f"CLI forwarding failed for argv={argv!r} (rc={rc})"
  ```

### 6. Root-Only `README.md` Guard (`test_no_readme_under_src`)
Walk `src/` (skipping `__pycache__`, `.pytest_cache`, `.git`, `.venv`) and assert no `README.md` exists under `src/`.

---

## 3. Optional UI / Desktop GUI Contract Adapter

Include the checks below **only when the project has a desktop GUI shell** (examples shown for Qt; adapt equivalents for Tkinter/web UIs):

### Runtime Shell Mount, Redlines, Shortcuts & Theme Leak Check
1. **Signal-leak safety**: Instantiate shared themed widgets, destroy/collect them, and cycle theme modes to prove zero dangling callbacks.
2. **Pre-activation lazy assertion**: Snapshot `before = set(sys.modules)`, instantiate the main window, and **BEFORE activating any module**, assert `set(sys.modules) - before` adds zero `src.modules.<pkg>.{gui,ui}.*` modules.
3. **Activation & redlines**: Activate each registered module and assert it conforms to `BaseModuleWorkspace`, respects layout width bounds (e.g., `minimumSizeHint().width() <= 1100`), and registers zero private `QShortcut` or `QAction.shortcuts()` bindings.
4. **Global shortcut whitelist**: Format every non-empty `QShortcut` and `QAction.shortcuts()` sequence on the main window via **`QKeySequence.SequenceFormat.PortableText`** and assert membership in `ALLOWED_GLOBAL_SHORTCUTS`.
5. **Teardown**: Cancel running tasks, drain worker pools, and close the window cleanly.

### Lazy Qt Session Teardown (`conftest.py` — for Qt Projects Only)
Checks `sys.modules` so pure-Python tests never pull Qt into memory, and calls `theme.clear_caches()` **after** windows close so repaints cannot repopulate cached pixmaps past `QApplication` destruction:

```python
"""Root pytest configuration: lazy Qt teardown without pulling Qt into pure-Python tests."""

from __future__ import annotations

import gc
import sys

import pytest


@pytest.fixture(scope="session", autouse=True)
def cleanup_qt_session():
    yield

    has_pyside6 = "PySide6.QtWidgets" in sys.modules or "PySide6.QtCore" in sys.modules
    has_pyqt6 = "PyQt6.QtWidgets" in sys.modules or "PyQt6.QtCore" in sys.modules
    if not (has_pyside6 or has_pyqt6):
        return

    qt_pkg = "PySide6" if has_pyside6 else "PyQt6"
    QtCore = __import__(f"{qt_pkg}.QtCore", fromlist=["QCoreApplication", "QEvent", "QThreadPool"])
    QtWidgets = __import__(f"{qt_pkg}.QtWidgets", fromlist=["QApplication"])

    pool = QtCore.QThreadPool.globalInstance()
    if pool is not None:
        pool.waitForDone(3000)

    app = QtWidgets.QApplication.instance()
    if app is not None:
        app.closeAllWindows()
        QtCore.QCoreApplication.sendPostedEvents(None, QtCore.QEvent.Type.DeferredDelete)
        app.processEvents()

    theme_mod = sys.modules.get("src.app.theme")
    clear_caches = getattr(theme_mod, "clear_caches", None) if theme_mod is not None else None
    if callable(clear_caches):
        clear_caches()

    gc.collect()

    app = QtWidgets.QApplication.instance()
    if app is not None:
        QtCore.QCoreApplication.sendPostedEvents(None, QtCore.QEvent.Type.DeferredDelete)
        app.processEvents()
```

---

## 4. Module-Level Test Discipline & Verification Scope

- **Layer-to-Test Mapping**: Group module tests by internal layer and record the `source file -> test file` map in each module's `AGENTS.md`.
- **No Duplication**: Never duplicate platform contract tests inside individual modules.
- **Fast Isolated Inputs**: Use `contracts/mock_*.json` in UI tests (never chain real upstream solves) and synthetic result dicts for exporter tests (never trigger full optimization runs).
- **No Anti-Patterns**: Avoid brittle wall-clock thresholds (`< 5ms`), parallel multi-process external office/COM subprocess tests, and fragmented `test_review_fixes.py` patch files (merge regression cases into domain test files).
- **Tiered Verification Scope**: Follow the **Tiered Verification Matrix** in [docs-templates.md](./docs-templates.md) (Template A) so edits run only the narrowest affected tier.
