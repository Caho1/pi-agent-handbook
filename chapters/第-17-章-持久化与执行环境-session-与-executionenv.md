# 第 17 章 持久化与执行环境：Session 与 ExecutionEnv

## 17.1 Session：追加式条目树

Session 是**只追加**的树：每个条目有 id（UUID v7，天然时间有序）与 parentId，当前位置由持久化的 `leaf` 条目标记（不是内存光标——崩溃后从最新 leaf 条目重建位置，这是 crash 恢复的关键）。

条目类型速记：

| 条目 | 用途 |
|---|---|
| `message` | 一条 AgentMessage |
| `model_change` / `thinking_level_change` / `active_tools_change` | 配置变更审计轨迹（后两者分支作用域） |
| `compaction` | 压缩摘要 + `firstKeptEntryId` + `tokensBefore` |
| `branch_summary` | 离开分支时的摘要（`fromId`） |
| `custom` / `custom_message` | 应用/扩展自定义状态（可选是否展示、是否给模型） |
| `label` | 给任意节点贴标签 |
| `session_info` | 会话名等元信息 |
| `leaf` | 当前活跃叶子指针（`targetId` 或 null=根） |

两个内置实现：`JsonlSessionRepo`（一行一条目，人可读、可 grep、可流式处理——`/export` 分享的就是它）与 `MemorySessionRepo`（测试与临时会话）。`fork` 复制到新文件，导航在树内移动 leaf。

```typescript
import { JsonlSessionRepo } from "@earendil-works/pi-agent-core";

const repo = new JsonlSessionRepo({ cwd: "./sessions" });
const session = await repo.create({ cwd: "./sessions" });
```

> 💡 **社区经验：把会话当数据资产**
> JSONL 会话是 Pi 生态的隐形金矿：Armin 写过"读同事分享的 session"的 Skill 辅助代码评审；官方号召公开 OSS session 用于改进模型与评测——因为这些带着失败与修复的真实轨迹比 benchmark 有价值得多。自建 Agent 时，请一开始就把会话格式当**对外契约**设计，而不是内部实现细节。

## 17.2 ⚠️ v4 Session 系统（0.84.0 Breaking）

0.84.0 用**lane-based 模型**重写了整个 Session 层。如果你的代码直接操作 `SessionRepo` 或 `Session`，必须迁移：

| 旧 API | 新 API | 说明 |
|--------|--------|------|
| `session.entries()` | `session.findEntriesOnBranch(entryId, options?)` | 分支作用域查询 |
| `session.getEntry(id)` | `session.findEntryOnBranch(entryId, options?)` | 单条查询 |
| 手动遍历判断活跃操作 | `session.findOpenOperations(options?)` | 恢复查询 |
| `RecordQuery.type` 过滤 | `RecordQuery.operationKind` | 操作类型过滤 |
| 直接写 JSONL | `JsonlSessionRepo` / `InMemorySessionRepo` | 旧 repository API 已移除 |

新概念：

- **Lane**：Session 内部按操作类型分车道（message lane、config lane、compaction lane……），写入互不阻塞；
- **Durable operation records**：操作记录持久化，崩溃后可恢复未完成操作；
- **Global facts**：跨分支的全局事实层，compaction 摘要和关键决策存在这里；
- **Shared sequence numbers**：所有 lane 共享全局序列号，保证因果顺序；
- **Tree-scoped lane views**：树导航时只看当前分支的 lane 视图。

⚠️ `FileSystem.renameFile()` 变为必需操作（lane 重命名用）。

> **迁移建议**：如果你的 Agent 只用 `SessionManager.create()` / `open()` / `continueRecent()` 这些高层 API，大概率不需要改——它们内部已适配 v4。只有直接操作 repo 或解析 JSONL 的代码才需要迁移。详见附录 C。

## 17.3 ExecutionEnv：文件系统与 Shell 的抽象

```typescript
interface ExecutionEnv extends FileSystem, Shell {
  cwd: string;
}
// FileSystem: readTextFile / writeFile / appendFile / listDir / fileInfo
//             / exists / createDir / remove / canonicalPath ...
// Shell:      exec(command, options?) → { stdout, stderr, exitCode }
```

全部方法返回 `Result`，错误映射为带 code 的 `FileError` / `ExecutionError`（`not_found`、`permission_denied`、`timeout`……）。Node 端用现成的 `NodeExecutionEnv`；浏览器端框架做了 **Node-only 导出隔离**——Node 实现走独立入口，主入口在浏览器可安全导入。抽象层的意义：换掉 env 就能把同一个 Agent 塞进容器、远程机、虚拟文件系统或多租户沙箱，工具代码零改动。Skill/模板加载器（`loadSkills` / `loadPromptTemplates` 及多目录带来源版本）也都吃 env，同样可被沙箱化。

