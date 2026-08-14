# 第 9 章 Extensions：给 Pi 长出新器官

Extension 是 Pi 定制体系的最强层：TypeScript/JS 模块，通过 `ExtensionAPI` 深入运行时。它能注册模型可调用的工具、拦截和改写工具调用、加 `/` 命令和快捷键、画自定义 TUI、持久化状态、甚至注册新 Provider。扩展用 jiti 加载，**直接写 TS 无需编译**。

## 9.1 最小骨架

`~/.pi/agent/extensions/my-extension.ts`：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.on("session_start", async (_event, ctx) => {
    ctx.ui.notify("Extension loaded!", "info");
  });

  pi.registerCommand("hello", {
    description: "Say hello",
    handler: async (args, ctx) => {
      ctx.ui.notify(`Hello ${args || "world"}!`, "info");
    },
  });
}
```

工厂函数可为 async——Pi 会等它完成再继续启动（适合先远程拉模型列表再注册 Provider）。多文件扩展放目录（入口 `index.ts`）；需要第三方依赖时在目录里放 `package.json` 声明。

加载位置：全局 `~/.pi/agent/extensions/`、项目 `.pi/extensions/`（受信后）、`settings.json` 的 `extensions: []`、Pi Package、或临时 `pi -e ./my-extension.ts`。

## 9.2 事件系统：扩展的神经

| 类别 | 事件 | 典型用途 |
|---|---|---|
| 启动/收尾 | `project_trust`、`session_start`、`resources_discover`、`session_shutdown` | 初始化、恢复状态 |
| Agent 生命周期 | `before_agent_start`、`agent_start`、`agent_end`、`turn_start`、`turn_end` | 注入上下文、统计、收尾动作 |
| 工具 | `tool_call`（可返回 `{ block: true, reason }`）、`tool_result`（可改写结果） | 权限门禁、输出过滤、注入检测 |
| 输入 | `input`、`user_bash` | 输入预处理 |

`before_agent_start` 是上下文工程的黄金钩子：事件里携带完整的系统提示构建材料（`systemPromptOptions`：自定义提示、已选工具、AGENTS.md 内容、已加载 skills……），处理器可以**替换系统提示**或**注入持久化消息**：

```typescript
pi.on("before_agent_start", async (event, ctx) => {
  return {
    message: {
      customType: "my-extension",
      content: "Additional context for the LLM",
      display: true,          // 是否在 TUI 显示
    },
  };
});
```

多个扩展的 `before_agent_start` 会**链式**执行——每个处理器看到的 `event.systemPrompt` 已包含前面处理器的修改。动态上下文、RAG、长期记忆都从这个钩子长出来。

## 9.3 注册工具

```typescript
import { Type } from "typebox";

pi.registerTool({
  name: "greet",
  label: "Greet",
  description: "Greet someone by name",
  parameters: Type.Object({
    name: Type.String({ description: "Name to greet" }),
  }),
  async execute(_id, params, _signal, _onUpdate, _ctx) {
    return {
      content: [{ type: "text", text: `Hello, ${params.name}!` }],
      details: {},
    };
  },
});
```

关键语义：

- `content` 发给 LLM，`details` 只用于 UI 渲染与状态恢复——**这个双轨分离是 pi 系工具的标志设计**（LLM 不需要你 UI 上那张漂亮表格的原始数据）；
- 失败 = 抛错误（会被标记为 error result 反馈给模型）；
- 返回 `terminate: true` 跳过 LLM 的自动跟进回复；
- `signal` 是 AbortSignal——长任务务必尊重它，`onUpdate` 可流式汇报进度。

> 💡 **社区经验：什么时候才值得给模型加一个工具？**
> Armin 的标准很克制：他的上下文里**只常驻一个**额外工具（本地任务追踪器）。其余能力全走 Skill + CLI——因为每个注册工具的 schema 都是每次请求的固定开销，且中途变更工具集会打乱 prompt cache。判断题：这个能力是模型**每个会话都可能主动调用**的吗？是 → 工具；只在特定任务用 → Skill + CLI 脚本。

## 9.4 命令、UI 与状态持久化

命令处理器的 `ctx` 能力很全：`ctx.ui`（notify / confirm / select / 自定义组件）、`ctx.sessionManager`（读写会话条目）、会话控制（`waitForIdle` / `newSession` / `fork` / `reload`）。

状态持久化用自定义会话条目：

```typescript
pi.appendEntry("my-state", { count: 42 });

