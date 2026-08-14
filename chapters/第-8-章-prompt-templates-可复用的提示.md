# 第 8 章 Prompt Templates：可复用的提示

## 8.1 定位

Prompt Template 是最轻的定制层：一个 Markdown 文件 = 一条自定义斜杠命令。它不改变 Pi 的能力，只是把你反复敲的提示参数化。

## 8.2 格式与参数语法

`.pi/prompts/review.md`（或全局 `~/.pi/agent/prompts/`）：

```markdown
---
description: Review a file for common issues
---
Review $1 focusing on error handling and edge cases.
Additional context: ${@:2}
```

调用：`/review src/auth.ts 关注 token 过期逻辑`。

参数占位符：

| 语法 | 含义 |
|---|---|
| `$1` … `$9` | 第 N 个空格分隔参数 |
| `$@` | 全部参数 |
| `${@:N}` / `${@:N:L}` | 从第 N 个起（取 L 个）的参数切片 |

模板正文在发送前完成替换，之后就是一条普通用户消息。

## 8.3 与 Skill 的分工及经典范例

模板做"提示的快捷方式"，Skill 做"知识的按需加载"；模板也常作为 Skill / 子代理工作流的**触发器**。Mario 的代码审查子代理就是一个模板：

```markdown
---
description: Run a code review sub-agent
---
Spawn yourself as a sub-agent via bash to do a code review: $@

Use `pi --print` with appropriate arguments. If the user specifies a model,
use `--provider` and `--model` accordingly.
Pass a prompt asking the sub-agent to review for bugs, security issues,
and error handling gaps. Do not read the code yourself. Report its findings.
```

一条模板实现了别家的"子代理功能"，而且模型、思考级别、是否落盘全都可以在调用时用自然语言指定——这就是"用组合替代内置"的实感。

> 💡 **社区经验**
> Armin 提到他曾把 commit 规范做成斜杠命令，后来迁移成 Skill 对比效果——模板和 Skill 之间迁移成本极低（都是 Markdown），拿不准就先写成模板，发现模型需要"自主判断何时使用"时再升格为 Skill。

> **小结**
> 模板 = 参数化的提示宏。凡是你一周内敲了三遍的提示，都值得 30 秒沉淀成一个 `/命令`。

---

