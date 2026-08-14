# 第 13 章 底座速览：pi-ai 模型抽象层

`pi-ai` 是整个技术栈的模型抽象层，统一 Anthropic / OpenAI / Google / xAI / Groq / Cerebras / OpenRouter 及任何 OpenAI 兼容端点。Mario 的一个关键洞察让它保持简单：**世界上其实只有四种 LLM API**——OpenAI Completions、OpenAI Responses、Anthropic Messages、Google Generative AI，其余都是这四种的方言。pi-ai 针对方言做兼容（比如 Mistral 用 `max_tokens` 而非 `max_completion_tokens`、各家 reasoning 字段名不同），并用跨全 provider 的测试套件守住行为。

## 13.1 getModel：唯一的模型入口

```typescript
import { getModel } from "@earendil-works/pi-ai";

const claude = getModel("anthropic", "claude-sonnet-4-20250514");
const gpt4o  = getModel("openai", "gpt-4o");
```

返回的 `Model<any>` 是不透明句柄，直接交给 Agent 即可。模型注册表由 OpenRouter 与 models.dev 数据生成（含成本与能力），注册表没有的模型（自托管、新发布）可手工构造：

```typescript
import type { Model } from "@earendil-works/pi-ai";

const ollamaModel: Model<"openai-completions"> = {
  id: "llama-3.1-8b",
  name: "Llama 3.1 8B (Ollama)",
  api: "openai-completions",
  provider: "ollama",
  baseUrl: "http://localhost:11434/v1",
  reasoning: false,
  input: ["text"],
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  contextWindow: 128000,
  maxTokens: 32000,
};
```

## 13.2 三个你会天天打交道的机制

**流式事件而非原始 SSE。** pi-ai 把各家流协议统一为事件序列（`text_delta`、工具调用增量、thinking 增量、error……），工具参数在流入过程中被**渐进解析**——这就是 TUI 能实时渲染"正在写入的 diff"的原因。中止（AbortSignal）贯穿整条管道，中止后还能拿到**部分结果**——Mario 特别点名这是多数统一 API 缺失的生产必需品。

**内容类型与双轨工具结果。** `TextContent` / `ImageContent` 贯穿 prompt、assistant 回复与 tool result；工具结果分 `content`（给 LLM）与 `details`（给 UI）两轨（第 9 章已见）。

**跨 provider 上下文交接。** 会话中途换模型时，pi-ai 尽力转换不可移植的部分：Anthropic 的 thinking trace 变成 `<thinking>` 标签文本给 OpenAI 读；provider 的签名 blob 在同 provider 重放。整个 Context 可 JSON 序列化/反序列化后由任意模型续写——这是 Pi 多模型工作流（6.3 节）的地基，也是自建 Agent 做"贵模型规划 + 便宜模型执行"的地基。

**Transport 与动态认证。** `streamOptions` 里可配 transport（sse / websocket）、超时、重试；浏览器场景用 `streamProxy` 走代理后端；`getApiKey` 支持**每次请求时解析**凭证，从而支持 OAuth token 过期自动刷新。

> ⚠️ **踩坑提示**
> token 与缓存统计是 best-effort：各家上报时机不一（有的流开始、有的流结束），请求中止时可能拿不到精确值，也没有可关联账单的请求 ID。做个人成本追踪够用，**做面向最终用户的计费不够**——这是 Mario 原话。

## 13.4 pi-ai 更新（0.81–0.84）

- **vLLM thinking_token_budget**（0.84.0）：vLLM 后端支持思考 token 预算控制；
- **supportsFinishReason 兼容标记**（0.82.1）：标记 provider 是否支持标准 finish_reason；
- **deferred provider request contracts**（0.83.0）：provider 请求契约支持延迟解析，减少启动期开销；
- **streamProxy() 修复**（0.84.0）：保留 session、transport、retry-delay 等选项的透传，之前会丢失；
- **新 provider**：Baseten（0.84.0）、Qwen Token Plan 系列（0.82–0.84.1）。

