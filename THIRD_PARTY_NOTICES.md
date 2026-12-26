# Third-Party Notices

本文件记录当前集合实际收录的外部内容。自编内容适用本仓库的 [`LICENSE`](LICENSE)。
引入其他来源时，应增加来源记录并保存许可证或其他必要授权说明。

## tt-a1i/archify

本仓库于 2026-12-24 审阅并收录来自 `main` 提交
[`bca5338f3ebe355b2c99fa9d6012dd661fe83450`](https://github.com/tt-a1i/archify/commit/bca5338f3ebe355b2c99fa9d6012dd661fe83450)
的 Archify 3.4.0 主 Skill。按上游运行包的范围收录 CLI、渲染器、schema、示例及其依赖。
仅登记 `archify`，同仓库的独立 Skill `archify-pr` 未收录。

本地改编 `SKILL.md`、补充 Codex 调用策略和用例，增加代码与需求并读的取证方式，
将说明页改为按需生成。运行文件和配套参考资料保留上游内容。

当前上游软件采用 Apache License 2.0，保留历史 MIT 授权及原始署名。
随运行包保留字体、图标和其他第三方组件的原始许可及声明。
[Apache-2.0 许可证](THIRD_PARTY_LICENSES/tt-a1i-archify-LICENSE) ·
[历史 MIT 许可证](THIRD_PARTY_LICENSES/tt-a1i-archify-LICENSE-MIT) ·
[上游 NOTICE](skills/planning/archify/NOTICE) ·
[上游第三方声明](skills/planning/archify/THIRD_PARTY_NOTICES.md)

## GoogleChrome/modern-web-guidance

本仓库于 2026-12-04 依据 `main` 的提交 `9eb7c2884b645e85d6da1731fcaa96f5146f01a6`
适配了通用 Web 开发 Skill。中文入口保留指南检索、Baseline 兼容判断和旧写法扫描，
将 CLI 固定到 npm 发行版 `1.0.3`，并添加 Codex 自动调用策略和本地调用用例。[上游 Skill](https://github.com/GoogleChrome/modern-web-guidance/blob/9eb7c2884b645e85d6da1731fcaa96f5146f01a6/skills/modern-web-guidance/SKILL.md)

上游软件采用 Apache License 2.0。指南正文由 npm 包按需提供，上游将 `guides/` 下的文档和指南标注为 CC BY 4.0。[软件许可证副本](THIRD_PARTY_LICENSES/googlechrome-modern-web-guidance-LICENSE) · [上游许可说明](https://github.com/GoogleChrome/modern-web-guidance/blob/9eb7c2884b645e85d6da1731fcaa96f5146f01a6/README.md#license)

## mattpocock/skills

当前集合中的 25 个外部 Skill 选自 [`mattpocock/skills`](https://github.com/mattpocock/skills)。
2026-12-26 审阅并采纳已收录技能及其配套文件在 `main` 的提交
[`688f28b1fffc493a91d0d92f4a41ec1a8a853194`](https://github.com/mattpocock/skills/commit/688f28b1fffc493a91d0d92f4a41ec1a8a853194)。
对应路径和精确原始字节哈希见 [`config/skills.json`](config/skills.json)。原项目由 Matt Pocock
于 2026 年以 MIT License 发布。

本地修改范围：

- 技能描述、正文和配套 Markdown 以中文为主，保留英文触发词和行为锚点；
- 增加中文 `agents/openai.yaml` 元数据、默认提示及与上游调用方式对应的隐式调用策略；
- 保留固定模板、代码、命令、标签和链接目标，从审阅过的英文 UTF-8/LF 原始文件生成翻译契约；
- 增加安装、验证、来源检查、调用用例和中文维护文档；
- 初次引入使用本机快照；2026-10-06 改为明确的 GitHub 提交基线，合入词汇表改名、分轮追问、
  可分享逻辑原型、架构扫描范围、脱敏和显式技能加载等上游变化；
- `writing-great-skills` 改名为 `writing-for-agents`，扩展至所有智能体文档并允许隐式调用；
  移除上游已删除的 `resolving-merge-conflicts`；
- 新增 `implement-spec`、`retro`、`pr`、`wait-what`。`pr` 保留上游对 Humanlayer / Dex Horthy
  的 `show-me` 写作方法署名与链接，见 [CREDITS.md](skills/workflow/pr/CREDITS.md)；
- `ask-matt` 按实际收录技能重组路由，包含新增四项和本地工作流，未推荐尚未收录的
  `wizard`、`to-questionnaire`；`wait-what` 按对话语言重述，中文使用简明中文，英文保留
  ASD-STE100 Simplified Technical English。这两项是本地行为适配，
  `translation_contract` 为 `false`，不伪造忠实翻译契约；
- `to-tickets` 由用户选择场景拆分或细粒度垂直切片；未明确选择时先询问并等待，
  选择仅在本次规划内沿用，允许主动切换。场景模式增加继续拆分的依据与停止条件；
  两种模式共用局部预重构并入工单、广域重构扩展—收缩、验收与验证映射、风险及回归
  覆盖和集成验证归属，保留现有执行技能的测试门禁。这是本地行为适配，
  `translation_contract` 为 `false`，移除其翻译契约，保留可追溯的上游来源和审阅基线；
- 2026-10-15 合入 11 个技能入口及 setup 的 3 个配套文件更新，包括工单引用读取、
  阻塞边与父子关系分离、测试接缝覆盖取舍、调研标签与分支规则、tracker 命令和标签创建。
  `ask-matt` 的路由说明同步指向本地 `to-tickets` 双模式；后者允许建立子议题关联，
  同时保留父议题其他内容与状态。未引入上游分发流程、维护政策或未收录技能。
- 2026-11-21 合入 7 个技能入口和 3 个配套文件更新：子代理使用全新上下文窗口，
  `implement-spec` 为每张工单和审查修复启动新的实施代理；setup 增加远端可访问性检查、
  旧版领域文档迁移提示，并修复 GitHub 目标仓库检查、评论后关闭、PR 正文读取、
  原生阻塞关系及 GitLab MR 列表和地图子项查询。保留已有本地适配与调用策略，
  未引入实验技能 `chief-of-staff`、`software-factory` 或上游分发与维护流程。
- 2026-12-08 合入 13 个技能入口及 5 个配套文件的更新，包括未提交改动审查、工单关联规格与父议题标题、
  GitHub 子议题查询、限界上下文布局和教学模板清理。`implement` 保留先审查、获授权后提交的本地顺序，
  因此其 `translation_contract` 改为 `false`。PR 操作及 ADR 清理遵循用户授权和仓库规则。
- 2026-12-26 更新 10 个入口的来源基线，调整 9 个中文入口和 4 个配套文件。`ask-matt` 已列出三条入口支线，
  保留原有路由。`implement` 扩大审查范围，覆盖本次会话的相关提交和未提交改动，继续先审查、获授权后提交。
  其余更新包括模拟行为漂移、访谈事实核查、决策工单依赖、跟踪器模板、术语限定与教学引用。

完整许可证见 [`THIRD_PARTY_LICENSES/mattpocock-skills-LICENSE`](THIRD_PARTY_LICENSES/mattpocock-skills-LICENSE)。
历史采纳记录见 [10 月 6 日调查](docs/research/mattpocock-skills-upstream-2026-10-06.md)，
[10 月 15 日调查](docs/research/mattpocock-skills-upstream-2026-10-15.md)，
[11 月 21 日同步](docs/research/mattpocock-skills-upstream-2026-11-21.md)和
[12 月 8 日同步](docs/research/mattpocock-skills-upstream-2026-12-08.md)。
本次比较及采纳记录见 [12 月 26 日同步](docs/research/mattpocock-skills-upstream-2026-12-26.md)。
