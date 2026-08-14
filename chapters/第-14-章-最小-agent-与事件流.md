# 第 14 章 最小 Agent 与事件流

## 14.1 三行心智模型：创建 → 订阅 → 提示

```typescript
import { Agent } from "@earendil-works/pi-agent-core";
import { getModel } from "@earendil-works/pi-ai";

const agent = new Agent({
  initialState: {
    systemPrompt: "You are a helpful assistant.",
    model: getModel("anthropic", "claude-sonnet-4-20250514"),
  },
});

agent.subscribe((event) => {
  if (event.type === "message_update" &&
      event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

await agent.prompt("Hello!");
```

`await agent.prompt()` 在**整轮**（含全部工具循环）结束、且所有异步订阅者执行完毕后才 resolve。底层循环没有 max-steps 旋钮——"loop 一直转到 Agent 说做完了"，这是刻意设计。

## 14.2 事件序列：一切 UI 的根

无工具的一轮：

```
agent_start → turn_start
  → message_start/end (user)
  → message_start → message_update… → message_end (assistant)
→ turn_end → agent_end
```

带工具调用时在 assistant 消息后展开：

```
… message_end (assistant with toolCall)
→ tool_execution_start { toolCallId, toolName, args }
→ tool_execution_update…（工具支持流式时）
→ tool_execution_end { result }
→ message_start/end (toolResult)
→ turn_end { toolResults }
→ turn_start（下一轮：LLM 消化工具结果）→ … → agent_end
```

工具默认 **parallel** 执行：验证串行、执行并发、结果按声明顺序回填；任一工具标记 `executionMode: "sequential"` 则整批退化串行。打字机效果盯 `message_update`，进度条盯 `tool_execution_*`——就这么直白。

## 14.3 什么时候升级到 AgentHarness

裸 `Agent` 的三个生产瓶颈：状态易失（重启即忘）、上下文膨胀（终会撞窗）、无环境隔离（工具直捅宿主文件系统）。`AgentHarness` 对应给出 Session（持久化 + 分支）、Compaction（自动压缩）、ExecutionEnv（环境抽象）。升级是**封装不是重写**——事件模型不变。原型期用 Agent，见用户前上 Harness。

## 14.4 Agent 更新（0.81–0.84）

**新增能力：**

| 能力 | 版本 | 说明 |
|------|------|------|
| `shouldStopAfterTurn` | 0.82.0 | AgentOptions，完成当前 turn 后优雅停止（不中断进行中的工具调用） |
| `beforeToolCall` / `afterToolCall` 钩子 | 0.82.0 | AgentOptions 级别，在工具执行前后插入逻辑 |
| `toolExecution: "parallel" \| "sequential"` | 0.81.0 | 显式控制工具执行模式 |
| `agent.signal` | 0.81.1 | 暴露当前 turn 的 AbortSignal |
| `steer()` / `followUp()` | 0.81.0 | 替代旧 `queueMessage`，语义更清晰 |
| `terminate: true` tool-result hint | 0.84.1 | 工具结果标记 terminate 后跳过自动 follow-up LLM 调用 |
| `thinkingBudgets` | 0.84.0 | AgentOptions，按级别配置思考 token 预算 |
| `sessionId` | 0.84.0 | provider session caching |
| `maxRetryDelayMs` | 0.83.0 | 重试延迟上限 |
| max thinking level | 0.84.1 | xhigh 之后新增 max 级别 |
| `AgentTool.prepareArguments` hook | 0.84.1 | 工具参数预处理钩子 |

**⚠️ Breaking：`Agent.reset()` 在活跃运行时拒绝执行（0.84.0）。** 旧行为会清空 transcript；新行为直接抛错，防止运行中状态损坏。需要重置时先 abort 当前 turn。

