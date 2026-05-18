# AGENTS.md

本文件是 AI 接手项目时的最小文档导航协议。不要把本文件当作项目介绍、需求文档、技术文档或工作记录。

AI 应根据任务目标自行判断需要阅读哪些文档，不要机械读取全部文档。

## 1. 文档入口

项目文档总入口：

- `docs/README.md`

任务涉及当前进展、未完成事项或交接状态时，优先读取：

- `docs/work/handoff.md`

## 2. 目录职责

| 目录 | 职责 | 入口 |
|---|---|---|
| `docs/prd/` | 需求真相源：做什么、为什么、验收标准 | `PRD_REGISTRY.md` |
| `docs/project/` | 技术真相源：架构、API、数据、部署 | `architecture.md` |
| `docs/rules/` | 硬约束：编码、测试、API、文档规则 | `README.md` |
| `docs/templates/` | 文档模板 | `README.md` |
| `docs/memories/` | 长期稳定经验、项目风格、历史坑位 | `README.md` |
| `docs/issues/` | 缺陷、风险、排查和修复记录 | `README.md` |
| `docs/work/` | 工作记录、阶段进展、任务交接 | `handoff.md` |

## 3. 信息归属

| 信息 | 写入 |
|---|---|
| 需求、用户故事、验收标准 | `docs/prd/` |
| 架构、API、数据模型、部署 | `docs/project/` |
| 强制规则 | `docs/rules/` |
| 文档格式 | `docs/templates/` |
| 长期经验和项目风格 | `docs/memories/` |
| Bug、风险、排查过程 | `docs/issues/` |
| 当前进展和交接 | `docs/work/` |

## 4. 禁止混放

- PRD 不写技术实现细节。
- 架构文档不代替 PRD。
- 工作记录不代替 PRD 或架构文档。
- `memories/` 不承载硬约束。
- `templates/` 不记录具体项目事实。
- 可执行代码不要放入 `docs/`。

## 5. 冲突优先级

文档冲突时，按以下顺序判断：

1. 用户当前明确指令
2. `docs/rules/`
3. 当前有效 PRD
4. `docs/project/`
5. `docs/work/handoff.md`
6. `docs/issues/`
7. `docs/memories/`
8. 历史工作日志

无法判断时，先向用户说明冲突，不要静默选择。

## 6. 任务结束前

如果任务改变了需求、架构、API、测试、问题状态或当前进展，应更新对应文档。

涉及阶段性工作时，优先更新：

- `docs/work/work-log.md`
- `docs/work/handoff.md`

## 代码约束

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.