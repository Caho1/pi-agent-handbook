# 第 11 章 print / JSON / RPC：脚本化与跨语言集成

## 11.1 三种无界面模式的选择

| 维度 | Print | JSON | RPC |
|---|---|---|---|
| 启动 | `pi -p "..."` 或管道自动降级 | `pi --mode json` | `pi --mode rpc` |
| 输出 | 最终回复纯文本 | JSONL 事件流 | JSON-RPC 消息帧 |
| 适用 | shell 脚本、CI、一次性问答 | 结构化日志、程序解析 | Python/Go/Rust 等跨语言集成 |
| stdin | 可管道喂文本 | 可管道喂文本 | 是协议通道，**不要**喂普通文本 |

三者都完整支持扩展、Skill、会话持久化（可 `--no-session` 关闭）。

## 11.2 Print 模式：把 Pi 当 Unix 工具

```bash
# 管道即输入
cat error.log | pi -p "Diagnose this stack trace"

# 附件
pi -p @design.png "Implement this UI in React"

# CI 里的只读审查（危险能力全关）
pi --tools read,grep,find,ls -p "Review the diff for obvious bugs" 

# 命名一次性任务（便于日后 pi -r 找回）
pi --name "utils logging" -p "Add debug logs to utils.ts and run tests"
```

## 11.3 JSON 模式：解析事件流

```bash
pi --mode json "List files" | while read -r line; do
  # 每行一个事件：agent_start / message_update / tool_execution_* / agent_end ...
  echo "$line" | jq -r 'select(.type=="message_end") | .message.content[]?.text // empty'
done
```

事件类型与 SDK 的事件模型一致（第 14 章详解），因此 JSON 模式常被用作"不写 Node 也能拿到全事件流"的穷人版 SDK。

## 11.4 RPC 模式：跨语言长连接

以 LF 分隔的 JSONL 在 stdin/stdout 上做 JSON-RPC 风格通信：启动 `pi --mode rpc`（常配 `--no-session`），发送 `prompt` / `steer` / `abort` 等命令帧，接收事件与错误帧；还有扩展 UI 子协议供你把 `ctx.ui.confirm` 之类的交互桥接到宿主应用。Python 骨架：

```python
import json, subprocess

proc = subprocess.Popen(
    ["pi", "--mode", "rpc", "--no-session"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True,
)

def send(cmd):
    proc.stdin.write(json.dumps(cmd) + "\n")
    proc.stdin.flush()

send({"type": "prompt", "text": "Summarize package.json"})
for line in proc.stdout:
    event = json.loads(line)
    if event.get("type") == "agent_end":
        break
```

协议细节见 `docs/rpc.md`。经验：把 RPC 进程当**长驻服务**复用，而不是每问一次拉一个进程——启动成本与鉴权都摊薄了。

## 11.5 RPC / JSON 模式更新（0.81–0.84）

**⚠️ Breaking：message_update 事件改为增量 delta（0.84.0）。** 旧版 `message_update` 携带累积的完整 `message` 对象；新版只发 `assistantMessageEvent` 增量 delta，不再包含累积 message 和 partial 字段。客户端需要在 `message_start` 和 `message_end` 之间自行拼装。迁移方式：在收到 `message_start` 时初始化一个空消息对象，每次 `message_update` 追加 delta 内容，`message_end` 时完成。

**新增能力：**

| 能力 | 版本 | 说明 |
|------|------|------|
| `bash_execution_update` 流式事件 | 0.82.0 | 直接 RPC bash 命令的输出按 request ID 关联流式推送，不再等命令结束才返回 |
| `get_available_thinking_levels` 命令 | 0.81.0 | RPC 客户端可查询当前模型支持的推理级别列表 |
| Compaction / branch-summary 重试事件 | 0.81.1 | `summarization_retry_scheduled` / `summarization_retry_attempt_start` / `summarization_retry_finished`，瞬时 provider 失败会按配置的重试策略自动重试 |
| `pi auth print-api-key` / `print-bearer-token` | 0.83.0 | 为外部 RPC 客户端导出已配置的凭证，自动刷新 OAuth token |
| `pi auth check` | 0.84.1 | 一键验证凭证有效性 |

> **小结**
> print 管道化、JSON 结构化、RPC 跨语言。三句口诀：非 TTY 自动降级 print；JSON 事件与 SDK 同构；RPC 的 stdin 是协议不是聊天框。

---

