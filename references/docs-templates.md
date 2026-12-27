# `AGENTS.md` Templates, Verification Matrix & `README.md` Checklist

> **Adaptation Rule**: Templates below use Chinese prose with PowerShell/Bash examples. **Adapt language (Chinese/English), shell syntax, and UI lines (omit UI bullets for pure-CLI/library projects) to match the target project.**

## Documentation Ownership Rules

1. **Root-Only `README.md`**: ONLY the repository root may contain `README.md`. Never place `README.md` inside `src/` or module subdirectories — use `AGENTS.md` exclusively.
2. **Two-Tier `AGENTS.md`**: Keep root `AGENTS.md` concise (`<= 24 KB` rule budget) for global routing/redlines/verification; keep module `AGENTS.md` self-contained so agents read only root + target module without scanning unrelated modules.
3. **Single Source of Truth**: Keep `README.md` synced with `AGENTS.md`; tailor root `AGENTS.md` redlines to the exact policies adopted by the target project.

---

## Template A: Root `AGENTS.md`

```markdown
# AGENTS.md — <ProjectName>

<One-sentence project positioning>（多模块 Python 平台：无头内核 + 统一 CLI [可选：+ 交互式 UI]）项目级维护约束。
单向 DAG：`mod_1 -> mod_2 -> ... -> mod_N`。

## 结构与模块路由

- **入口与公共底座**：`<app>.py`（无副作用导入，优先零 UI 转发全部模块 CLI，未知命令返回 `2`）；`pyproject.toml`（仓库根标记与 `pythonpath=["."]`）；`contracts/`（跨模块基准夹具 `mock_project.json` 与 `mock_<module_id>.json`）；`src/app/`（薄平台公共底座，禁混单模块业务逻辑）。
- **模块维护入口**：改任一模块先读其 `src/modules/<pkg>/AGENTS.md`（含内部依赖链、领域红线与单测映射），勿通读无关模块。

| # | `module_id` | `src/modules/` 包目录 | 上游依赖 | 直接下游波及面 |
|---|---|---|---|---|
| 1 | `mod_1` | `m1_<name>` | `project.json` | `m2`/`m3` |
| 2 | `mod_2` | `m2_<name>` | `mod_1` | `m3` |
| 3 | `delivery` | `m3_delivery` | 前置模块（只读） | 无（总汇总出口） |

## Do Not Read / Modify

- **产物与缓存**：`out/`、`logs/`、`__pycache__/`、`.pytest_cache/` 及临时导出产物。
- **二进制模板**：`assets/*`、`src/modules/*/assets/*` 中的二进制文件（禁文本读写）。
- **大体积 JSON（禁全量读，仅按需局部查）**：列举大体积 `contracts/mock_*.json` 与各模块 `core/*catalog*.json`。

## 项目级维护红线（按本项目实际约定裁剪）

1. **无头核心隔离**：持久化/注册层（`src/app/project.py`、`registry.py`）与全部模块 `core/`、`cli/` 禁导任何 UI/Web 框架及内部 UI 层；进度用 `on_progress(pct, msg)`，取消用 `threading.Event`。
2. **薄底座与懒加载**：`src/app/` 禁混单模块逻辑；若含 UI 主壳，顶层禁导 `src.modules.*`（`TYPE_CHECKING` 除外），模块 UI 按需懒加载。
3. **显式注册与单向防环**：`module_id <-> pkg` 仅在 `MODULE_REGISTRY` 显式维护；依赖以 `MODULE_DEPENDENCIES` 为唯一真源；下游只读消费上游基线，禁回写上游命名空间。
4. **原子持久化与 Schema**：脏命名空间通过 `write_module_namespace` + PID/UUID 临时文件原子替换；外置 JSON 按 `(path.resolve(), st_mtime_ns, st_size)` 热加载；明确 `schema_version` 策略（开发期零兼容分支 / 发版后快速失败或独立 `migrations.py`）。
5. **UI / 异步规范（仅含 UI 项目保留）**：耗时任务走后台异步 + 深拷贝快照并支持取消；主题/资源层暴露公开 `clear_caches()`；模块内禁注册私有快捷键（全局快捷键由主壳白名单集中管理）。
6. **文档规范**：仅根目录允许 `README.md`，`src/` 及所有模块子目录统一使用 `AGENTS.md`。

## 变更流程与分层验证边界

按影响面精准验证，严禁局部改动触发耗时计算、报告导出或跨模块全量测试：

| 变更范围 | 标准操作要点 | 必跑验证（禁止无故扩大） |
|---|---|---|
| 仅改文档 / `AGENTS.md` / `README.md` | 人工核对路径、符号与契约 | **不跑任何 `pytest`** |
| 改 `src/app/` 公共底座或入口 | 核查调用面与懒加载 | 仅跑 `tests/test_platform_contracts.py`（秒级） |
| 改单模块 `ui/` / `gui/` / `web/` | 复用共享组件与状态规范 | 仅跑**该模块** UI 单测（GUI 项目设离屏环境变量） |
| 改单模块 `core/`、`cli/` 或外置 JSON | 遵循该模块 `AGENTS.md` 内部单向链 | 仅跑**该模块内受影响的测试文件** |
| 改跨模块 `result.json` / `project.json` 契约 | 按 `MODULE_DEPENDENCIES` 核查全部直接下游，同步 `contracts/mock_*.json` 与相关 `AGENTS.md` | 分别定向验证上游与受影响下游 |
| 跨模块全量回归 | — | **仅用户明确要求或发版前执行** |

## 常用命令速查

```bash
# 无头 CLI 转发 / 启动主入口
python <app>.py --help
python <app>.py <module_id> <subcmd> ...

# 平台契约集中校验（若含桌面 Qt GUI，前置 QT_QPA_PLATFORM=offscreen 或 PowerShell $env:QT_QPA_PLATFORM="offscreen"）
python -m pytest tests/test_platform_contracts.py -v

# 单模块定向单测（及可选独立 UI 调试）
python -m pytest src/modules/<module_pkg>/tests/<test_file>.py -v
```
```

---

## Template B: Module `src/modules/<pkg>/AGENTS.md`

```markdown
# AGENTS.md — <module_pkg>

<ProjectName> <模块名称>（<核心能力简述>）的开发与维护约束。

## Module Facts

| Key | Value |
|---|---|
| 目录 | `src/modules/<module_pkg>/` |
| `module_id` | `"<module_id>"` |
| 工程命名空间 | `modules/<module_id>/` |
| 实现状态 | 规划中 / 已实现（已接入 `<app>.py` CLI [及主壳 UI]） |
| 入口 | CLI：`python <app>.py <module_id> run ...` [· 独立 UI 调试：`dev_run.py --mock-upstream ...`] |
| 上游 / 下游 | 消费 `project.json`、<上游列表>；发布至 <下游列表或“无”> |

## Directory Map

（按本模块实际文件列出 `core/`、`cli/`、`tests/` [以及可选 `ui/`、`dev_run.py`] 的一行职责注释。）

## Guardrails

- **单向依赖链（严禁成环或反向导入）**：
  - 计算链：`*.json -> config/schemas -> domain engines -> models -> cli`
  - 报告/导出链：`config/schemas`（+ 纯结果字典）`-> report/exporters -> cli`（严禁依赖求解器与 `models`）
  - UI 链（如有）：`src.app.* -> {views, panels, routes} -> workspace/page -> dev_run`
- **禁止导入**：`core/`、`cli/` 严禁导入任何第三方 UI/Web 框架及内部 UI 层；进度统一 `on_progress(pct, msg)`，取消用 `threading.Event`。
- **领域红线**：<列出 3~5 条核心领域约束、防环模式与边界校验>。
- **契约与命名空间**：只读 `project.json` 与上游 `result.json`；独占写 `modules/<module_id>/`；冻结字段：`<field_1>`, `<field_2>`；外置 JSON 热加载缓存。
- **测试边界**：平台契约由 `tests/test_platform_contracts.py` 统一覆盖（本模块不重复写）；UI 单测用 `contracts/mock_*.json`；日常仅跑受影响测试文件。

## Domain & Contract Facts

- **规则/算法依据**：<标准或算法参考>
- **核心公式/逻辑（纯文本）**：<关键公式或核心校验>
- **消费上游**：`project.json`（<字段>）与 `<upstream_id>`（<字段>，Mock：`contracts/mock_<upstream_id>.json`）。
- **输出契约（`modules/<module_id>/result.json`，Mock：`contracts/mock_<module_id>.json`）**：含 `meta`、`summary`、`compliance`、`diagnostics` 及领域字段 `<...>`；CLI 退出码 `0`（通过）/ `2`（校验未通过或告警）/ `1`（异常）。

## Commands

```bash
# 1. 局部单测（优先）：按修改文件精准映射
#    映射：<core_files> -> test_<core>.py | <cli_report_files> -> test_<cli_report>.py | [ui/* -> test_ui.py]
python -m pytest src/modules/<module_pkg>/tests/test_<core>.py -v

# 2. 全量模块测试（跨层改动或回归）
python -m pytest src/modules/<module_pkg>/tests -v

# 3. 无头 CLI 运行（及可选独立 UI 调试）
python <app>.py <module_id> run --out-json out/<name>_res.json
```

## Do Not Read / Modify

- 二进制模板、`out/`、`__pycache__/`、`.pytest_cache/`、临时导出产物
- 大体积外置 JSON 参数表与上游夹具（禁全量读取，按需局部检索）
```

---

## Root `README.md` Required-Sections Checklist

Generate a concise human-facing root `README.md` synced with root `AGENTS.md` containing:

1. **Positioning & Badges**: One-sentence summary of the multi-module Python platform (headless CLI + optional UI stack) and key badges (Python version, license/stack).
2. **Workflow & Module Table**: Mermaid `flowchart LR` DAG + module overview table (`# | Package | Status | Core Capabilities`).
3. **Core Capabilities**: Brief bullets highlighting namespace-isolated persistence, UI-free headless kernel, unidirectional DAG, externalized config, and unified CLI (+ optional UI shell).
4. **Setup & Quick Start**: Minimal OS/Python requirements, dependency install command, plus copy-paste commands for `<app>.py` CLI forwarding (and optional UI launch / `dev_run.py --mock-upstream`).
5. **Compact Directory Overview**: Top-level tree matching `AGENTS.md` (no module internals bloat).
6. **Testing & Governance Pointer**: Targeted `pytest` commands (with offscreen env var if GUI tests exist) + direct link to `[AGENTS.md](AGENTS.md)` for detailed architecture and contracts.
