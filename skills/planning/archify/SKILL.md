---
name: archify
description: "把项目源码、需求文档或 Mermaid 转成可交互的功能架构图、流程图、时序图或数据流图（interactive architecture diagram / workflow diagram）。适用于梳理业务模块、依赖、分支和上下游关系，或者明确要求架构诊断和交互式说明页的任务。"
---

# Archify

> 本文件由本仓库基于 tt-a1i 的 Archify 3.4.0 改编，适用 [Apache-2.0](LICENSE)。

使用 Archify 将项目的职责、关系和行为画成可在浏览器中打开的独立 HTML。
保留可编辑的 JSON 源稿。图上写清连线的动作或数据、关键判断条件和结果，
细节放在节点或连线的 `detail` 中。

<a id="choose-the-artifact"></a>

## 选择交付物

- 功能模块与依赖选 `architecture`，业务步骤与分支选 `workflow`。按问题选择其他原生图，见下方类型表。
- 用户要求生成说明页（Explainer）时，按[说明页写法](references/explainer-authoring.md)走
  `finalize explainer`。本地默认按需生成说明页。
- 用户要求分析仓库耦合、循环依赖或重构热点时，按[代码分析入口](modules/code-analysis/docs/USAGE.md#agent-entry-and-investigation)
  使用 `code-analysis prepare`。它面向工作树，包含未提交内容的分析结果应标明范围。
- 用户要求分步演示时参考 [Story](references/story-authoring.md)。跨图下钻、搜索、聚焦、
  上下游追踪和分享方式见 [Viewer](references/viewer-runtime.md)。

## 根据代码和需求取证

先读用户指定的需求、仓库说明和业务入口，再沿实际调用查看校验条件、读写和失败分支。
需求描述业务意图，源码和配置支撑当前实现。两者有差异时，用节点说明、标签或
`cards` 标出「已实现」「规划中」和「待确认」，给出对应需求章节或源码位置供复核。
当前工作树、未提交材料与已验证 Git 提交证据分别标注。

当图需要精确引用已提交的代码，按[仓库取证](references/repository-authoring.md)运行
`draft <type> --repo-root <checkout> --brief "<question>"`。用 `--scope`、
`--entry` 或 `--terms` 限制查找范围。阅读私有的 `EVIDENCE.md`，按需补查实际代码。
遇到索引不支持的文件（例如 `.ps1`），直接阅读文件并记录出处。
紧凑图对节点使用 `sources`、对连线使用 `citations`，然后运行
`build --session <latest-file> --patch patch.json`。完整 JSON 可用
`finalize --repo-root <checkout>` 校验已提交的来源。未提交代码和仓库外的需求文档
可在描述里记录出处，根据实际可访问范围标注，避免把它们写成已校验的 Git 引用。
分享 HTML 前核对内容和链接的可见范围，内部仓库引用按需使用 `link_mode: "local-only"`。

<a id="native-diagram-authoring"></a>

## 编写和验证原生图

运行脚本时使用本 Skill 目录内 `bin/archify.mjs` 的绝对路径。当前工作目录决定
输入和输出的相对路径。需要 Node.js 18+，浏览器检查需要 Chrome、Chromium 或 Edge。
本仓库已包含运行文件，可用 `node "<skill-dir>/bin/archify.mjs" doctor` 检查环境。

1. 用 `guide --draft <type>` 查看与图类型匹配的示例及 schema，再读
   [编写约定](references/authoring-defaults.md)中的对应章节。Mermaid 输入应保留节点、
   连线和分支含义，并按对应 Archify schema 编写 JSON。
2. 先用自动布局和稳定的节点 ID。中文界面使用 `meta.locale: "zh-CN"`。
   用户提供坐标或布线时沿用指定几何。
   缺少方向、触发条件或错误分支的证据时，把缺口留在图的说明中。
3. 按用户指定位置保存 `candidate.json` 和 HTML。未指定时，可在工作目录的
   `.archify/<type>-<slug>-<timestamp>/` 放源稿和产物。
   `meta.output` 也按工作目录解析。运行完整校验和交付：

   ```powershell
   node "<skill-dir>/bin/archify.mjs" finalize <type> "<candidate.json>" "<output.html>" --quality showcase --json
   ```

   按用户需要选择 `showcase` 或 `standard`，命令的 `--quality` 应与
   `meta.quality_profile` 一致。仓库取证图附 `--repo-root "<checkout>"`。
   多张图的 `finalize` 按实际 HTML 输出目录串行运行。
4. 阅读 `finalize` 回执。失败时按[交付约定](references/delivery-contract.md)修复对应问题。
   用户提供冻结源稿时先按原始字节计算或使用给定 SHA-256，运行
   `finalize --candidate-sha256 <digest>`。需要修改时用独立副本。
   自动浏览器检查和人工读图分别报告。

<a id="type-router"></a>

## 类型表

| 类型 | 适用场景 | 示例 |
| --- | --- | --- |
| `architecture` | 功能模块、边界及依赖 | [Web 应用](examples/web-app-auto.architecture.json) |
| `workflow` | 审批、条件分支与失败出口 | [工具调用流程](examples/agent-tool-call.workflow.json) |
| `sequence` | 调用、返回和异步消息 | [缓存未命中](examples/cache-miss-request.sequence.json) |
| `dataflow` | 数据流转、加工和消费 | [产品分析](examples/product-analytics.dataflow.json) |
| `lifecycle` | 状态、重试和终态 | [部署状态](examples/deployment-release.lifecycle.json) |
| `erd` | 实体、键和基数 | [订单实体](examples/orders.erd.json) |
| `tree` | 模块、目录或功能层级 | [支付平台](examples/payment-platform.tree.json) |
| `class` | 类、接口及依赖 | [支付类型](examples/payments.class.json) |
| `timeline` | 事件时序 | [支付事件](examples/payment-incident.timeline.json) |
| `waterfall` | 链路耗时和并发 | [结算请求](examples/checkout-request.waterfall.json) |

<a id="output"></a>

## 交付

优先链接 HTML 和源稿，简述图的范围与有待确认的业务关系。README 需要插图时依需求
提供 HTML 链接或通过 `bin/export-svg.mjs` 导出 SVG。
有上游更新提示时，说明可用版本并遵循本仓库的来源复核流程。
