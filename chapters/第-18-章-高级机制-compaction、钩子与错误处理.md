# 第 18 章 高级机制：Compaction、钩子与错误处理

## 18.1 Compaction 内幕

第 5 章讲了"怎么用"，这里讲"怎么造"。核心函数链：

```
calculateContextTokens(session) → shouldCompact(tokens, settings)?
→ prepareCompaction()：findCutPoint(messages, keepRecentTokens) 找切点
→ serializeConversation() 序列化老消息（工具结果截断到固定长度！）
→ generateSummary(text, model, apiKey, signal) 模型生成摘要
→ 写入 compaction 条目 { summary, firstKeptEntryId, tokensBefore }
```

`CompactionSettings`：`enabled`（默认 true）、`reserveTokens`（core 默认 2000；pi-coding-agent 拉到 16384）、`keepRecentTokens`（core 默认 4000；CLI 默认 20000）。自动策略常挂在 `turn_end` 决策点；手动 `harness.compact()`。Branch Summary 走同构管道（`generateBranchSummary` / `prepareBranchEntries`），为树导航离开的分支生成摘要。

> ⚠️ **踩坑提示**
> ① core 的默认 reserve/keep 值是给小场景的，接真实编码工作流请参照 CLI 的量级配置；② 压缩要求 `idle`——别在 turn 中触发；③ 摘要模型可以换便宜的，但摘要质量直接决定后续所有轮次的地基，省这点钱常常得不偿失。

### Compaction 可靠性（0.81.1 新增）

压缩与 branch summary 的瞬时失败现在会**自动重试**：

- 重试调度在 `session_before_compact` 之后立即发生；
- 每次重试前触发 `session_before_compact_retry` 钩子；
- 最终失败时通过 `session_compaction_failed` 报告；
- ⚠️ 自动重试会**覆盖旧的失败条目**，但只允许替换尚未生效的条目。

RPC / JSON 模式下对应事件：`summarization_retry_scheduled`、`summarization_retry_attempt_start`、`summarization_retry_finished`。

## 18.2 钩子系统：事件 + 结果归约

Harness 的钩子不是"回调列表"，而是**事件驱动 + 类型化 reducer**：事件只携带描述性 payload；只有特定事件允许返回结果；多个钩子的结果由每事件专属的 reducer 显式合并（而非"后注册的偷偷覆盖"）；框架等待所有钩子 settle，顺序确定。

**Listener（`subscribe()`）观测，Hook（`on()`）干预**——这一区分贯穿始终。

结果产生事件速查（完整表见原参考文档 15.4）：

| 事件 | 可返回 | 典型用途 |
|---|---|---|
| `before_agent_start` | `{ messages?, systemPrompt? }` | 注入上下文 / 换系统提示（动态记忆、RAG 从这里长出来） |
| `context` | `{ messages }` | 整体替换上下文（自定义剪枝） |
| `before_provider_request` | streamOptions **patch** | 加/删 header、改 transport；显式 `undefined` = 删除字段；多钩子按注册顺序 reduce |
| `before_provider_payload` | `{ payload }` | 有序变换链：每个钩子接前一个的输出 |
| `tool_call` | `{ block?, reason? }` | 权限门禁（第 9 章 CLI 版的本体） |
| `tool_result` | `{ content?, details?, isError?, terminate? }` | 改写工具输出 / 注入检测 / 提前终止 |
| `session_before_compact` | `{ cancel?, compaction? }` | 取消或完全接管压缩 |
| `session_before_tree` | `{ cancel?, summary?, customInstructions?, label? }` | 接管分支摘要 |

注册返回清理函数，务必在组件卸载时调用；钩子内部拿到的对象遵循快照拷贝语义，别去改共享引用。

## 18.3 分层错误模型

| 层 | 错误类型 | 传递方式 |
|---|---|---|
| 环境层 | `FileError` / `ExecutionError`（带 code） | `Result` 返回，绝不 throw |
| 会话层 | `SessionError` | `Result` |
| 压缩/分支 | `CompactionError` / `BranchSummaryError` | `Result` |
| 编排层公共 API | `AgentHarnessError`（如 `"busy"`） | **throw**（这是应用边界） |

恢复策略三板斧：公共 API 外围 try/catch 并按错误码分派（`busy` → 提示稍后 / 排队）；`Result` 链路在最靠近现场处处理并转换为上层语义；压缩失败可回退"不压缩继续跑 + 提示用户手动开新会话"。钩子抛错不会让 Harness 卡死在中间态——失败清理会 flush 挂起写入并把 phase 恢复 idle，但你应当在钩子内部自捕获，别把业务异常泄给框架。

