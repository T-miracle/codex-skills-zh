---
name: modern-web-guidance
description: "实现或审查 HTML、CSS、浏览器端 JavaScript 的布局、交互、无障碍或性能时，检索现代 Web 开发指南（modern web development）。也用于判断浏览器兼容性，或扫描既有前端项目中的旧写法。"
---

# 现代 Web 开发指南

本技能是 Modern Web Guidance 的中文适配。命令固定使用同一版本的 CLI 和指南，需要 Node.js 22+ 和 npm。首次运行时 npm 会下载该版本。Windows 使用 `npx.cmd`，macOS 和 Linux 使用 `npx`。[上游 Skill](https://github.com/GoogleChrome/modern-web-guidance/blob/9eb7c2884b645e85d6da1731fcaa96f5146f01a6/skills/modern-web-guidance/SKILL.md)

## 为具体需求查指南

在选择实现方式前，从目标项目目录运行 `search`。每次用 2–5 个英文词描述一种用户可见的行为或 Web 能力，例如将“手机上仍要读得清表格”写成 `responsive data table`。一个需求涉及多种能力时分别搜索。

```powershell
npx.cmd -y modern-web-guidance@1.0.3 search "responsive data table"
```

根据结果的 `description` 选择指南，用同一版本 CLI 的 `retrieve <id>` 读取全文。上例对应 `retrieve responsive-table`。命中较弱时，用具体的组件名或平台术语改写查询一次。仍无匹配时可用 `list` 查看目录，再按项目已有实践继续。若 CLI 把较长的指南写入临时文件，读取它返回的路径。

按项目指定的浏览器版本或 Baseline 年份判断可用性。项目未指定时，以 **Baseline Widely available** 为默认目标，对覆盖不足的 API 采用指南中的渐进增强或降级方案。把示例适配到项目已有组件，按需求核对交互、无障碍和兼容行为。

## 盘点旧写法

当用户要求盘点项目或目录中的旧 Web 写法，或整体迁移到现代 Web API 时，用同一 CLI 执行 `legacy-scan <path> --json`。扫描覆盖有静态规则的部分指南。结合每项的 `keepWhen`、`dropWhen` 和代码上下文复核，区分待迁移实现与有意保留的兼容分支。请求是盘点时报告确认的发现。用户要求改造时，再按命中 ID 读取指南、修改代码并复扫改动文件。
