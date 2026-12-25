---
name: comment-why-not-what
description: On-demand code-comment review and cleanup. Audits inline comments, JSDoc/docstrings, and TODO markers against a "comments explain Why, code explains What" rubric, then reports keep/rewrite/delete/refactor verdicts or applies comment-only fixes. Use ONLY when the user explicitly asks to review, audit, lint, clean up, prune, or tidy comments (e.g. "review the comments in this diff", "clean up comments in src/foo", "注释 review", "清理注释", "删掉废话注释"). Do NOT use for general code review, for writing new code, or for generating API documentation.
---

# Comment Why, Not What

A focused pass over code comments. Two modes:

- **Review** — report findings with verdicts; do not edit files.
- **Cleanup** — apply the verdicts as comment-only edits, then verify nothing else changed.

Pick the mode from the request. "review / audit / check / 看看" → Review. "clean up / prune / fix / 清理 / 删掉" → Cleanup. If unclear, run Review and offer Cleanup at the end.

## Workflow

进行一次**全量注释清理，而不是无条件清空所有注释**。

| 注释类型              | 处理方式  |
| ----------------- | ----- |
| 复述代码行为            | 删除    |
| 冗长的 JSDoc         | 删除或精简 |
| 历史重构过程、Phase 编号   | 删除    |
| 已经过时的设计说明         | 删除    |
| 装饰性分隔线            | 删除    |
| 解释非显而易见的设计原因      | 保留    |
| 并发约束、状态不变量        | 保留    |
| 安全边界及其设计理由        | 保留    |
| 第三方兼容性 workaround | 保留    |
| 编译器、Lint、构建工具指令   | 必须保留  |
| 许可证及版权声明          | 必须保留  |

### Example

Consider this example:

```typescript
// Check whether the bucket is empty.
if (bucket.length === 0) return;
```

这种注释毫无保留价值。

但下面这种假设性的注释就很有价值：

```typescript
// Do not await dispatch here: the current invocation
// may itself be waiting for the dispatched event.
```

因为它解释了一个无法仅凭局部代码轻易推导出的约束。删掉以后，未来的 Coding Agent 甚至可能以「修复遗漏的 await」为由引入死锁。
