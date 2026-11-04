---
name: task-init
description: "给当前工作区初始化 task_todo.md 与 task_log.md 任务管理文档"
disable-model-invocation: true
---

在当前工作区初始化任务管理工作流所需的两个文件。这两个文件分别由
`~/dotAgent/tool/todo.pl` 与 `~/dotAgent/tool/tlog.pl` 解析，标题格式不可随意改动。

## 前置检查

1. 如果当前目录还没有 `CLAUDE.md`，先按 `/init` 的流程分析项目并生成一个；
   若无法自动完成，提示用户先运行 `/init`，再继续本命令。
2. 检查 `task_todo.md` 与 `task_log.md` 是否已存在：
   - 两个都不存在：按下面的模板创建。
   - 已存在任一文件：**不要覆盖**。列出已存在的文件，询问用户是否只补建缺失的
     那个文件。

## task_todo.md 模板

创建 `task_todo.md`，写入以下内容：

```markdown
# 原始需求管理

每个需求写一个二级标题，格式为 `## TODO:yyyy-mm-dd/n 一句话概括标题`。
`n` 为从 1 开始的自然序数，建议每天重置，标识当天的第几个需求。
需求完成后的 `### DONE: <task-id>` 行由 `todo.pl` 更新命令追加。
`---` 只是普通 Markdown 水平线，不用于分隔需求；需求只按 `## TODO` 切分。

## TODO:yyyy-mm-dd/1 第一个需求(请修改)

需求详细描述(请修改)。
```

## task_log.md 模板

创建 `task_log.md`，写入以下内容：

```markdown
# Agent 协作工作日志

格式：每个二级标题为一条工作日志，由当前时间生成 task id
`TASK:yyyymmdd-HHMMSS`。

- 标题下可用三级标题组织内容，如：任务概述、完成内容、关键设计、测试验证
- 没有关联需求时，`> TODO:` 行可写“即时需求”
- `COMMIT` 行由 git hook 自动追加，不要手工填写

## TASK:yyyymmdd-HHMMSS
-----------------------

> TODO:引用的需求ID
```

## 验证

创建完成后可运行以下命令确认文件可被解析（空列表属正常）：

```bash
perl ~/dotAgent/tool/todo.pl list
perl ~/dotAgent/tool/tlog.pl list
```

最后向用户报告创建或跳过了哪些文件。
