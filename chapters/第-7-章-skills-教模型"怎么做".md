# 第 7 章 Skills：教模型"怎么做"

## 7.1 Skill 是什么

Skill 是一个包含 `SKILL.md` 的目录，用**渐进式披露**给模型注入领域知识：

- 平时：每个 Skill 只在系统提示里占**一行**（name + description）——不炸上下文、不破坏 prompt cache；
- 需要时：模型根据任务自动判断（或你 `/skill:name` 显式调用）读入完整正文，正文可以引用同目录的脚本、参考文件、资产。

这正是 Mario "CLI 工具 + README"替代 MCP 思路的制度化：**为能力付费的时机推迟到真正使用时**。Pi 的 Skill 格式遵循 agentskills.io 规范，与 Claude Code / Codex CLI 的 skills 兼容——官方 pi-skills 仓库即三家通用。

## 7.2 SKILL.md 格式

```markdown
---
name: changelog
description: Update CHANGELOG.md following Keep a Changelog format. Use when
  the user asks to update the changelog or cut a release.
---

# Changelog Skill

## Setup
Ensure `git` is available. Read the existing CHANGELOG.md first.

## Steps
1. Run `scripts/collect.sh` to list commits since the last tag.
2. Group entries under Added / Changed / Fixed.
3. Never rewrite released sections.
```

Frontmatter 要点：

- `name`：小写、连字符，全局唯一（与目录名一致最佳）；
- `description`：**最重要的字段**——模型靠它决定"什么时候用我"，务必写清触发场景（"Use when ..."句式是社区惯例）；
- 可选 `disableModelInvocation: true`：仅允许显式 `/skill:` 调用，防止误触发。

正文写给模型看：直接、命令式、给出可执行的步骤与脚本路径。附带脚本放同目录（如 `scripts/collect.sh`），模型会用 bash 调它。

## 7.3 加载位置与调试

| 位置 | 作用域 |
|---|---|
| `~/.pi/agent/skills/<name>/SKILL.md` | 全局 |
| `.pi/skills/<name>/SKILL.md` | 项目级（受信后） |
| `.agents/skills/`（兼容目录） | 项目级 |
| Pi Package 内声明 | 随包分发 |
| `settings.json` 的 `skills: []` | 显式路径 |

加载器递归扫描目录、遵循 `.gitignore` 风格忽略规则；格式问题会产出诊断信息（`--verbose` 可见）。`enableSkillCommands: true`（默认）会把每个 skill 注册成 `/skill:name` 命令。修改后 `/reload`。

## 7.4 写 Skill 的社区心法

> 💡 **社区经验（综合 Armin、pi-skills 与多位用户）**
> 1. **让 Agent 写 Skill**。Armin 的所有 skills 都是"讲需求给 Pi，它自己写"——包括那个用 CDP 完全替代浏览器 MCP 的 web-browser skill。写完让它自测一轮。
> 2. **Skill 是消耗品**。"不需要了就扔"——技能库要定期清理，每个 description 都在每次请求里占一行，垃圾技能是慢性上下文税。
> 3. **description 决定命中率**。误触发 → 收窄 description 或加 `disableModelInvocation`；不触发 → 在 description 里补充用户可能的说法。
> 4. **Skill vs AGENTS.md 的分界**：每次都要遵守的规矩进 AGENTS.md；特定任务的操作手册进 Skill。
> 5. **Skill vs Extension 的分界**：Skill 教模型"怎么做"（知识），Extension 让 Pi"能做新的事"（能力）。能用文档 + 现有工具解决的别写代码。

## 7.5 典型 Skill 模板

代码审查、测试生成、文档编写是三大常见款，结构同构——以代码审查为例：

```markdown
---
name: code-review
description: Review code changes for bugs, security issues and style.
  Use when asked to review a diff, PR, or recent commits.
---
# Code Review
## Steps
1. `git diff main...HEAD` 获取变更（或按用户给的范围）。
2. 逐文件检查：逻辑错误、边界条件、错误处理缺口、安全问题（注入/越权/密钥泄漏）。
3. 特别标注：新增依赖、公共 API 变更。
4. 输出分级结论：blocker / suggestion / nit。
```

> **小结**
> Skill = 一行索引 + 按需正文，是 Pi 上下文经济学的核心机制。写好 description、保持库的整洁、让 Agent 自己维护自己的技能——这三条做到，你的 Pi 会越用越懂你。

---

