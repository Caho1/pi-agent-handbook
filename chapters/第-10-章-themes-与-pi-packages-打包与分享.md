# 第 10 章 Themes 与 Pi Packages：打包与分享

## 10.1 Themes 速览

主题是 JSON 文件，定义 TUI 全部颜色与样式（支持 hex / 256 色 / 命名色）。内置 dark / light，`/theme` 切换，放 `~/.pi/agent/themes/` 或 `.pi/themes/`，改动支持热重载。让 Pi 自己给你生成一个主题是最常见的"第一次自我修改"练习。

## 10.2 Pi Packages：定制的分发单位

一个 Pi Package 就是一个 npm 或 git 包，通过 `package.json` 的 `pi` 字段声明携带的资源：

```json
{
  "name": "my-pi-pack",
  "version": "1.0.0",
  "pi": {
    "extensions": ["./extensions"],
    "skills": ["./skills"],
    "prompts": ["./prompts"],
    "themes": ["./themes"]
  }
}
```

安装与管理：

```bash
pi install npm:@foo/pi-tools          # 从 npm
pi install git:github.com/badlogic/pi-doom   # 从 git
pi list / pi update / pi remove       # 管理
pi -e npm:@foo/pi-tools               # 临时加载不安装
npx skills add <repo>                 # 兼容 skills 生态的添加方式
```

项目级安装写进 `.pi/settings.json` 的 `packages: []`，团队 clone 后信任即得到一致环境。包还支持过滤语法（只装某个包里的部分资源）与画廊元数据（pi.dev/packages 收录）。

> 💡 **社区经验：一份经过检验的装包清单**
> 新手常见错误是装一堆包再慢慢卸。社区（DeepakNess 等）沉淀的"少而精"清单：
> - **pi-skills**（官方技能集，兼容 Claude Code/Codex）；
> - **pi-web-access**（搜索/抓取/YouTube 字幕/GitHub 浏览，开箱用 Exa 免 key）；
> - **pi-amplike**（`/handoff` 上下文交接 + 会话检索，见 5.4）；
> - 有 MCP 硬需求再上 **pi-mcp-adapter** 或 mcporter。
> 原则："The simpler the setup, the better"——每个扩展都是启动时间、上下文与心智负担。

> ⚠️ **踩坑提示：包 = 任意代码**
> Pi Package 以你的完整系统权限运行：扩展执行任意代码，Skill 能指示模型执行任意操作。**装第三方包之前读源码**，这在 Pi 社区不是客套话而是基本操守（官方 README 原文警告）。团队环境建议锁定包版本并走内部审计。

> **小结**
> Packages 让"你的 Pi"变成"你们的 Pi"：把团队的规范（Skills）、门禁（Extensions）、话术（Prompts）打成一个包，新人 `pi install` 即达标。这是 Pi 在团队场景的正确打开方式。

---

