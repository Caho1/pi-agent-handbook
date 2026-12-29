# 《Pi Agent 开发指导手册》（合订优化版）

![Pi Agent 开发指导手册 Banner](images/cover-banner.png)

本中文手册由 [企鹅AI指南](https://qieai.net/about)（GitHub [Caho1](https://github.com/Caho1)）编写。

> 基于 `@earendil-works/pi-coding-agent` v0.84.1 与 `@earendil-works/pi-agent-core` v0.84.1
> 覆盖：CLI 使用 → 定制扩展 → 程序化集成 → 用 pi-agent-core 构建你自己的 Agent
> 面向：初次接触 Pi-mono 生态的开发者，以及需要把本手册喂给 Agent 作为工作上下文的团队
> 本版新增：0.81–0.84 全部更新内容，含 v4 Session、Fullscreen TUI、Provider Extension 等；末尾附「0.80 → 0.84 迁移指南」

---

## 前言：为什么需要这本手册

有人会问：Pi 是开源的，直接把 Git 仓库丢给一个 Coding Agent，让它自己去源码里找答案，不就行了吗？

这样做**不是不可以，而是不够好**。原因有三：

**第一，注意力发散。** `earendil-works/pi` 是一个 monorepo，包含 `pi-ai`、`pi-agent-core`、`pi-tui`、`pi-coding-agent` 等多个包，外加测试、示例、文档、构建脚本，总量数十万行。Agent 的上下文窗口是有限的，注意力也是有限的——当它面对一整个仓库时，会花费大量 token 在"找路"上：读错目录、读到过时的测试夹具、把内部实现细节当成公共 API。最终关键细节反而被淹没。这正是 Pi 作者 Mario Zechner 反复强调的观点：**模型倾向于只读文件的片段而不是完整文件，因此常常漏掉完成任务所需的关键上下文**。丢一个仓库给它，等于主动放大这个弱点。

**第二，源码只有"是什么"，没有"为什么"和"怎么用才对"。** 源码能告诉 Agent `steer()` 的函数签名，但不会告诉它：steering 消息会在当前工具执行完后插入并**跳过剩余排队的工具调用**——这个行为差异直接决定了你该用 `steer` 还是 `followUp`。源码更不会告诉它社区两个月里踩过的坑：比如工具结果在 compaction 序列化时会被截断、比如项目级扩展在信任确认前不会加载。这些经验散落在博客、播客、Discord 和 issue 里，本手册替你收拢了。

**第三，稳定的引用锚点。** 一份结构化手册允许 Agent（和人）通过章节号精确定位："查 16.4 节的队列语义"远比"去仓库里 grep 一下"可靠、省 token。这也是 Pi 自己推崇的 **progressive disclosure（渐进式披露）**思想：不要把所有信息一次性塞进上下文，而是给一份可按需展开的索引。

因此，本手册的定位是：**一份经过消化、带有社区经验、可被人和 Agent 共同使用的 Pi 开发指南**。它由两份基于官方源码整理的客观文档合并重构而来，并补充了以下一手社区来源的主观经验（详见附录 B）：

- Mario Zechner（Pi 作者）的设计宣言《What I learned building an opinionated and minimal coding agent》
- Armin Ronacher（Flask 作者、Pi 重度用户）的《Pi: The Minimal Agent Within OpenClaw》
- Pragmatic Engineer 播客对二人的访谈要点
- Daniel Koller、DeepakNess 等用户的工作流实录，以及中文社区对 Pi 架构的拆解分析

> **文档约定**
> - 代码示例使用 TypeScript / Bash；`pi>` 表示交互模式提示符
> - 「💡 社区经验」框：来自真实用户的主观实践，不是官方规范
> - 「⚠️ 踩坑提示」框：容易出错的地方
> - 本手册聚焦"理解与正确使用"；穷尽式 API 表格请配合两份原始参考文档（《Pi Coding Agent 开发指导手册》《Pi Agent 开发指导手册》）使用，本手册在相应章节给出了指针

---

## 如何使用本手册

### 如果你是人类读者

按顺序读第一、二部分（约一小时），跑通你的第一个会话；之后按需跳读。第三部分之后的内容都是"用到再看"的。

### 如果你要把本手册喂给 Agent

推荐做法不是整本粘贴，而是：

1. 把本手册放进项目（如 `docs/pi-handbook.md`）；
2. 在 `AGENTS.md` 里写一行索引，例如：
   ```markdown
   Pi 开发问题先查 docs/pi-handbook.md 的目录，按章节号定位后只读所需小节。
   ```
3. 让 Agent 按需 `read` 对应章节。这正是 Pi 的 Skill 机制所鼓励的用法——你甚至可以把本手册包装成一个 SKILL.md（见第 7 章）。

### 任务导航表

| 你想做什么 | 直接看 |
|---|---|
| 安装并跑通第一次对话 | 第 3 章 |
| 搞懂 steer / follow-up / 会话树 | 第 4 章 |
| 写好 AGENTS.md、控制上下文 | 第 5 章、第 20 章 |
| 换模型 / 接入自定义或本地模型 | 第 6 章 |
| 写一个 Skill 或 Prompt Template | 第 7、8 章 |
| 写一个 Extension（自定义工具/命令/拦截器） | 第 9 章 |
| 打包分享给团队 | 第 10 章 |
| 在 CI / 脚本 / 其他语言里调用 Pi | 第 11 章 |
| 把 Pi 嵌进自己的 Node 应用 | 第 12 章 |
| 用 pi-agent-core 从零构建自己的 Agent | 第 13–19 章 |
| 安全、沙箱、容器化 | 第 21 章 |
| 排错、反模式 | 第 22 章 |
| 完整实战项目（Bot / CI / 路由 / 企业接入） | 第 23 章 |
| 写一个生产级 Extension | 第 24 章 |
| Docker / CI/CD / 成本 / 多租户 / 升级回滚 | 第 25 章 |
| 故障复盘 / 性能调优 / 会话 forensics | 第 26 章 |
| 速查命令 / 快捷键 / 配置 | 附录 A |

---

## 目录

**第一部分 认识 Pi**
- 第 1 章 Pi 生态全景：四个包与一条调用链
- 第 2 章 设计哲学：极简、YOLO 与"六不"

**第二部分 上手 pi CLI**
- 第 3 章 安装、认证与第一次对话
- 第 4 章 日常操作：工具、消息队列、会话树
- 第 5 章 上下文工程：AGENTS.md 与 Compaction 实战

**第三部分 定制 Pi**
- 第 6 章 设置与模型：settings.json、models.json、多模型工作流
- 第 7 章 Skills：教模型"怎么做"
- 第 8 章 Prompt Templates：可复用的提示
- 第 9 章 Extensions：给 Pi 长出新器官
- 第 10 章 Themes 与 Pi Packages：打包与分享

**第四部分 无界面运行与集成**
- 第 11 章 print / JSON / RPC：脚本化与跨语言集成
- 第 12 章 SDK 模式：把 Pi 嵌进你的应用

**第五部分 用 pi-agent-core 构建自己的 Agent**
- 第 13 章 底座速览：pi-ai 模型抽象层
- 第 14 章 最小 Agent 与事件流
- 第 15 章 核心类型系统
- 第 16 章 AgentHarness 编排层
- 第 17 章 持久化与执行环境：Session 与 ExecutionEnv
- 第 18 章 高级机制：Compaction、钩子与错误处理
- 第 19 章 实战：从零搭一个带持久化与 Skills 的 Agent

**第六部分 经验与参考**
- 第 20 章 社区最佳实践汇编
- 第 21 章 安全与隔离
- 第 22 章 常见坑、反模式与故障排查

**第七部分 实战进阶**
- 第 23 章 实战项目食谱
- 第 24 章 Extension 开发实战
- 第 25 章 生产部署与运维
- 第 26 章 调试实战与故障复盘

- 附录 A 速查手册
- 附录 B 资料索引与延伸阅读
- 附录 C 0.80 → 0.84 迁移指南（Breaking Changes）

---


# 目录


---

*基于 `@earendil-works/pi-coding-agent` v0.84.1 与 `@earendil-works/pi-agent-core` v0.84.1*
