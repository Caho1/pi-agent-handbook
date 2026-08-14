# 第 12 章 SDK 模式：把 Pi 嵌进你的应用

SDK 是 OpenClaw 选择的道路：`@earendil-works/pi-coding-agent` 同时是 CLI 也是库，`import` 即获得与 CLI 完全一致的运行时。

## 12.1 最小示例

```typescript
import { createAgentSession } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession();

session.subscribe((event) => {
  if (event.type === "message_update") {
    process.stdout.write(event.assistantMessageEvent?.delta ?? "");
  }
});

await session.prompt("List the files in this directory");
await session.dispose();
```

`createAgentSession(options)` 的常用选项：工作目录、模型（provider/model 字符串或自定义 Model）、工具集（`createCodingTools()` 全套 / `createReadOnlyTools()` 只读 / 单个工厂函数自由组合）、系统提示、资源加载器、会话管理器（持久化 or `SessionManager.inMemory()`）。

## 12.2 AgentSession 关键 API

| 方法 | 说明 |
|---|---|
| `prompt(text, options?)` | 发送并等待整轮完成（含工具循环） |
| `steer(text)` / `followUp(text)` | 与 TUI 同语义的两种插话 |
| `subscribe(listener)` | 订阅事件流，返回取消函数 |
| `setModel(model)` / `setThinkingLevel(level)` / `cycleModel()` | 运行时切换 |
| `compact(customInstructions?)` / `abortCompaction()` | 压缩控制 |
| `abort()` | 中止当前操作 |
| `dispose()` | 释放资源 |

## 12.3 会话替换：AgentSessionRuntime

要实现 `/new`、`/resume`、`/fork` 这类"换会话"的语义，用 `createAgentSessionRuntime(factory, options)` 得到 `AgentSessionRuntime`：

```typescript
runtime.newSession();
runtime.switchSession(path);
runtime.fork(entryId, options?);
runtime.importFromJsonl(path);
```

> ⚠️ **踩坑提示**
> 会话替换后 `runtime.session` 是**新对象**——旧的事件订阅不会自动迁移，必须重新 `subscribe`。这是 SDK 集成里最常见的一个 bug 来源。

## 12.4 ⚠️ v4 Session 系统（0.84.0 Breaking）

0.84.0 引入了全新的 **lane-based Session 系统**，替代旧 session 模型。主要变化：

- `Session`、`SessionStorage`、`SessionRepo` 全部重写为 v4 API；
- 新增 **durable operation records**（持久化操作记录）；
- 新增 **global facts**（全局事实层）；
- 新增 **shared sequence numbers**（共享序列号）；
- 新增 **tree-scoped lane views**（树作用域的车道视图）；
- ⚠️ 旧 JSONL / in-memory repository API 已移除，迁移到 `JsonlSessionRepo` 或 `InMemorySessionRepo`；
- ⚠️ `FileSystem.renameFile()` 成为必需操作。

新增查询方法：

```typescript
session.findEntriesOnBranch(entryId, options?)  // 分支查询
session.findEntryOnBranch(entryId, options?)    // 单条查询
session.findOpenOperations(options?)             // 恢复查询
```

`RecordQuery.operationKind` 支持过滤特定类型的操作记录。

### 12.4.1 AgentHarness v2 默认导出（0.84.0 Breaking）

`AgentHarness` v2 从实验性 entrypoint 提升为**默认包导出**。旧版通过 `@earendil-works/pi-agent-core/experimental` 导入的方式已移除。

⚠️ `AgentHarnessOptions.models` 变为**必需字段**，`getApiKeyAndHeaders` 已移除。`ExecutionEnv` 依赖替换为 `toolContext` + `AgentHarnessTool`。

详见附录 C 迁移指南。

## 12.5 自定义工具与资源

SDK 下注册工具与 Extension 同构（`defineTool` + TypeBox schema），资源发现用 `DefaultResourceLoader`（扩展/skills/prompts/themes/context files 全套），`SessionManager` 静态方法覆盖会话文件的全生命周期（`create` / `open` / `continueRecent` / `forkFrom` / `list` / `inMemory`）。`AuthStorage` 与 `ModelRegistry` 复用 CLI 的凭证与模型解析逻辑——**你的应用天然继承用户在 `~/.pi` 里的一切配置**（也可以完全隔离，传入自定义目录）。

## 12.6 该选 SDK 还是 RPC？

- 宿主是 Node/TS、要深度定制 UI 或工具 → **SDK**（OpenClaw 路线）；
- 宿主是其他语言、或想进程隔离 → **RPC**；
- 只要结果不要过程 → **print/JSON** 就够了。

> **小结**
> SDK = "没有 TUI 的完整 Pi"。事件模型、工具语义、会话格式与 CLI 完全一致，学一套用五处。想看工业级用法，OpenClaw 的源码是最好的教材。

---

