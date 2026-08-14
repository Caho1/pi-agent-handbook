# 第 19 章 实战：从零搭一个带持久化与 Skills 的 Agent

把前六章拼成一个可跑的最小生产骨架（约 60 行核心逻辑）：

```typescript
import {
  Agent, AgentHarness, JsonlSessionRepo, NodeExecutionEnv,
  loadSkills, getOrThrow,
} from "@earendil-works/pi-agent-core";
import { getModel, getModels } from "@earendil-works/pi-ai";
import { Type } from "typebox";
import * as fs from "node:fs/promises";

// 1. 环境与会话
const env = new NodeExecutionEnv({ cwd: process.cwd() });
const repo = new JsonlSessionRepo({ cwd: "./sessions" });
const session = await repo.create({ cwd: "./sessions" });

// 2. 工具（错误必须 throw；content 给模型 / details 给 UI）
const readFileTool = {
  name: "read_file",
  description: "Read a file's contents",
  parameters: Type.Object({ path: Type.String() }),
  execute: async (_id: string, params: { path: string }) => {
    const text = await fs.readFile(params.path, "utf-8"); // 失败自然抛出
    return {
      content: [{ type: "text" as const, text }],
      details: { path: params.path, size: text.length },
    };
  },
};

// 3. Skills（目录里放 SKILL.md；诊断信息别忽略）
const skills = getOrThrow(await loadSkills(env, "./skills"));

// 4. Harness：配置一次，处处生效
const harness = new AgentHarness({
  env,
  session,
  models: getModels(),
  model: getModel("anthropic", "claude-sonnet-4-20250514"),
  systemPrompt: "You are a helpful coding assistant.",
  tools: [readFileTool],
  resources: { skills, promptTemplates: [] },
});

// 5. 钩子：一个门禁 + 一个观测
harness.on("tool_call", async (event) => {
  if (event.toolName === "read_file" && event.args.path.includes("secret")) {
    return { block: true, reason: "Blocked: sensitive path" };
  }
});
harness.subscribe((event) => {
  if (event.type === "save_point") console.log("[persisted]");
});

// 6. Agent 挂上 Harness，事件驱动 UI
const agent = new Agent({ harness });
agent.subscribe((e) => {
  if (e.type === "message_update" &&
      e.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(e.assistantMessageEvent.delta);
  }
});

await agent.prompt("List the exported functions in src/index.ts.");
```

**四者分工**：Agent 管事件与开发者体验，Harness 管生命周期与快照，Session 管追加式存储，ExecutionEnv 管与外部世界的安全交互。

**接下来的迭代路线**（每条都有对应章节）：

1. 多轮控制：接入 `steer/followUp/nextTurn`（16.4）；
2. 自动压缩：`turn_end` 挂 `shouldCompact` 决策（18.1）；
3. 动态系统提示：`systemPrompt` 换成异步回调，或用 `before_agent_start` 注入（18.2）；
4. 会话 UI：`navigateTree` + 分支摘要做出 `/tree` 的体验（16.2、17.1）；
5. 多模型：UI 下拉 → `setModel()`，save point 自动接管生效时机（16.1）。

**测试策略**：用 faux provider（假模型，返回脚本化的流事件）测试完整的 harness 行为——事件顺序、save point、abort、队列 drain 都是确定性的，可以精确断言；工具单测直接调 `execute` 并断言 throw；官方仓库的 `test:harness` 独立 vitest 配置是现成范本。

> 💡 **社区经验：从 coding-agent 迁移到 harness 的信号**
> 如果你已经基于 pi-coding-agent 的 SDK 做集成，什么时候该下沉到 pi-agent-core？社区的判断标准：当你开始想**替换** pi-coding-agent 的某个内置行为（自己的工具集、自己的会话 UI、自己的压缩策略）而不是**追加**时。追加用 Extension/SDK 足够；替换就该直接持有 Harness。迁移要点：旧 API 的 `syncFromTree`/`shell` 概念已由 `createTurnState`/`applyTurnState`/`executeTurn` 与 ExecutionEnv 取代，模型变更语义统一为"save point 生效"。

> **小结**
> pi-agent-core 的全部设计可以压缩成三句话：**错误进类型（Result）、配置进快照（Snapshot 隔离）、状态进条目树（append-only Session）**。掌握这三句，剩下的 API 都是推论。

---

