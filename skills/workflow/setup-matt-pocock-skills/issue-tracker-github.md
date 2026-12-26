# 问题跟踪器：GitHub

此仓库的议题和规格（specs）都以 GitHub issue 的形式存在。所有操作都使用 `gh` CLI。

## 约定（Conventions）

- **创建问题（Create an issue）**：`gh issue create --title "..." --body "..."`。多行正文使用 heredoc。
- **读取问题（Read an issue）**：`gh issue view <number> --json number,title,body,labels,comments`。
- **列出问题（List issues）**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，并使用适当的 `--label` 和 `--state` 筛选器。
- **将问题设为父问题的子问题（Make an issue a sub-issue of a parent）**：`gh issue create --parent <parent> ...`，或在创建后使用 `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94+）。旧版 `gh` 使用 `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（数据库 ID，参见下方的**阻塞（Blocking）**）。不支持子问题时，在子项正文顶部写入 `Part of #<parent>`。
- **阻塞（Blocking）**：使用 GitHub 的**原生问题依赖（native issue dependencies）**：这是规范且在 UI 中可见的表示。使用 `gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>`（`gh` 2.94+）添加一条边。旧版 `gh` 使用 `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`；其中 `<blocker-db-id>` 是阻塞项的数字**数据库 ID（database id）**（通过 `gh api repos/<owner>/<repo>/issues/<n> --jq .id` 获取，_不是_ `#number` 或 `node_id`）。如果依赖功能不可用，则回退到子项正文顶部的 `Blocked by: #<n>, #<n>` 行。所有阻塞项关闭后，工单即解除阻塞。
- **统计开放阻塞项（Count open blockers）**：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（只计仍开放的阻塞项；0 表示可以开始）。`gh issue view <n> --json blockedBy` 也会列出已关闭的阻塞项，因此需要筛选：`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`。
- **评论问题（Comment on an issue）**：`gh issue comment <number> --body "..."`
- **应用／移除标签（Apply / remove labels）**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **关闭（Close）**：先用 `gh issue comment <number> --body "..."` 发布说明，再运行 `gh issue close <number>`。对已关闭的问题使用 `gh issue close --comment` 会丢弃评论，但仍以退出码 0 结束。

从 `git remote -v` 推断仓库：在克隆目录内运行时，`gh` 会自动完成这一步。

只向用户自己的仓库创建问题。除非用户拥有 `mattpocock/skills`（这些技能的来源仓库），否则不要向其创建问题。在 fork 中，`gh` 可能默认指向上游父仓库，因此每次会话首次执行 `gh issue create` 前，先用 `gh repo view --json nameWithOwner` 检查目标；如果不是用户的仓库，就向用户确认。

## 将拉取请求作为分流入口

**将 PR 作为请求入口：no。** _（如果此仓库把外部 PR 视为功能请求，请设置为 `yes`；`/triage` 会读取此标志。）_

设置为 `yes` 后，PR 使用与 issue 相同的标签和状态，并采用对应的 `gh pr` 命令：

- **读取 PR（Read a PR）**：先运行 `gh pr view <number>`，再运行 `gh pr view <number> --comments`（非 TTY 环境中，`--comments` 只打印评论，不打印正文），并用 `gh pr diff <number>` 获取差异。
- **列出待分流的外部 PR（List external PRs for triage）**：`gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **评论／加标签／关闭（Comment / label / close）**：`gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

GitHub 的 issue 与 PR 共用同一编号空间，因此单独的 `#42` 可能是其中任一种：先用 `gh pr view 42` 解析，失败时再尝试 `gh issue view 42`。

## 当技能要求“发布到问题跟踪器”时

创建一个 GitHub issue。

## 当技能要求“获取相关工单”时

按上方**读取问题（Read an issue）**的操作获取。

## 寻路操作（Wayfinding operations）

供 `/wayfinder` 使用。**地图（map）**是一个 issue，**子项（child）** issue 则作为工单。

- **地图（Map）**：带有 `wayfinder:map` 标签的单个 issue，正文包含 Notes / Decisions-so-far / Fog。使用 `gh issue create --label wayfinder:map`。
- **子工单（Child ticket）**：以 GitHub 子问题形式关联到地图的 issue（参见**将问题设为父问题的子问题（Make an issue a sub-issue of a parent）**）。如果未启用子问题，就把子项加入地图正文的任务列表，并在子项正文顶部写入 `Part of #<map>`。标签为 `wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）。认领后，将工单分配给负责推进的开发者。
- **阻塞（Blocking）**：参见约定中的**阻塞（Blocking）**。
- **前沿查询（Frontier query）**：按地图顺序列出仍开放、无人认领且没有开放阻塞项的子问题，取第一个。`gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。在 PowerShell 中执行时，用单引号包住整段 API 路径，让花括号原样传给命令。如果不支持子问题，就从地图的任务列表读取子项，并排除已有受理人或 `Blocked by` 行中存在开放 issue 的条目。
- **认领（Claim）**：`gh issue edit <n> --add-assignee @me`：这是会话中的第一次写操作。
- **解决（Resolve）**时先运行 `gh issue comment <n> --body "<answer>"`，再运行 `gh issue close <n>`，随后在地图的 `## Decisions so far` 标题下添加上下文指针（摘要和链接）。
