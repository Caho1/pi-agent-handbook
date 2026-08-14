# 附录 B 资料索引与延伸阅读

## B.1 本手册的两卷参考伴侣

- 《Pi Coding Agent 开发指导手册》（基于 v0.84.1 源码）：CLI / 设置 / 扩展 / 包 / 模式的**穷尽式** API 与配置表；
- 《Pi Agent 开发指导手册》（基于 pi-agent-core v0.80.0 源码）：Harness / Session / 钩子 / 压缩的**穷尽式**类型与函数参考。

本手册给出章节指针处，均指向上述两卷。

## B.2 官方资源

- 官网与文档：pi.dev（含 packages 画廊）
- 源码：github.com/earendil-works/pi（原 badlogic/pi-mono）
- 官方技能集：github.com/badlogic/pi-skills（兼容 Claude Code / Codex CLI）
- CLI 工具集（MCP 替代思路范本）：github.com/badlogic/agent-tools
- 随包分发的 `README.md` / `docs/` / `examples/`——Pi 的系统提示会指引模型自读

## B.3 一手社区来源（本手册经验章节的出处）

- Mario Zechner,《What I learned building an opinionated and minimal coding agent》（mariozechner.at，2025-11）——设计宣言：极简提示、YOLO、"六不"、Terminal-Bench 验证、子代理观
- Armin Ronacher,《Pi: The Minimal Agent Within OpenClaw》（lucumr.pocoo.org，2026-01）——自我扩展工作流、/answer //todos //review //files 扩展、会话树侧任务
- Pragmatic Engineer Podcast,《Building Pi, and what makes self-modifying software so fascinating》（2026-04）——Pi 起源、自动化偏见、代码质量观察
- Daniel Koller,《Why pi Is My New Coding Agent Pick》——多模型日常、pi-amplike/handoff、session-query
- DeepakNess,《Setting Up and Using the Pi Coding Agent》——装包清单、便宜模型实战
- Ricardo Ruiz,《How I Turned Pi Into a Multi-Agent Coding Assistant》——安全三层扩展、多代理编排
- byteiota / explainx / silenceper 等的架构分析；知乎多篇 Pi/OpenClaw 拆解（compaction 细节、harness effect）
- Dwsy/pi-extensions-skill——扩展开发渐进教程（24 模式 / 15 反模式）

## B.4 生态项目

- **OpenClaw**：SDK 模式嵌入 Pi 的旗舰案例
- **oh-my-pi (omp)**：电池全含分叉（LSP / DAP / 哈希编辑 / 内置子代理）
- **mcporter**（steipete）：MCP → CLI 桥
- 常用包：pi-web-access、pi-amplike、pi-mcp-adapter、pi-subagents、pi-interactive-shell、pi-share-hf、pi-doom（对，就是 DOOM）

---

