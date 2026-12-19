---
name: task-archive
description: "将当前 task_todo.md 与 task_log.md 归档到子目录，并重建空文件"
argument-hint: "<归档子目录，如 tag/xxx 或 merged/xxx>"
disable-model-invocation: true
---

将当前工作区的任务管理文件移入指定子目录，并在根目录重建同名文件；新文件开头
保留旧文件的摘要与路径引用，便于后续回溯。

## 任务系统版本

第一版是单线开发，前一个阶段开发完的任务文档归档到子目录后，在当前目录（一般是
仓库根目录）重建 task_todo.md 与 task_log.md ，直接包含前一个阶段的任务摘要与
链接。

第二版本是多分支并行开发。每个分支（阶段）的任务文档仍当档到相应的子目录，但是
在公共父目录再建一个 task_index.md 文档专门记录各阶段任务接要。当前目录重建的
任务文档，只记上一阶段任务文档的链接，不重复记上一阶段的摘要。

若无上下文明确提示，就按是否存在 `task_index.md` 来识别任务文档系统版本。

## 参数

归档子目录从 `$ARGUMENTS`（或 `$1`）获取，必须是当前工作区下的相对路径，
如 `tag/xxx`、`merged/xxx`。不要使用绝对路径，也不要包含 `..`。

如果参数为空，先询问用户要归档到哪个子目录；得到答复前不要执行后续步骤。

## 前置检查

1. 当前目录必须同时存在 `task_todo.md` 与 `task_log.md`。缺失任一文件则停止，
   报告缺失情况，不要只归档其中一个。
2. 目标子目录可以不存在，用 `mkdir -p` 创建。
3. 如果目标子目录中已存在同名文件，停止并报告冲突，**不要覆盖**已有归档。

## 归档文件

```bash
mkdir -p "$1"
mv task_todo.md "$1/task_todo.md"
mv task_log.md  "$1/task_log.md"
```

若文件已被 git 跟踪，`mv` 后 git 会自动识别为改名。不要自动提交，除非用户要求。

## 提取摘要

只读取归档后的文件，生成简短摘要：

```bash
perl ~/dotAgent/tool/todo.pl -p "$1" list
perl ~/dotAgent/tool/tlog.pl -p "$1" list
```

摘要应包含：
- `task_todo.md`：需求总数、已完成/未完成数量、未完成需求 ID；
- `task_log.md`：任务总数、时间范围、最后一条任务 ID（有 COMMIT 可一并提及）。
- 对各个文件内容的概述，不超过 100 行

第一版任务系统的摘要记在重建的任务文档中，第二版任务系统的摘要记在专门的
`task_index.md` 文档中。

## 重建 task_todo.md

头部内容示例：

```markdown
# Agent 原始需求管理

上一阶段的需求与任务日志：

- 原始需求 [task_todo.md 链接]
- 任务日志 [task_log.md 链接]
- 归档摘要 [task_index.md 链接]

## TODO:yyyy-mm-dd/1 开始新需求(请修改)

需求详细描述(请修改)。
```

注：如果是第一版单线开发任务的简单仓库，上阶段摘要直接起个二级标题写在重建的
`task_todo.md` 文档中。

## 重建 task_log.md

头部内容示例：

```markdown
# Agent 协作工作日志

格式：每个二级标题为一条工作日志，由当前时间生成 task id
`TASK:yyyymmdd-HHMMSS`。

- 标题下可用三级标题组织内容，如：任务概述、完成内容、关键设计、测试验证
- 没有关联需求时，`> TODO:` 行可写“即时需求”
- `COMMIT` 行由 git hook 自动追加，不要手工填写

上一阶段的需求与任务日志：

- 原始需求 [task_todo.md 链接]
- 任务日志 [task_log.md 链接]
- 归档摘要 [task_index.md 链接]

## TASK:yyyymmdd-HHMMSS
-----------------------

> TODO:引用的需求ID
```

注：任务摘要只需写在 `task_todo.md` 中，不必重复在 `task_log.md` 中。

如果当前仓库已有历史归档任务，可参考原有格式要求。

用 `date +%F` 获取归档日期。最后向用户报告归档目录、移动的文件和摘要。
