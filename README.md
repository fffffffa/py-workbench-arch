# py-workbench-arch

通用、框架无关的 **Python 多模块项目架构蓝图与脚手架实战手册（Agent Skill）**。

本技能面向多模块 Python 工程项目（包括纯 Python CLI 流水线、类库、Web/本地 UI 应用以及桌面工作台），提供从顶层模块拆分、平台底座解耦、无头核心隔离到统一 CLI 转发、原子持久化与平台契约测试的完整工程规范。

---

## 适用场景

- 设计或从零搭建多模块 Python 项目骨架
- 规划基于单向无环图（DAG）的模块拆分与依赖治理
- 强制实施核心业务逻辑（`core/`、`cli/`）与 UI 框架的无头隔离
- 编写项目级 / 模块级双层 `AGENTS.md`、根目录 `README.md` 及集中式平台契约测试

> **不适用场景**：无需多模块 DAG 拆分的单文件脚本或微型工具。

---

## 核心架构原则

1. **直接与间接的无头隔离（Headless Isolation）**：项目持久化、模块注册表以及所有模块的 `core/` 与 `cli/` 代码必须 100% 脱离第三方 UI/Web 框架和内部 UI 模块，并通过 AST 契约测试强制校验。
2. **薄平台底座与懒加载（Thin Base & Lazy Loading）**：`src/app/` 仅保留跨模块通用基础设施；注册表、DAG 与持久化保持纯 Python；可选 UI 外壳按需懒加载模块界面，禁止顶层静态导入 `src.modules.*`。
3. **显式注册表与单向无环 DAG**：在 `MODULE_REGISTRY` 中显式维护 `module_id <-> package` 映射，在 `MODULE_DEPENDENCIES` 中集中声明依赖关系；下游模块以只读方式消费上游基线，通过显式局部覆盖打破循环依赖。
4. **命名空间隔离的原子持久化**：各模块仅写入自身命名空间，并通过临时文件原子替换落盘，确保未涉及模块的数据按字节完整保留。
5. **配置外置与清晰 Schema 策略**：规则与目录数据外置为可热重载的 JSON 并暴露 `clear_caches()`；1.0 发布前避免遗留兼容包袱，发布后明确采用快速失败或独立 `migrations.py`。
6. **UI、异步与资源卫生（存在 UI 时）**：重型计算基于深拷贝快照异步执行并提供取消钩子；主题与缓存清理统一收敛在公开的 `clear_caches()` 接口中；快捷键与布局边界由平台统一治理。
7. **双层 `AGENTS.md` 与根目录独占 `README.md`**：仅在仓库根目录放置面向人类阅读的 `README.md`；使用精简的根 `AGENTS.md` 搭配各模块 `AGENTS.md`（附带 `Do Not Read / Modify` 边界清单）。
8. **导入安全的统一入口与无头 CLI**：根启动器无导入期副作用，在导入任何 UI 栈前完成 `<module_id>` 子命令路由；未知命令返回退出码 `2`，全平台统一语义退出码 `0 / 2 / 1`。

---

## 五阶段搭建与演进路线

1. **规划 DAG 与数据契约**：定义模块划分、无环 `MODULE_DEPENDENCIES`、`project.json` 结构、模块 `result.json` 契约并准备 `contracts/mock_*.json` 基准夹具。
2. **搭建平台底座与统一入口**：实现根启动脚本、`pyproject.toml`、纯 Python `src/app/` 持久化与注册表（以及可选 UI 外壳占位）和 `tests/test_platform_contracts.py`。
3. **编写根文档**：按规范创建根目录 `AGENTS.md`（含模块路由与分层验证矩阵）与 `README.md`。
4. **增量构建业务模块**：先写模块 `AGENTS.md`，再按纯 Python `core/` -> `cli/`（以及可选 `ui/`/`gui/` 与 `dev_run.py`）顺序实现，注册 CLI 路由与懒加载 UI 工厂，更新 `contracts/mock_<id>.json` 并补齐分层单元测试。
5. **按影响面分层验证**：涉及平台变更时运行 `pytest tests/test_platform_contracts.py`，日常改动遵循分层验证矩阵。

---

## 仓库目录结构

```text
py-workbench-arch/
├── README.md                                # 仓库概览（本文件）
├── SKILL.md                                 # Skill 入口元数据、核心原则与五阶段流程
└── references/
    ├── architecture-and-base.md             # 统一启动器、薄 src/app/ 底座、原子持久化、DAG 注册表与可选 UI 适配
    ├── module-and-cli-spec.md               # 自包含模块结构、并行计算/报告 DAG、dev_run.py、CLI 退出码与数据契约
    ├── docs-templates.md                    # 根与模块级 AGENTS.md 模板、README.md 检查清单与分层验证矩阵
    └── testing-and-contracts.md             # 集中式 tests/test_platform_contracts.py 断言与可选 GUI/Qt 清理
```

---

## 使用方式

- **作为 AI Agent Skill 使用**：将本仓库直接导入或放置到你的 AI 编程助手（如 Gemini、Claude Code、Codex 等）的 Skills 目录中，入口文件为 `SKILL.md`，按需渐进加载 `references/` 下的专项文档。
- **作为团队架构参考**：直接查阅 `SKILL.md` 中的顶层骨架与核心原则，并在对应阶段参考 `references/` 中的详细规范与模板。
