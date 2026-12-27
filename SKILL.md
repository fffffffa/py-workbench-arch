---
name: py-workbench-arch
description: >-
  Framework-agnostic architecture blueprint and scaffolding runbook for
  multi-module Python projects (pure-Python CLI pipelines, libraries, web/local
  UI apps, and desktop workbenches). Covers unidirectional DAG module splitting,
  thin decoupled platform base, strict headless core/cli isolation, unified CLI
  forwarding, atomic namespace persistence, two-tier AGENTS.md & root-only
  README.md documentation, and centralized platform contract tests. Use when
  designing or scaffolding any multi-module Python project, planning DAG-based
  module decomposition, enforcing UI-free core/cli isolation, or writing
  AGENTS.md/README.md and platform contract tests (通用 Python 多模块项目架构搭建、
  单向 DAG 模块拆分、无头核心隔离、统一 CLI 转发、AGENTS.md/README.md 规范与
  平台契约测试). Do NOT use for trivial single-file scripts or tiny utilities
  that do not need multi-module DAG decomposition.
---

# `py-workbench-arch` — Python Multi-Module Workbench Architecture

Framework-agnostic engineering blueprint for multi-module Python projects (CLI pipelines, web/API studios, or desktop GUI workbenches) featuring unidirectional DAG data flow, namespace-isolated atomic persistence, strict core/UI decoupling, lazy loading, and centralized platform contract tests.

> **Flexibility Principle**: Layouts and UI adapters in this skill are recommended patterns, not rigid directory/file-count quotas or GUI-framework mandates. Omit UI layers entirely for pure-CLI/library projects, or swap in your preferred UI stack (web, TUI, Qt, Tkinter, etc.) while preserving the architectural boundaries below.

## Progressive Reference Index

Read only the reference needed for your current step:

- **Unified launcher, thin `src/app/` base, atomic persistence, DAG registry, config cache & optional UI/desktop adapters**:
  [references/architecture-and-base.md](./references/architecture-and-base.md)
- **Self-contained module anatomy, parallel compute/report DAGs, `dev_run.py`, CLI exit codes & data contracts**:
  [references/module-and-cli-spec.md](./references/module-and-cli-spec.md)
- **Root & module `AGENTS.md` templates, `README.md` checklist & tiered verification matrix**:
  [references/docs-templates.md](./references/docs-templates.md)
- **Centralized `tests/test_platform_contracts.py` assertions & optional GUI/Qt teardown**:
  [references/testing-and-contracts.md](./references/testing-and-contracts.md)

---

## Reference Top-Level Skeleton

```text
<ProjectRoot>/
├── <app>.py (or <AppName>.pyw)       # Unified entry: headless CLI forwarding (+ optional UI launch)
├── pyproject.toml                    # Repo root marker & pytest pythonpath
├── conftest.py                       # (Optional) Session fixtures / lazy UI teardown
├── AGENTS.md                         # Project-level rules, module routing & verification matrix
├── README.md                         # Human-facing overview (root-only)
├── contracts/                        # Cross-module mock fixtures (Single Source of Truth)
├── tests/test_platform_contracts.py  # Centralized platform invariant tests
└── src/
    ├── app/                          # Thin decoupled platform base (zero single-module logic)
    └── modules/                      # Self-contained stage/domain modules (see module-and-cli-spec.md)
```

---

## Core Architectural Principles

1. **Direct & Indirect Headless Isolation**: Project persistence, registry, and all module `core/` & `cli/` code must remain 100% free of third-party UI/web frameworks and internal UI modules, enforced via AST contracts ([testing-and-contracts.md](./references/testing-and-contracts.md)).
2. **Thin Platform Base with Verified Lazy Loading**: Keep `src/app/` strictly cross-cutting; keep registry/DAG and persistence pure Python; any optional UI shell must lazy-load module UIs on demand without top-level `src.modules.*` imports ([architecture-and-base.md](./references/architecture-and-base.md)).
3. **Explicit Registry & Unidirectional Acyclic DAG**: Map `module_id <-> package` explicitly in `MODULE_REGISTRY` and dependencies solely in `MODULE_DEPENDENCIES`; downstream modules consume published baselines read-only and break feedback loops via explicit local overrides ([architecture-and-base.md](./references/architecture-and-base.md)).
4. **Namespace-Isolated Atomic Persistence**: Each module exclusively writes its own namespace using atomic temp-file replacement so untouched modules stay preserved byte-for-byte ([architecture-and-base.md](./references/architecture-and-base.md)).
5. **Externalized Config & Clean Schema Policy**: Drive rules/catalogs from hot-reloaded JSON with public `clear_caches()`; avoid legacy compatibility clutter pre-1.0, and post-release explicitly choose fail-fast or an isolated `migrations.py` ([architecture-and-base.md](./references/architecture-and-base.md)).
6. **UI, Async & Resource Hygiene (When UI Exists)**: Run heavy jobs asynchronously on deep-copied snapshots with cancellation hooks; isolate theme/cache cleanup behind public `clear_caches()`; govern shortcuts and layout bounds centrally rather than inside individual modules ([architecture-and-base.md](./references/architecture-and-base.md)).
7. **Two-Tier `AGENTS.md` & Root-Only `README.md`**: Put `README.md` only at repo root; use concise root `AGENTS.md` + per-module `AGENTS.md` with `Do Not Read / Modify` lists ([docs-templates.md](./references/docs-templates.md)).
8. **Import-Safe Launcher & Unified Headless CLI**: Keep the root launcher free of import-time side effects, route `<module_id>` CLI subcommands before importing any UI stack, reject unknown commands with exit code `2`, and enforce uniform semantic exit codes `0 / 2 / 1` ([architecture-and-base.md](./references/architecture-and-base.md), [module-and-cli-spec.md](./references/module-and-cli-spec.md)).

---

## 5-Phase Setup & Evolution Runbook

1. **Plan DAG & Contracts**: Define modules, acyclic `MODULE_DEPENDENCIES`, `project.json` schema, module `result.json` contracts, and seed `contracts/mock_*.json` fixtures.
2. **Scaffold Platform Base & Launcher**: Implement the unified entrypoint, `pyproject.toml`, pure-Python `src/app/` persistence & registry (plus optional UI shell with placeholders for unbuilt modules), and `tests/test_platform_contracts.py`.
3. **Author Root Docs**: Create root `AGENTS.md` (with module routing & verification matrix) and root `README.md` per [docs-templates.md](./references/docs-templates.md).
4. **Build Modules Incrementally**: For each module, write its `AGENTS.md` first, build pure-Python `core/` -> `cli/` (plus optional `ui/`/`gui/` + `dev_run.py`), register CLI route & lazy UI factory, update `contracts/mock_<id>.json`, and add layer-mapped unit tests.
5. **Verify Proportionally**: Run `pytest tests/test_platform_contracts.py` on platform changes, and follow the Tiered Verification Matrix in [docs-templates.md](./references/docs-templates.md) for daily edits.
