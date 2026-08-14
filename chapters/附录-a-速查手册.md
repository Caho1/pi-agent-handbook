# 附录 A 速查手册

> 完整穷尽版见原始参考文档《Pi Coding Agent 开发指导手册》第 16 章与《Pi Agent 开发指导手册》第 15 章。此处为高频子集。

## A.1 CLI 启动参数

```bash
pi                                    # 交互模式
pi -p "..." / --print                 # print 模式
pi --mode json|rpc                    # JSON / RPC
pi -c / -r                            # 继续最近 / 浏览恢复
pi -m <provider>/<model>              # 指定模型（或 --provider/--model）
pi --tools read,grep,find,ls          # 工具白名单
pi --exclude-tools <list>             # 黑名单
pi --no-builtin-tools / --no-tools    # 禁内置 / 禁全部
pi -e ./ext.ts                        # 临时加载扩展/包
pi --no-session                       # 不落盘
pi --session-dir <dir>                # 会话目录
pi --name "..."                       # 命名会话
pi --api-key <key>                    # 一次性覆盖 key
pi --list-models                      # 列出模型
pi install|remove|update|list         # 包管理
pi update --self                      # 升级自身
```

## A.2 交互命令（高频）

`/login` `/logout` `/model` `/theme` `/new` `/resume` `/fork` `/clone` `/tree` `/compact` `/reload` `/export` `/session` `/skill:<name>` `/<template>` `/quit`

## A.3 快捷键（高频）

| 键 | 作用 |
|---|---|
| `Enter` | 发送 / 运行中 = steering |
| `Alt+Enter` | follow-up 排队 |
| `Shift+Enter` 或 `\` | 换行 |
| `Esc` | 中止当前运行 |
| `Ctrl+L` | 模型选择 |
| `Ctrl+P` / `Shift+Ctrl+P` | 循环 enabledModels |
| `Shift+Tab` | 循环思考级别 |
| `Ctrl+G` | 外部编辑器 |
| `@` | 文件模糊补全 |
| `!cmd` / `!!cmd` | 跑命令（进 / 不进上下文） |

## A.4 settings.json 高频字段

`defaultProvider` `defaultModel` `defaultThinkingLevel` `theme` `enabledModels[]` `compaction.{enabled,reserveTokens,keepRecentTokens}` `retry.{enabled,maxRetries,baseDelayMs}` `steeringMode` `followUpMode` `transport` `terminal.showImages` `images.blockImages` `shellPath` `shellCommandPrefix` `sessionDir` `packages[]` `extensions[]` `skills[]` `prompts[]` `themes[]` `enableSkillCommands`

## A.5 环境变量

| 变量 | 说明 |
|---|---|
| `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` / `DEEPSEEK_API_KEY` / `GOOGLE_API_KEY` / `AZURE_OPENAI_API_KEY` … | 各 provider 凭证 |
| `PI_CODING_AGENT_DIR` | 配置目录（默认 `~/.pi/agent`） |
| `PI_CODING_AGENT_SESSION_DIR` | 会话目录（`--session-dir` 优先） |
| `PI_PACKAGE_DIR` | 包目录（Nix/Guix 场景） |
| `PI_OFFLINE` | 禁用启动期网络 |
| `PI_SKIP_VERSION_CHECK` | 跳过版本检查 |
| `PI_TELEMETRY` | 遥测开关 |
| `PI_CACHE_RETENTION=long` | 延长 prompt cache |
| `PI_EXPERIMENTAL` | 实验功能 |
| `VISUAL` / `EDITOR` | Ctrl+G 编辑器 |

## A.6 Harness 事件速查（自建 Agent 用）

- **底层透传**：`agent_start` `turn_start` `message_start/update/end` `tool_execution_start/update/end` `turn_end` `agent_end`
- **可返回结果**：`before_agent_start` `context` `before_provider_request` `before_provider_payload` `tool_call` `tool_result` `session_before_compact` `session_before_tree`
- **纯观测**：`after_provider_response` `session_compact` `session_tree` `model_update` `thinking_level_update` `tools_update` `resources_update` `queue_update` `save_point` `abort` `settled`

## A.7 Phase × 操作矩阵

| | idle | turn | compaction / branch_summary |
|---|---|---|---|
| prompt / skill / promptFromTemplate / compact / navigateTree / reset | ✅ | ❌ busy | ❌ busy |
| steer / followUp / nextTurn / abort | （无意义/✅） | ✅ | 部分（abort ✅） |
| set* 配置 | ✅ | ✅（save point 生效） | ✅ |

---

