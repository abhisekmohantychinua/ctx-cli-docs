---
sidebar_position: 10
description: Delete one or more tasks while preserving their subtasks.
---

# ctx task delete

Delete one or more tasks while preserving their subtasks.

## Delete (`d`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more task identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Deletes one or more tasks and prints the identifier of each deleted task.

Subtasks of deleted tasks are preserved and become root tasks unless they are also deleted in the same command.

Surviving parent tasks no longer reference the deleted tasks.

## When to use it

Use `ctx task delete` when one or more tasks should no longer be part of the project's task context.

This is a task management operation intended for removing tasks in special cases rather than as part of the normal task workflow.

## How it works

The command accepts one or more task identifiers. An identifier that appears more than once is processed once.

Every identifier is checked before anything is deleted. If any identifier does not refer to an existing task, CTX deletes nothing and reports the missing identifiers.

When every selected task exists, CTX removes references to them from surviving parent tasks, deletes the tasks, and prints each identifier on its own line.

Subtasks are separate task records. Deleting a parent task therefore leaves its subtasks in place and moves them to the root level. A subtask is deleted only when it is included in the same command.

If a parent task and one of its subtasks are both selected, both are deleted.

:::info
The command returns `310` when any task does not exist. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Delete a task

```bash
ctx task delete t7
```

Deletes task `t7` and prints its identifier.

### Delete several tasks

```bash
ctx task delete t7 t8
```

Deletes tasks `t7` and `t8`, printing each identifier.

### Delete a task with subtasks

```bash
ctx task delete t4
```

Deletes task `t4` while preserving its subtasks by moving them to the root level.

### Delete a parent and a subtask together

```bash
ctx task delete t4 t7
```

Deletes both tasks when `t7` is a subtask of `t4`.

### Delete a batch containing a missing task

```bash
ctx task delete t7 t99
```

Reports an error and deletes neither task when `t99` does not exist.
