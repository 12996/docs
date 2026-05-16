# 文档入口

> 状态：active
> 最近更新：2026-05-17

这个仓库用于沉淀可复用的 AI 协作规则、提示词、文档模板和项目迭代方法。

当前优先收录的是“尔玉当前已经验证过、比较顺手”的提示词资产，先按用途组织，不按模型或平台组织。

## 推荐阅读路径

1. `docs/rules/prompt-management-rules.md`
   - 先看提示词如何归档、拆分和维护。
2. `docs/templates/prompts/README.md`
   - 查看当前已整理的提示词索引。
3. `docs/templates/prompts/*.md`
   - 按场景复制使用。
4. `docs/memories/prompt-library-notes.md`
   - 查看本次整理来源、判断和后续维护建议。
5. `docs/work/handoff.md`
   - 查看当前整理进度和下一步。

## 当前目录

```text
docs/
  README.md
  rules/
    README.md
    prompt-management-rules.md
  templates/
    README.md
    prompts/
      README.md
      global-collaboration-prompt.md
      development-execution-prompts.md
      project-harness-prompts.md
      frontend-acceptance-prompt.md
      prompt-card-template.md
  memories/
    README.md
    prompt-library-notes.md
  work/
    work-log.md
    handoff.md
```

## 放置原则

- 稳定、可复用、可直接复制的提示词，放进 `docs/templates/prompts/`。
- 关于如何维护提示词库的硬规则，放进 `docs/rules/`。
- 来源、整理判断、长期偏好和后续建议，放进 `docs/memories/`。
- 本次具体做了什么，放进 `docs/work/`。
