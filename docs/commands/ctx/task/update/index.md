---
sidebar_position: 9
description: Update one or more existing tasks.
---

# ctx task update

Update one or more existing tasks.

## Update (`u`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more task identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --task | | | Task name. Prompts for a value when none is provided. |
| --description | | | Task description. Prompts for a value when none is provided. |
| --created-at | | | Task creation time as an ISO-8601 instant, or `null` to clear it. |
| --completed-at | | | Task completion time as an ISO-8601 instant, or `null` to clear it. |
| --status | | | Task status (`PENDING`, `IN_PROGRESS`, `BLOCKED`, `COMPLETED`; case-insensitive). |
| --block-reason | | | Task block reason, or `null` to clear it. |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Updates one or more existing tasks and prints the identifier of each updated task.

You can change the task name, description, creation time, completion time, status, and block reason.

## When to use it

Use `ctx task update` when an existing task needs to be corrected after it has been created, or when the same correction applies to several tasks.

For normal lifecycle changes, prefer `ctx task start`, `ctx task block`, and `ctx task done`. They apply the lifecycle timestamps that each state requires.

## How it works

The command accepts one or more task identifiers. Every identifier and field value is validated before any task is saved.

Only the options you provide are applied. Fields that are not provided remain unchanged. `ctx task update` always sets `lastModifiedAt` to the current time.

`--task` and `--description` can be provided directly or entered interactively by supplying the option without a value. `--task` is limited to **150 characters**, and `--description` and `--block-reason` are limited to **300 characters**. `--created-at` and `--completed-at` accept ISO-8601 instants, and `null` clears the timestamp. `--block-reason=null` clears the block reason.

`--started-at` and `--blocked-at` are not available. Those timestamps are managed by the task lifecycle commands.

`--status` is case-insensitive, so values such as `pending` or `in_progress` are accepted. Status values are stored in uppercase.

After applying the options, CTX validates each proposed task against its status:

- `PENDING` requires `startedAt`, `blockedAt`, `completedAt`, and `blockReason` to be null.
- `IN_PROGRESS` requires `startedAt` and keeps `blockedAt`, `completedAt`, and `blockReason` null.
- `BLOCKED` requires `blockedAt` and a non-blank `blockReason`, and keeps `completedAt` null.
- `COMPLETED` requires `startedAt` and `completedAt`, and keeps `blockedAt` and `blockReason` null.

Because `startedAt` and `blockedAt` cannot be set directly, changing a pending task to `IN_PROGRESS` or `BLOCKED` normally requires `ctx task start` or `ctx task block`.

If any identifier does not exist or any proposed task is invalid, CTX changes nothing and reports every error grouped by task identifier.

:::info
The command returns `320` when one or more proposed updates fail validation. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Update the task name

```bash
ctx task update t7 --task="Define authentication strategy"
```

Updates the name of task `t7`.

### Update the task description

```bash
ctx task update t7 --description="Document the authentication approach."
```

Updates the description of task `t7`.

### Correct the completion time

```bash
ctx task update t7 --completed-at=2026-08-30T10:29:06Z
```

Sets the completion time of task `t7`.

### Clear the completion time

```bash
ctx task update t7 --completed-at=null
```

Clears the completion time of task `t7`.

### Change the task status

```bash
ctx task update t7 --status=IN_PROGRESS
```

Changes the status of task `t7` to `IN_PROGRESS`. The update succeeds only when the task already has a start time.

### Update multiple fields

```bash
ctx task update t7 --task="Implement authentication" --description="Add login and token handling." --status=COMPLETED --completed-at=2026-08-30T10:29:06Z
```

Updates the name, description, status, and completion time together.

### Update several tasks

```bash
ctx task update t7 t8 --description="Reviewed during the authentication cleanup."
```

Applies the same description to tasks `t7` and `t8`. Both tasks are validated before either is saved.

### Enter a value interactively

```bash
ctx task update t7 --task
```

Prompts for the new task name before updating the task.

### Update without changing fields

```bash
ctx task update t7
```

Validates task `t7` and prints its identifier without changing its other fields.
