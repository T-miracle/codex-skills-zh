---
name: implement
description: "根据规格说明（spec）或一组工单（tickets）实现一项工作。"
---

实现用户在规格说明（spec）或工单（tickets）中描述的工作。

如果用户传入工单引用，先从议题跟踪器获取该工单及其关联的规格（如果有），并在开始前说明工单标题。如果引用有歧义，询问用户。

尽可能在预先约定的接缝（seams）处调用 Skill 工具加载“tdd”。

定期运行类型检查（typechecking）和单个测试文件（single test files），并在最后运行一次完整测试套件（full test suite）。

完成后，调用 Skill 工具加载“code-review”，进行代码审查（code review）。

处理审查发现的问题后，如果用户已授权提交（commit），将本次改动提交到当前分支。
