# 提示词索引

> 状态：active
> 最近更新：2026-05-17

当前提示词先按场景组织，目标是“能直接拿去用，也能继续迭代”。

## 已整理提示词

| 文件 | 用途 | 推荐使用时机 |
|---|---|---|
| `global-collaboration-prompt.md` | 全局协作方式与长期偏好 | 配置 Codex / Claude / 其他 Agent 的项目级或全局规则 |
| `development-execution-prompts.md` | 开发执行规范 | 小修、Bug 修复、前后端联动开发前 |
| `project-harness-prompts.md` | AI 项目 Harness 与自主迭代流程 | 从零启动项目、建立项目事实层、进入连续迭代 |
| `frontend-acceptance-prompt.md` | 前端验收检查 | 页面、截图、预览链接或 UI 交付验收 |
| `prompt-card-template.md` | 提示词卡片模板 | 新增提示词时复制使用 |

## 使用建议

1. 先选场景，不要先选模型。
2. 复制提示词正文前，先看“适用场景”和“不适用场景”。
3. 用完后如果发现稳定改进，回写到对应文件。
4. 如果只是一次性补充，不要直接改硬规则，先写到备注或工作记录。