pi.on("session_start", async (_event, ctx) => {
  for (const entry of ctx.sessionManager.getEntries()) {
    if (entry.type === "custom" && entry.customType === "my-state") {
      // 恢复状态
    }
  }
});
```

这是 Armin 强调的架构关键点：会话文件里除了模型消息还能存**不发给模型的自定义条目**——扩展状态随会话走，`/resume` 之后一切如初。TUI 侧，扩展可以渲染进度条、表格、文件选择器、预览窗……Mario 用它跑通了 DOOM（pi-doom 包），社区评价："能跑 DOOM，就能跑任何 dashboard。"

## 9.5 实战范例：危险命令门禁

Pi 不内置权限弹窗，但自建一个只要 20 行——这也是官方推荐的姿势：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.on("tool_call", async (event, ctx) => {
    if (event.toolName === "bash" && event.input.command?.includes("rm -rf")) {
      const ok = await ctx.ui.confirm(
        "Dangerous command detected",
        `Allow: ${event.input.command}`
      );
      if (!ok) return { block: true, reason: "Blocked by policy" };
    }
  });
}
```

社区把这条路走得很远：Ricardo Ruiz 的开源扩展集在 `tool_call` 上做危险命令黑名单，在 `tool_result` 上做**提示注入内容扫描**，再配 `session_start` 的系统提示加固——三层防线全是扩展，核心零改动。

## 9.6 开发调试工作流

1. `pi -e ./ext.ts --verbose` 临时加载看日志；
2. `ctx.ui.notify()` 当 print 调试用；
3. 改完 `/reload` 热重载（**这是"让 Pi 给自己写扩展"的关键闭环**：Agent 写 → reload → 测 → 改）；
4. 注意 `ctx.hasUI` / `ctx.mode`——你的扩展在 print/RPC 模式下没有 TUI 可用；
5. 学习资源：官方 50+ examples、`docs/extensions.md`、社区的 pi-extensions-skill（含 24 个模式与 15 个反模式清单）。

> 💡 **社区经验：起手式是"抄作业 + 改"**
> Armin："你可以直接用我的扩展，但整个思路其实是——把链接丢给你的 Agent，说'照这个做一个，改成我要的样子'。"社区值得抄的作业：他的 `/answer`（把模型的提问收拢成表单）、`/review`（分支审查）、`/files`（列出会话涉及文件并可 diff/reveal）；Nico 的 pi-subagents；pi-interactive-shell（可观测地跑交互式 CLI）。

## 9.7 Extension API 新增与 Breaking（0.82–0.84）

**新增能力：**

| 能力 | 版本 | 说明 |
|------|------|------|
| 完整 Provider Extension | 0.81.0 | 扩展可以注册**完整的 pi-ai provider**：认证、模型目录刷新、模型过滤、自定义流式传输。见 `docs/custom-provider.md` |
| `pi.registerMarkdownTransformer()` | 0.84.0 | 链式 hook，对 user/assistant 消息的 Markdown 做展示层转换（如自定义语法高亮、折叠块） |
| `tool_call` 事件支持 `terminate` | 0.84.1 | 被阻止的工具调用可以终止整个 tool batch，不再只是跳过单个工具 |
| `ctx.scopedModels` | 0.83.0 | 暴露 session 解析后的模型 scope，供扩展读取当前模型配置 |
| `outputPad` 设置 | 0.82.1 | 暴露给自定义消息渲染器 |

**⚠️ Breaking Changes：**

1. **TypeBox 升级到 1.3.7**（0.83.0）：移除 `Type.Base`、`Type.Awaited`、`Type.Promise`、`Type.AsyncIterator`、`Type.Iterator`、`Type.Options`、`Value.Mutate` 等废弃 API。用了这些的扩展需要迁移到新版 API。
2. **ModelRegistry.getApiKeyAndHeaders()** 返回类型变为 `ProviderHeaders`（`string | null`）。扩展必须处理 `null` 情况。
3. **Provider refresh context store** 改为只读 `context.stored` + 事务式 `context.publish()`，旧的直接写入方式不再生效。

> **小结**
> Extension = 事件（拦截与注入）+ 工具（新能力）+ 命令与 UI（人机交互）+ 自定义条目（状态）。配合热重载，它把 Pi 变成一个**能自我修改的运行时**——这是 Pi 区别于所有封闭 harness 的根本。

---

