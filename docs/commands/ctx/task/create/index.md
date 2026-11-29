---
sidebar_position: 1
description: Create a new project task.
---

# ctx task create

Create a new project task.

## Create (`c`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| task | yes | Task name. |
| parent-id | no | Parent task identifier. If not provided, the task is created at the root level. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --description | -d | | Description for this task. |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Creates a new project task and returns its generated identifier.

A task is created with the `PENDING` status and no subtasks. When a parent task is provided, the new task is created as a subtask of that task.

## When to use it

Use `ctx task create` when you want to record a new piece of work in the project context.

Create the task at the root level when it represents an independent piece of work. Provide a parent task when the new task belongs under an existing task.

If you want to create the task and start it in one step, use [`ctx task add`](../add/) instead. It accepts the same arguments and options, but only works when no task is in progress.

## How it works

The task name is required and is provided as the first argument. Quote the name when it contains spaces.

The optional parent identifier is provided as the second argument. When it is present, CTX verifies that the parent task exists before creating the new task.

The description is optional and can be provided directly with `--description=<description>` or entered interactively with `--description`.

A task can be nested up to three subtask levels. Creating a task below the maximum supported depth is rejected.

The task receives a generated identifier using the `T` prefix. See [Identifier](../../../../internals/identifier/) for more information about identifier generation.

Every newly created task starts with `PENDING` status and an empty list of subtasks.

## Examples

### Create a root task

```bash
ctx task create "Implement payment retry"
```

Creates a new task at the root level.

### Create a task with a description

```bash
ctx task create "Implement payment retry" --description="Add retry handling for failed payment requests."
```

Creates a root task with the specified description.

### Create a subtask

```bash
ctx task create "Define service layer for business logic" T2
```

Creates the new task as a subtask of `T2`.

### Enter the description interactively

```bash
ctx task create "Implement payment retry" --description
```

Prompts for the task description before creating the task.
