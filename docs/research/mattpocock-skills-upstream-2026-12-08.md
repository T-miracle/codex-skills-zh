# mattpocock/skills 2026-12-08 上游同步

本次从 `abeeaf95660ba9e8b7c753eb38f441ca707a8823` 更新到 `main` 的 `9169c92c5e536f285f006f878095963b4afc675e`。GitHub 比较显示上游领先 39 个提交，涉及 13 个已收录入口和 5 个配套文件。`teach` 只更新配套模板，因此共涉及 14 个已收录技能。[固定提交对比](https://github.com/mattpocock/skills/compare/abeeaf95660ba9e8b7c753eb38f441ca707a8823...9169c92c5e536f285f006f878095963b4afc675e)

| 技能 | 采纳内容 |
| --- | --- |
| `code-review` | 对照固定点审查已提交、已暂存、未暂存和未跟踪的改动。只有 Git 差异和未跟踪列表都为空时才结束空审查。 |
| `implement`、`ask-matt` | 单张工单实施一并读取关联规格。`implement` 保留先审查再提交的本地顺序，提交以用户授权为准。 |
| `to-tickets` | 已有父议题时记录标题和跟踪器引用，沿用场景与垂直切片两种拆单模式。 |
| `implement-spec` | 委派调试等动手工作，在授权范围内更新已有草稿 PR 的正文、审查报告和状态。 |
| `domain-modeling` | 明确限界上下文，在词条定义里加粗其他术语，并说明如何用新 ADR 记录替代决策。按仓库保留规则和授权处理旧 ADR。 |
| `setup-matt-pocock-skills` | 用限界上下文判断是否采用 `GLOSSARY-MAP.md`，在 GitLab 配置中提示由 `pr` 写 MR 说明，精简完成消息。GitHub 前沿查询改用子议题 API，模板补充 PowerShell 参数引号说明。 |
| `grilling`、`handoff` | 移除后台调查期间继续提问的指令。交接写明生成时间，提示复核可能过时的状态。 |
| `improve-codebase-architecture`、`prototype`、`wayfinder`、`retro` | 在追问开始时加载领域建模技能，把原型要求交给对应参考文件，明确复盘使用的引导文件写作指南。 |
| `teach` | 删除无引用的 `GLOSSARY-FORMAT.md`，同步清理学习记录模板、术语检查项和翻译契约。 |

来源清单记录固定提交的原始 SHA-256。忠实翻译的条目继续使用从英文原件生成的翻译契约。`implement` 的审查与提交顺序属于本地行为适配，清单标注 `translation_contract: false`。这次沿用现有技能清单范围，`perfect-docs` 等实验技能留待单独评估。

## 验证

- 仓库验证、32 个本地技能链接、14 个受影响技能的 frontmatter 及 `git diff --check` 均通过。
- 来源检查确认 25 个已登记上游入口的哈希全部匹配。
- 临时 Git 仓库验证了已提交、已暂存、未暂存和未跟踪的改动均可纳入审查，也验证了分叉固定点、只有未跟踪文件和忽略文件的处理。
- GitHub 子议题查询沿用上游验证过的表达式，本地检查了 PowerShell 对路径参数的解析。[上游测试说明](https://github.com/mattpocock/skills/pull/1508)
