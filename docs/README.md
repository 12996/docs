# docs/README.md

项目文档总入口。先判断任务目标，再读取相关入口；不要机械读取全部文档。

## 1. 目录索引

| 目录 | 职责 | 入口 |
|---|---|---|
| `prd/` | 需求：做什么、为什么、验收标准 | `prd/PRD_REGISTRY.md` |
| `project/` | 技术：架构、API、数据、部署 | `project/architecture.md` |
| `rules/` | 硬约束：编码、测试、API、文档 | `rules/README.md` |
| `templates/` | 文档模板 | `templates/README.md` |
| `memories/` | 长期经验、项目风格、历史坑位 | `memories/README.md` |
| `issues/` | 缺陷、风险、排查、修复 | `issues/README.md` |
| `work/` | 工作记录、当前进展、任务交接 | `work/handoff.md` |

## 2. 常用入口

| 目的 | 读取 |
|---|---|
| 当前状态 | `work/handoff.md` |
| 需求列表 | `prd/PRD_REGISTRY.md` |
| 技术全局 | `project/architecture.md` |
| 强制规则 | `rules/README.md` |
| 历史经验 | `memories/README.md` |
| 问题排查 | `issues/README.md` |
| 新建文档 | `templates/README.md` |

## 3. 维护原则

- PRD 写需求，`project/` 写实现，`work/` 写过程。
- 硬约束写 `rules/`，长期经验写 `memories/`，模板写 `templates/`。
- 任务改变当前进展时，更新 `work/work-log.md` 和 `work/handoff.md`。
