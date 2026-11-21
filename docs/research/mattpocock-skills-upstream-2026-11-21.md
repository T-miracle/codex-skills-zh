# mattpocock/skills：2026-11-21 上游同步

## 固定版本与范围

本次从已审阅基线 `49dd158d1076134a641b33efb035946536778336` 比较至查询时的 `main`：
`abeeaf95660ba9e8b7c753eb38f441ca707a8823`，提交时间为 2026-11-19 21:34:58（Asia/Shanghai）。
GitHub compare API 返回领先 14 个提交。已收录目录中共 7 个 `SKILL.md` 和 3 个配套文件变化；
其余 18 个入口没有变化。[固定版本差异](https://github.com/mattpocock/skills/compare/49dd158d1076134a641b33efb035946536778336...abeeaf95660ba9e8b7c753eb38f441ca707a8823)

## 已采纳内容

| 文件或技能 | 本次同步 |
| --- | --- |
| `code-review`、`grilling`、`improve-codebase-architecture`、`research`、`wayfinder` | 指定子代理使用全新的上下文窗口启动。 |
| `codebase-design/DESIGN-IT-TWICE.md` | 并行设计代理分别使用全新上下文窗口；入口本身未变。 |
| `implement-spec` | 所有子代理以全新上下文启动；每张工单使用新的实施代理，审查修复也交给一个新的实施代理。 |
| `setup-matt-pocock-skills` | 识别旧版 `CONTEXT.md` / `CONTEXT-MAP.md` 并提议迁移；选择托管 tracker 后，确认远端可访问再继续配置。 |
| `issue-tracker-github.md` | 将原生阻塞关系提升为通用约定，增加原生命令及开放阻塞项计数；关闭前单独评论；分别读取 PR 正文和评论；创建 issue 前检查目标仓库，避免 fork 默认写入上游。 |
| `issue-tracker-gitlab.md` | MR 列表改用 `-O json`；地图子项添加 `relates_to` 关联，以关联 API 查询子项并筛选开放工单。 |

以上各行对应的完整源补丁均见[固定版本差异](https://github.com/mattpocock/skills/compare/49dd158d1076134a641b33efb035946536778336...abeeaf95660ba9e8b7c753eb38f441ca707a8823)。
同步的是技能与模板内容，没有执行其中描述的远端配置、迁移、issue 或 PR 操作。

## 保留与排除

保留 `ask-matt` 的本地路由、`to-tickets` 的场景／垂直切片选择和验证规则、`wait-what` 的语言适配。
本次没有改变技能名称、分类、description 或隐式调用边界，原有 UI 元数据和正反调用用例继续适用。

未采纳实验目录的 `chief-of-staff` Wiki／流程更新及新技能 `software-factory`；它们尚未在本仓库清单中收录。
上游版本更新、changeset、贡献规则、issue 模板及 frontmatter CI 变化不作为本仓库分发或维护流程的替换。
[上游固定版本](https://github.com/mattpocock/skills/tree/abeeaf95660ba9e8b7c753eb38f441ca707a8823)

## 基线与验证

- 清单来源基线更新至上述固定提交，采纳日期为 2026-11-21。
- 7 个变化入口的 SHA-256 来自固定提交源码归档的原始 UTF-8/LF 字节；其余入口哈希不变。
- 对受影响的 8 个技能，从固定提交的英文源目录重新生成翻译契约；中文文件未用作源语言基线。
- 上游 MIT 许可证与本地保存版本一致（忽略换行形式）。
- `scripts/verify.ps1` 通过；来源检查确认 25 项未变化、0 项待更新、0 项错误；`git diff --check` 通过。
