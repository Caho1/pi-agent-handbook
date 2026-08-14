# 第 1 章 Pi 生态全景：四个包与一条调用链

## 1.1 Pi 是什么

Pi（CLI 命令 `pi`，npm 包 `@earendil-works/pi-coding-agent`）是 Mario Zechner（badlogic，libGDX 作者）创建的**极简终端编码 Agent harness**，MIT 许可，源码托管在 `earendil-works/pi` 仓库（早期地址为 `badlogic/pi-mono`），官网 `pi.dev`。运行要求 Node.js >= 22.19.0，纯 ESM 构建。

"harness"原意是马的挽具——一套可以挂载各种工作流的最小支撑框架。这个词准确概括了 Pi 的定位：它不是一个功能齐全的产品，而是**一副你可以随意改装的骨架**。官网口号是一句宣言：

> Adapt Pi to your workflows, not the other way around.（让 Pi 适应你的工作流，而不是反过来。）

Pi 的名气很大程度上来自它是 **OpenClaw**（Peter Steinberger 的爆红开源 Agent 项目）的底层引擎——OpenClaw 通过 SDK 模式嵌入 Pi 作为其 Agent 核心。这从侧面证明了 Pi 不只是一个终端工具，更是一套可以支撑严肃产品的 Agent 基础设施。

## 1.2 monorepo 四层结构

`earendil-works/pi` 是一个 monorepo，理解四个包的分层是理解一切的前提：

```
┌────────────────────────────────────────────────┐
│  pi-coding-agent（应用层 CLI）                    │
│  会话管理 / 内置工具 / TUI / 认证 / 扩展加载 / 四种模式 │
├────────────────────┬───────────────────────────┤
│  pi-agent-core     │  pi-tui                   │
│  Agent 循环 / 编排层  │  终端 UI 组件库              │
│  Session / 压缩 / 钩子│  差分渲染 / 编辑器 / 主题      │
├────────────────────┴───────────────────────────┤
│  pi-ai（模型抽象层）                               │
│  统一多 Provider API / 流式 / 工具调用 / 成本追踪     │
└────────────────────────────────────────────────┘
```

| 包 | 职责 | 你什么时候直接接触它 |
|---|---|---|
| `pi-ai` | 屏蔽 Anthropic / OpenAI / Google 等提供商差异，提供 `getModel`、流式传输、内容类型、Transport | 自建 Agent 时选模型、配置传输 |
| `pi-agent-core` | Agent 循环、工具执行、事件流、`AgentHarness` 编排层、Session 持久化、Compaction、钩子 | 自建 Agent 时（第五部分主角） |
| `pi-tui` | 终端富文本、编辑器、选择器、差分渲染 | 写带自定义 UI 的 Extension 时 |
| `pi-coding-agent` | 把上面三者粘合成完整开发者体验：CLI、内置工具、`.pi` 配置体系、扩展系统、SDK | 日常使用与定制（第二至四部分主角） |

调用链自上而下：你在 TUI 敲下一句话 → `pi-coding-agent` 组装系统提示与工具 → `pi-agent-core` 的循环发起 turn → `pi-ai` 把请求翻译成对应 Provider 的协议并流式返回 → 事件逐层上抛渲染到 TUI。

> 💡 **社区经验：为什么值得学这套分层**
> Armin Ronacher 指出，Pi "是一组你可以在其上构建自己 Agent 的小组件的集合"——OpenClaw 是这么建的，他自己的 Telegram 机器人是这么建的，Mario 给母亲做的助手 `mom`（monorepo 内的 `packages/mom`）也是这么建的。换句话说，学会 pi-coding-agent 你得到一个好用的工具；学会 pi-agent-core 你得到造工具的能力。本手册的第五部分就是为后者准备的。

## 1.3 五种使用形态

`pi` 的入口 `main()` 会根据 TTY 状态与显式参数分发运行模式：

| 模式 | 触发方式 | 一句话说明 |
|------|----------|------------|
| **interactive** | 终端里直接 `pi` | 全屏 TUI，多轮对话、会话树、模型切换 |
| **print** | `pi -p "..."` 或 stdin/stdout 非 TTY | 单次请求，纯文本输出后退出 |
| **JSON** | `pi --mode json` | 输出 JSONL 事件流，供脚本解析 |
| **RPC** | `pi --mode rpc` | stdin/stdout 上的 JSON-RPC 风格协议，供非 Node 进程集成 |
| **SDK** | `import { createAgentSession } from "@earendil-works/pi-coding-agent"` | 编程接口，完全跳过 CLI |

管道即降级：`cat README.md | pi -p "Summarize"` 无需任何声明就会进入 print 模式，这让 Pi 天然适合 CI 与 shell 脚本。五种形态共享同一套运行时，行为一致。

## 1.4 版本与社区脉搏

本手册基于 v0.84.1（2026-08 更新）。Pi 迭代很快（200+ releases），跟踪更新的渠道：npm 的 `@earendil-works` 作用域、GitHub Releases、Discord 社区、`pi update --self`。

**0.81–0.84 重大更新时间线**：

| 版本 | 日期 | 关键变化 |
|------|------|----------|
| 0.81.0 | 2026-07-21 | llama.cpp 本地模型管理、完整 Provider Extension、Qwen Token Plan、用量统计扩展 |
| 0.82.0 | 2026-07-24 | Constrained tool sampling（JSON Schema / Lark / regex grammar）、OpenRouter OAuth、bash 工具 session 环境变量 |
| 0.82.1 | 2026-07-25 | Claude Opus 5（Anthropic + Bedrock）、ANTHROPIC_AUTH_TOKEN bearer auth |
| 0.83.0 | 2026-07-29 | `pi auth print-api-key` 凭证导出、Headless OpenRouter 登录、Claude Opus 5 on GitHub Copilot（1M context） |
| 0.84.0 | 2026-08-06 | ⚠️ Fullscreen TUI、Mermaid/LaTeX 终端渲染、AGENTS.override.md、samplingParams 透传、Baseten provider、**v4 Session 系统（breaking）**、**AgentHarness v2 默认导出（breaking）**、**message_update delta-only（breaking）** |
| 0.84.1 | 2026-08-07 | Qwen Token Plan Individual、`pi auth check`、tool_call terminate、Fullscreen 交互增强 |

⚠️ 0.84.0 包含多个 breaking changes，影响自定义 Provider、Session 持久化和 RPC 客户端。详见附录 C「0.80 → 0.84 迁移指南」。

生态里还有两个值得知道的名字：

- **pi-skills**（badlogic/pi-skills）：官方维护的技能集合，与 Claude Code 和 Codex CLI 的 skills 兼容；
- **oh-my-pi（omp）**：最知名的 Pi 分叉，加入 LSP、DAP 调试、哈希锚定编辑、内置子代理编排。想要"电池全含"选 omp；想要亲手组装选上游 Pi。

> **小结**
> Pi = 四层 monorepo（pi-ai → pi-agent-core / pi-tui → pi-coding-agent）+ 五种使用形态。它既是日常终端工具，也是构建自有 Agent 的工具箱。OpenClaw 就是最好的证明。

---

