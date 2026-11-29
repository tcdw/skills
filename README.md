# tcdw 自用 Skills

这是 tcdw 用于集中管理自用 Agent Skills 的仓库。

仓库地址计划为 `https://github.com/tcdw/skills`。

The repository is intentionally structured around the portable `skills/<skill-name>/SKILL.md` layout used by Claude Code, Cursor, Codex, opencode, and other agents that support the Agent Skills convention.

## Layout

```text
skills/
  omp-add-provider/
    SKILL.md
docs/
  authoring.md
```

Each skill lives in its own directory and must include a `SKILL.md` file with frontmatter:

```markdown
---
name: omp-add-provider
description: Use when the user wants to add or configure a model provider.
---
```

## Install

Repository URL: `https://github.com/tcdw/skills`

### opencode

opencode can load this repository directly from a configured skills path after cloning:

```sh
git clone https://github.com/tcdw/skills.git ~/skills
```

Then add the path to `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["~/skills/skills"]
  }
}
```

Restart opencode after changing config.

### Claude Code

```sh
mkdir -p ~/.claude/skills
curl -sL https://github.com/tcdw/skills/archive/main.tar.gz | tar xz -C ~/.claude/skills --strip-components=2 skills-main/skills
```

Or from a local clone:

```sh
cp -R skills/* ~/.claude/skills/
```

### Codex And Other Agent Skills Directories

```sh
mkdir -p ~/.agents/skills
cp -R skills/* ~/.agents/skills/
```

For project-level installation, copy `skills/*` into the agent's project skill directory, such as `.agents/skills`, `.claude/skills`, `.cursor/skills`, or `.github/skills`.

## Authoring

See `docs/authoring.md` for the local conventions used when adding or editing skills.

## Available Skills

| Skill | 一句话介绍 |
| --- | --- |
| `atlassian-cli` | 通过 `acli` 命令行查看、搜索、更新 Jira issue 和 Confluence 页面。 |
| `comment-why-not-what` | 按需的注释专项 review 与清理：按 Why-not-What 标准给出保留/改写/删除/重构结论，review 只报告，清理只改注释并验证。 |
| `just-do-it` | 把任务执行到底而不是停在分析阶段，用于「帮我升级依赖 / 重构 / 修复」等有明确交付预期的任务。 |
| `mental-model-audit` | 核对用户对项目设计的心智模型与真实代码：逐条查证准确与不准确之处，归因后商量是强化记忆还是调整设计。 |
| `omp-add-provider` | 为 oh-my-pi (omp) 配置第三方模型提供商，包括 OpenAI 兼容中转、Anthropic 代理、双 key 网关等。 |
| `review-renovate-mr` | 以资深前端工程师视角审查 Renovate 生成的 `feature/renovate-*` 依赖升级 MR。 |
| `mobile-validation` | 在 React Native 项目的真实设备或模拟器上运行并验证当前改动。 |
| `t3-delegate-review` | 经 T3 Code 把需求派给 Pi、Codex 等子 agent 在独立 worktree 实现，用 ocr 审阅、打回修正，主会话复验后提交并开 PR。 |
| `tcdw-polish` | 按 tcdw 2020–2024 年的文风润色博文、推文和 README：轻改自己的粗稿，或去掉 AI 稿的 AI 腔。 |
| `web-design-taste` | 中立的视觉设计语言（语义色别名、圆润无衬线、克制用色、暗色一等公民），做界面或 review 设计稿时使用。 |
| `write-devlog` | 为任意仓库编写开发日志：背景、变更、验证与提交 hash，代码与日志分两次提交。 |
