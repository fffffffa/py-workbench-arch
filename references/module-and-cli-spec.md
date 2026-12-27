# Self-Contained Module Splitting, Headless Isolation & CLI Specification

Internal filenames below are recommended defaults — scale file granularity to module complexity and omit optional UI directories (`ui/` / `gui/`, `dev_run.py`) for pure-CLI or library modules.

---

## 1. Self-Contained Module Anatomy

```text
src/modules/m<k>_<name>/
├── __init__.py
├── AGENTS.md                  # Module facts, internal DAG, domain rules, file->test map, do-not-read list
├── assets/                    # (Optional) Binary templates, declarative assets
├── core/                      # Pure-Python headless kernel (zero UI/web-framework imports)
│   ├── *.json                 # Externalized defaults, catalogs, rules
│   ├── config / schemas       # Typed models (e.g., Pydantic/dataclasses), JSON cache, upstream sync, input_hash
│   ├── <domain engines>       # Pure computation / modeling / processing modules
│   ├── models                 # Multi-scheme container, baseline_scheme_id, namespace serializer
│   └── report / exporters     # Pure-dict driven headless charts/reports + atomic exports
├── cli/
│   └── cli.py                 # Headless CLI (exit codes: 0 / 2 / 1)
├── ui/ (or gui/ / web/)       # (Optional) Module UI layer -> workspace/page component
├── dev_run.py                 # (Optional) Standalone UI debugger supporting --mock-upstream
└── tests/
    ├── fixtures/              # (Optional) Module-local mock fixtures
    └── test_*.py              # Layer-aligned unit tests mapped in module AGENTS.md
```

---

## 2. Internal Unidirectional Dependency Chain & Headless Rules

- **Core & CLI parallel branches** (strictly acyclic; report/exporters never depend on core solvers or `models`):
  ```text
  Compute chain: *.json -> schemas/config -> domain engines -> models -> cli
  Report chain : schemas/config (+ pure result dict) -> report/exporters -> cli
  ```
- **UI chain *(when UI exists)***: `src.app.* -> {views, panels, routes} -> workspace/page -> dev_run`
- **Strict layer direction**: `core/` never imports `cli/` or `ui/`/`gui/`/`web/`; `cli/` never imports `ui/`/`gui/`/`web/`; both obey the direct & indirect headless isolation rules in [testing-and-contracts.md](./testing-and-contracts.md).
- **Progress, Cancellation & Headless I/O**:
  - Standardize `on_progress: Callable[[int, str], None] | None = None` and `cancel_event: threading.Event | None = None`.
  - When rendering charts headlessly (e.g., Matplotlib), force non-interactive `Agg` (`Figure` + `FigureCanvasAgg`) and close figures explicitly.
  - Reuse `atomic_write_bytes()` from `src/app/project.py` (PID+UUID temp file + Windows lock retry) for all exported files so concurrent CLI runs never collide or corrupt outputs.

---

## 3. Root-Safe Script Discovery & Standalone UI Debugger (`dev_run.py`)

In any directly runnable script (`cli/cli.py`, optional `dev_run.py`), locate the repository root dynamically via `pyproject.toml` (never hardcode `parents[N]`):

```python
def _find_repo_root(start: Path) -> Path:
    for parent in (start, *start.parents):
        if (parent / "pyproject.toml").is_file():
            return parent
    raise RuntimeError(f"Could not locate repository root (pyproject.toml) from {start}")

ROOT = _find_repo_root(Path(__file__).resolve().parent)
if str(ROOT) not in sys.path:
    sys.path.insert(0, str(ROOT))
```

For modules with an interactive UI, provide `dev_run.py --mock-upstream <contracts/mock_upstream.json>` that instantiates `ProjectContainer` + `ProjectBus` + the module's UI standalone, and injects the mock upstream payload onto `ProjectBus` once the UI event loop starts (e.g., `QTimer.singleShot(0, ...)` in Qt, startup hook in web/TUI frameworks).

---

## 4. Unified Headless CLI Specification (`cli/cli.py`)

- **Dual Entry**: Runnable both directly (`python src/modules/<pkg>/cli/cli.py ...` via `_find_repo_root`) and via root launcher (`python <app>.py <module_id> ...`).
- **In-Process Boundary**: Expose `run_headless(...) -> tuple[dict[str, Any], int]` called by `main(argv)` so tests and pipelines can invoke CLI logic without subprocess overhead.
- **Consistent Flags**: Primary subcommand `run` (plus domain subcommands like `optimize`/`audit`/`verify`), using consistent flags: `--project`, `--scheme`, `--params`, `--upstream-<id>` / `--mock-upstream`, `--preset`, `--out-json`, `--report`, `--no-report`, `--lang`.
- **Semantic Exit Codes**:

| Exit Code | Meaning | `--out-json` Payload |
| :---: | :--- | :--- |
| **`0`** | Succeeded AND all checks/compliance passed | Full `result.json` contract |
| **`2`** | Succeeded WITH validation/compliance failure or warning | Full `result.json` including `compliance.failed_items` & `diagnostics` |
| **`1`** | Runtime error, invalid input, missing file, or exception | `{"error": "<message>"}` (if `--out-json` given) |

> **Disambiguating Exit Code `2` vs `argparse` Usage Errors**: Both top-level unknown commands and Python `argparse` syntax errors also exit with `2` (without writing `result.json`). Batch callers inspecting exit code `2` MUST check whether `--out-json` contains a valid `result.json` (`compliance.all_passed == false`) vs no result file (CLI usage error) — or, in greenfield projects needing strict numeric separation, assign exit code **`3`** to domain validation failure and reserve `2` strictly for CLI usage errors.

---

## 5. Cross-Module Output Contract & `contracts/` Fixtures

Recommended `modules/<module_id>/result.json` top-level envelope (extend with domain payloads like `artifacts`, `metrics`, `records`, `bom` as needed):

```json
{
  "meta": { "schema_version": "1.0", "module": "<module_id>", "baseline_id": "<scheme_id>", "timestamp": "...", "input_hash": "<sha256>" },
  "summary": {},
  "compliance": { "all_passed": true, "margins_pct": {}, "failed_items": [] },
  "diagnostics": {}
}
```

- **Multi-Scheme vs Baseline**: Maintain trial schemes alongside an explicit `baseline_scheme_id`; publish ONLY the baseline to `ProjectBus` and `project.json["module_baselines"]`. Track `input_hash` (SHA-256 of canonical inputs + upstream payload hash) for deterministic staleness detection.
- **`contracts/` Single Source of Truth**: Keep canonical `contracts/mock_project.json` and `contracts/mock_<module_id>.json`. On contract changes, check `MODULE_DEPENDENCIES` for all direct consumers, update mock fixtures and relevant `AGENTS.md` files together, and verify producer + affected consumers. List large fixtures/catalogs in `Do Not Read / Modify`.
