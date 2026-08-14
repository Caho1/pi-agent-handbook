# 第 16 章 AgentHarness 编排层

Harness 是本框架的核心抽象：底层 loop 解决"如何完成一次对话"，Harness 解决"多轮对话、工具调用、外部干预、配置变更交织时，如何保持状态有序、行为可预测、故障可恢复"。

## 16.1 状态四分法（先背下来）

| 状态类 | 是什么 | 关键语义 |
|---|---|---|
| **Harness Config** | 活配置：model、thinkingLevel、tools、activeToolNames、resources、streamOptions、systemPrompt | setter 立即写入，但**不会**触碰飞行中的请求 |
| **Turn Snapshot** | `createTurnState()` 产出的**不可变**单轮执行上下文 | 创建即冻结：消息、解析后的资源与系统提示、模型、工具、流选项浅拷贝 |
| **Session** | 持久化条目树，只含**已提交**内容 | 读取不含排队写入；leaf 变更也是持久条目 |
| **Phase** | `"idle" \| "turn" \| "compaction" \| "branch_summary" \| "retry"` | 显式并发闸门 |

**配置热更新的时间线**（理解 Harness 的钥匙）：

```
T0 idle：prompt("Hello") → Snapshot_A（model = gpt-4o），请求已发出
T1 turn 中：setModel(claude) → 只改 Harness Config，Snapshot_A 不动
T2 turn 完成 + tool results 完成 → Save Point：
     flush 挂起写入 → createTurnState() → Snapshot_B（model = claude）
   下一轮用 Snapshot_B
```

"配置写活状态、执行读快照"的双层设计让热更新**既实时又安全**：不用等整个 run 结束就能生效（下一轮即用），又绝不撕裂在途请求。凭证是唯一例外——`getApiKeyAndHeaders()` 每次 provider 请求时解析，保证过期 token 可刷新。

## 16.2 Phase 与操作分级

- **结构性操作**（要求 `idle`，否则抛 `AgentHarnessError("busy")`）：`prompt` / `skill` / `promptFromTemplate` / `compact` / `navigateTree` / `reset`；
- **队列操作**（任何时候可调）：`steer` / `followUp` / `nextTurn` / `abort`；
- **配置 setter**（idle 与 turn 中均可调）：`setModel` / `setThinkingLevel` / `setTools` / `setActiveTools` / `setResources` / `setSystemPrompt` / `setStreamOptions` / `setSteeringMode` / `setFollowUpMode`。

写 UI 时的对应纪律：结构性按钮在 busy 时置灰；插话框永远可用。

## 16.3 三个入口与统一流程

`prompt(text, {images?})` / `skill(name, params?)` / `promptFromTemplate(name, params?)` 只在"派生首条文本"上不同（原文 / 按 agentskills.io 规范格式化 skill 调用 / 填充模板参数），之后共享同一条路径：

```
断言 idle → phase = "turn" → createTurnState()（快照冻结）
→ 派生 invocation 文本（用同一份快照解析资源，保证一轮内一致）
→ executeTurn()（流式、工具循环、队列注入点）
→ Save Point（flush 写入；若还要继续则生成新快照）
→ … → agent_end → settled（所有 listener 落定，phase 回 idle）
```

`settled` 是最终屏障：`await prompt()` / `waitForIdle()` 的 resolve 不仅等 `agent_end` 事件产生，还等其全部 listener 执行完。

## 16.4 队列三兄弟与 abort 语义

| API | 投递时机 | abort() 是否清除 |
|---|---|---|
| `steer(text)` | 当前 turn 完成后、下一 turn 前插入（工具执行中即可打断走向） | **清除** |
| `followUp(text)` | 无更多工具、steering 队列空之后，`agent_end` 前追加一轮 | **清除** |
| `nextTurn(text)` | 排在**下一次用户主动 prompt** 的输入之前；用户不发起则不触发 | **保留** |

`abort()`：向底层发取消信号（中断流与运行中工具）→ 清 steer/followUp 队列（`AbortEvent` 告知被清了什么）→ **不丢** pending session writes（在下一个 save point / agent_end / 失败清理时落盘）→ 等待完全 settle，phase 回 `idle`。

`nextTurn` 是最容易被忽视的利器：给"下一次用户提问"预埋上下文（"记住：提交前先跑测试"），abort 也冲不掉。

## 16.5 与 pi-coding-agent 的对照

你在第二部分学的每个 CLI 行为都能在 Harness 上找到本体：TUI 的 Enter 插话 = `steer()`；Alt+Enter = `followUp()`；`/model` = `setModel()`（save point 生效）；`/compact` = `compact()`；`/tree` = `navigateTree()`。自建 Agent 时照着这张对照表抄 UX 即可。

## 16.6 AgentHarness v2（0.84.0 Breaking）

⚠️ **AgentHarness v2 现在是默认导出**。从 `@earendil-works/pi-agent-core` 直接 import 就是 v2，旧的 `experimental` entrypoint 已移除。

v2 的核心变化：

| 变化 | 说明 |
|------|------|
| `models` 必需 | `AgentHarnessOptions.models` 从可选变为**必需字段**，必须显式传入模型注册表 |
| `getApiKeyAndHeaders` 移除 | 认证逻辑改由 provider registry 内部处理 |
| `ExecutionEnv` 替换 | 依赖改为 `toolContext` + `AgentHarnessTool` 组合，不再传整个 ExecutionEnv |
| `AgentState` 重构 | 状态对象内部结构调整，直接操作 state 的代码需要适配 |

迁移要点：构造时确保 `models` 字段不为空；如果有自定义认证逻辑，改用 `pi-ai` 的 provider registry；如果之前传 `ExecutionEnv`，改为构造 `toolContext` 并注册 `AgentHarnessTool`。

