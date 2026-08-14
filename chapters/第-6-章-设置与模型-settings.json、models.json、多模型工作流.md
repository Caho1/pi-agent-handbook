# 第 6 章 设置与模型：settings.json、models.json、多模型工作流

## 6.1 配置目录一张图

```
~/.pi/agent/                 # 全局
├── settings.json            # 全局设置
├── auth.json                # 凭证（/login 写入，仅当前用户可读）
├── models.json              # 自定义 provider / 模型
├── AGENTS.md                # 全局指令
├── sessions/                # 会话存储
├── skills/  prompts/  extensions/  themes/   # 全局资源
└── packages/                # pi install 安装的包

<project>/.pi/               # 项目级（需信任）
├── settings.json            # 覆盖全局（嵌套对象按 key 合并）
├── SYSTEM.md / APPEND_SYSTEM.md
└── skills/  prompts/  extensions/  themes/
```

合并规则示例：全局 `compaction.reserveTokens = 16384`，项目只写 `{"compaction": {"reserveTokens": 8192}}`，则 `enabled` 仍继承全局的 `true`。环境变量 `PI_CODING_AGENT_DIR` 可整体改址（Nix 等特殊环境用 `PI_PACKAGE_DIR`）。

## 6.2 settings.json 核心项

完整字段表见附录 A，日常最常动的：

```json
{
  "defaultProvider": "anthropic",
  "defaultModel": "claude-sonnet-4-20250514",
  "defaultThinkingLevel": "medium",
  "theme": "dark",
  "compaction": { "enabled": true, "reserveTokens": 16384, "keepRecentTokens": 20000 },
  "retry": { "enabled": true, "maxRetries": 3 },
  "enabledModels": ["claude-*", "gpt-4o"],
  "steeringMode": "one-at-a-time",
  "packages": ["pi-skills"],
  "shellCommandPrefix": "",
  "hideThinkingBlock": false
}
```

运行时改动大多有对应命令（`/model`、`/theme` 等），改 settings.json 后 `/reload` 生效。

## 6.3 模型选择与切换

- `/model` 或 `Ctrl+L`：选择器切换（**会话中途可切**，上下文无缝携带——pi-ai 会做跨 provider 的思考痕迹转换，见第 13 章）；
- `Ctrl+P` / `Shift+Ctrl+P`：在 `enabledModels` 白名单里循环（支持 `claude-*` 通配）；
- `Shift+Tab`：循环思考级别（off / minimal / low / medium / high，映射到各家的 reasoning effort / thinking budget）；
- 启动指定：`pi --provider anthropic --model claude-sonnet-4-20250514`，或前缀写法 `pi -m anthropic/claude-sonnet-4-20250514`；`pi --list-models` 列出全部可用。

> 💡 **社区经验：多模型是 Pi 的日常，不是噱头**
> Daniel Koller："每个会话里我都在 Anthropic 的 Opus/Sonnet 和 OpenAI 的 Codex 之间切换，没有哪个 coding agent 把切换做得这么顺。"典型分工：贵而强的模型做架构与难题，快而便宜的做批量执行与格式化任务。切换是即时的（下一 turn 生效），思考痕迹自动转换为 `<thinking>` 文本让新模型可读。

## 6.4 models.json：接入任何模型

自定义 provider 只要求 API 兼容 OpenAI / Anthropic / Google 三种格式之一。本地 Ollama 示例：

```json
{
  "providers": {
    "ollama-local": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        {
          "id": "qwen2.5-coder:7b",
          "name": "Qwen2.5 Coder 7B (local)",
          "contextWindow": 128000,
          "maxTokens": 32000,
          "input": ["text"],
          "reasoning": false,
          "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 }
        }
      ]
    }
  }
}
```

还支持：覆盖内置 provider、`modelOverrides` 细粒度改单模型参数、`thinkingLevelMap` 自定义思考级别映射、`compat` 兼容性开关（处理各家 Completions API 的方言，如 `max_tokens` vs `max_completion_tokens`）。云平台（Bedrock / Vertex / Azure）通过各自环境变量配凭证。更复杂的（私有协议、OAuth）走 Extension 的 provider 注册 API。

> 💡 **社区经验：小模型 + 极简 harness 是绝配**
> Pi 的固定上下文开销 <1000 token，这让 7B 级本地模型也有像样的发挥空间——重型 harness 上万 token 的系统提示会直接压垮它们。隐私敏感场景（内网代码）+ Ollama + Pi 是社区验证过的组合。

## 6.5 工具开关与重试

```bash
pi --tools read,grep,find,ls      # 白名单（只读模式）
pi --exclude-tools bash           # 黑名单
pi --no-builtin-tools             # 只留扩展工具
pi --no-tools                     # 纯对话
```

网络抖动由 `retry` 配置兜底（指数退避，默认 3 次）；provider 层还有 `retry.provider.timeoutMs` 等细粒度项。`PI_OFFLINE=1` 禁用所有启动期网络操作（版本检查、包更新）。

### samplingParams 透传与 Constrained Sampling（0.82–0.84 新增）

**samplingParams**（0.84.0）：`models.json` 里可以为任何 OpenAI 兼容端点透传任意采样参数（temperature、top_p、top_k、frequency_penalty 等），无需等官方适配。vLLM 额外支持 `thinking_token_budget`。

**Constrained tool sampling**（0.82.0）：工具可以声明结构化输出约束，Pi 会按模型能力自动路由：

```typescript
// 方式一：严格 JSON Schema（prefer = 能用就用，require = 必须）
constrainedSampling: { jsonSchema: { schema: mySchema, mode: "prefer" } }

// 方式二：OpenAI 语法约束（Lark 或 regex grammar）
constrainedSampling: { grammar: { type: "lark", grammar: "...", mode: "require" } }
```

模型能力标记：`supportsGrammarTools`、`supportsStrictTools`、`supportsStrictMode`。能力不足的模型会自动降级为普通工具调用，不会报错。

### Bash 工具环境变量（0.82.0 新增）

内置和工厂创建的 bash 工具执行命令时，自动注入以下环境变量：

| 变量 | 说明 |
|------|------|
| `PI_SESSION_ID` | 当前会话 ID |
| `PI_SESSION_FILE` | 会话 JSONL 文件路径 |
| `PI_PROVIDER` | 当前 provider |
| `PI_MODEL` | 当前模型 ID |
| `PI_REASONING_LEVEL` | 当前推理级别 |

这让 bash 脚本能感知自己运行在哪个 Agent 会话里，适合做日志标注、会话内工具链联动。

> **小结**
> 配置体系两层（全局/项目）+ 三个文件（settings / auth / models）。多模型切换与自定义 provider 是 Pi 相对封闭产品的最大自由度，善用"贵模型思考、便宜模型执行"的分工。

---

