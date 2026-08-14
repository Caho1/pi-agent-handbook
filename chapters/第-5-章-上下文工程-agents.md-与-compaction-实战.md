# 第 5 章 上下文工程：AGENTS.md 与 Compaction 实战

Pi 官网把自己的核心卖点归结为一句话："Pi's minimal system prompt and extensibility let you do **actual context engineering**." 这一章讲清楚你手里有哪些上下文控制杆。

## 5.1 上下文由什么组成

一次请求进入模型的内容 =

```
系统提示（默认 <1000 token，可被 SYSTEM.md 替换）
  + AGENTS.md 链（全局 → 父目录 → 项目，依次拼接）
  + APPEND_SYSTEM.md（追加段）
  + Skills 的一行式索引（渐进披露，见第 7 章）
  + 会话历史（受 compaction 影响）
  + 你当前的消息与附件
```

每一段你都能看到、能改、能删——这就是"actual context engineering"的含义。

## 5.2 写好 AGENTS.md：五条社区共识

AGENTS.md 是**每次请求都要付费的常驻上下文**，写法直接影响效果与成本：

1. **简洁且结构化**——它不是 wiki，是给模型的作业须知。超过一两百行就该拆成 Skill 按需加载；
2. **聚焦稳定信息**——技术栈、目录结构、编码规范；易变信息（当前任务）放 PLAN.md/TODO.md；
3. **给可执行命令**——模型最需要的是"怎么验证自己做对了"：

   ```markdown
   ## 常用命令
   - 构建：`npm run build`
   - 全量检查（改完必跑）：`npm run check`
   - 单测某文件：`npx vitest run <path>`
   ```

4. **说明目录结构**——一张小地图省掉大量探索性 `ls`/`find`；
5. **规范要具体**——"用 uv 不用 pip"、"提交信息用 Conventional Commits"，比"写干净的代码"有用一百倍。

`SYSTEM.md`（`.pi/SYSTEM.md`）可整体**替换**默认系统提示，`APPEND_SYSTEM.md` 只做**追加**。除非你非常清楚在做什么，优先用 AGENTS.md + APPEND：默认提示虽短但久经验证。

> 💡 **社区经验：文件就是最好的状态**
> Mario 的口头禅是"用文件，不要隐藏状态"。计划写 `PLAN.md`（含目标 / 方案 / 当前步骤），任务写 `TODO.md`（checkbox），让 Agent 读写它们。好处：可见、可编辑、可 git 版本化、可跨会话复用——这直接替代了别家的 plan mode 和内置 todo。Armin 的 pip→uv 案例是另一个层次的组合拳：写一个 Skill 告诉模型"用 uv"，再写一个 Extension 拦截漏网的 `pip` 调用强制改写——**提示引导 + 机制兜底**。

## 5.3 Compaction：原理与配置

长会话终会逼近上下文窗口。Pi 的自动压缩（compaction）在逼近阈值时把较老的对话总结成摘要，保留最近对话原文：

- 触发：估算 token 超过 `contextWindow - reserveTokens` 时；
- 切分：`findCutPoint` 在消息序列里找一个保留最近 `keepRecentTokens` 的切点（尽量不切断 turn，必要时 split turn）；
- 执行：老消息序列化 → 让模型生成结构化摘要（含文件追踪）→ 写入 `compaction` 条目；
- 之后的请求 = 摘要 + 切点后的原始消息。

`settings.json` 配置（全局或项目级）：

```json
{
  "compaction": {
    "enabled": true,
    "reserveTokens": 16384,
    "keepRecentTokens": 20000
  }
}
```

`/compact` 可手动触发，支持自定义指令（比如"重点保留 API 设计决策"）。压缩行为可被扩展完全接管（`session_before_compact` 钩子）：话题感知压缩、代码感知摘要、换个便宜模型做总结，都有人做过。

> 💡 **社区经验：token 都耗在工具输出上**
> 中文社区对 Pi compaction 源码的拆解指出一个实战细节：序列化待总结消息时，**工具结果会被截断到固定长度**——因为经验上 token 大头不是"对话"，而是 `read`/`bash` 的输出。这也解释了两条日常纪律：① 让模型用 `grep`/`head` 精准读取而不是整文件狂读；② 大输出命令考虑 `!!` 或重定向到文件再让模型选择性读取。
> 另一个被反复验证的观点（Mario 本人 + 多位用户）：**质量最高的方案永远是开新会话而不是压缩**。压缩是有损的，摘要一旦漏掉关键决策，后续全歪。

## 5.4 会话切换的艺术：handoff 模式

社区在"新会话 vs 压缩"之间发展出了成熟的第三条路——**上下文交接（handoff）**：

1. 感觉上下文接近饱和（状态栏盯着 token 占用）；
2. 让当前 Agent 产出一份交接文档："总结当前任务状态、已做决策、剩余步骤，写入 HANDOFF.md"；
3. 开新会话，第一句话：`Read HANDOFF.md and continue.`

Daniel Koller 用 pi-amplike 包的 `/handoff` 命令把这套流程一键化，并搭配 `session-query`（在**不污染当前上下文**的前提下检索历史会话）。这本质上是 Mario "先收集上下文产出 artifact，再开干净会话"建议的日常化版本。

### AGENTS.override.md（0.84.0 新增）

新增 `AGENTS.override.md`：**按目录覆盖**上下文文件。放在某个目录下的 `AGENTS.override.md` 会替代同目录的 `AGENTS.md` 或 `CLAUDE.md`，但不影响其他目录的上下文继承。

典型场景：monorepo 里某个子项目需要完全不同的指令集（比如前端子目录用不同的代码风格），不必在全局 AGENTS.md 里写条件判断，直接在该子目录放一个 override 文件。

### defaultTools 设置（⚠️ Unreleased）

`settings.json` 新增 `defaultTools` 字段，可配置初始内置工具选择（全局或按项目）。适合想关掉默认 `bash` 工具或只保留 `read`/`edit` 的极简场景。

## 5.5 上下文纪律清单

日常自查（融合 Mario、Armin 与多位用户的实践）：

- 开工前：任务够大就先做**探索会话**产出 artifact，再开实施会话；
- 进行中：盯状态栏 token；跑偏立刻 steer，别让错误路径的输出淤积；大而无当的工具输出用 `!!` 或文件中转；
- 收尾时：复杂任务完成后**主动开新会话**，别把下一个任务叠进疲惫的上下文；
- 长期看：把重复解释的东西沉淀为 AGENTS.md（常驻）或 Skill（按需），把重复输入的提示沉淀为 Prompt Template。

> **小结**
> 上下文控制杆一共五根：系统提示（SYSTEM/APPEND）、AGENTS.md 链、Skills 渐进披露、compaction 配置、以及最重要的——你自己的会话切换纪律。Pi 只是把杆都露出来了，怎么扳是你的事。

---

