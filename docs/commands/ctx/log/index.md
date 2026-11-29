---
sidebar_position: 7
description: Manage project logs.
---

# ctx log

Manage project logs.

## Log (`l`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| tag | no | Log tag. Captured from the first argument when two arguments are provided. Defaults to `NOTE` when one argument is provided. |
| note | yes | Note describing the log. Captured from the only argument when one argument is provided, or from the second argument when two are provided. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --session | -S | | Session reference identifier. |
| --task | -T | | Task reference identifier. |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

### Subcommands

- [add, a](./add/) - Add a new log.
- [list, ls](./list/) - List recent logs.
- [update, u](./update/) - Update an existing log.
- [delete, d](./delete/) - Delete a log.
- [query, q](./query/) - Search logs using filters and sorting.

## What it does

The `log` command manages project logs.

When used without a subcommand, it adds a new log using the positional arguments and options.

A log records a small piece of information about the work, such as an observation, an idea, an issue, or an attempt. A log can optionally be associated with a session or task.

## When to use it

Use `ctx log` when you want to record a small event, observation, issue, idea, or attempt during project work.

Use the log subcommands when you need to list, update, delete, or search existing logs.

For a quicker entry, use [`ctx note`](../note/), [`ctx attempt`](../attempt/), [`ctx issue`](../issue/), or [`ctx idea`](../idea/). Each one records a log with the matching tag and takes the note as an argument.

## How it works

Without a subcommand, the command behaves as the log creation operation.

The positional arguments determine whether a tag is also supplied:

- With one argument, the argument is the note and the tag defaults to `NOTE`.
- With two arguments, the first argument is the tag and the second is the note.
- With no arguments, the command reports an error because the note is required.

The tag must be one of `NOTE`, `IDEA`, `ISSUE`, or `ATTEMPT`.

Quote the note when it contains spaces.

A log can optionally be associated with a session or task using `--session` or `--task`.

The timestamp of a new log is set when the log is created.

The command returns control to the same log management operations available through its subcommands.

## Examples

### Add a log

```bash
ctx log "Stripe timeout occurs after 10 seconds."
```

Adds a log using the default `NOTE` tag.

### Add an issue log

```bash
ctx log ISSUE "Payment API returns an invalid response."
```

Adds an issue log with the specified note.

### Add a log for the current session

```bash
ctx log "Started testing payment retries." --session
```

Adds the log and associates it with the active session.

### Add a log for a specific task

```bash
ctx log ATTEMPT "Testing exponential backoff." --task=T14
```

Adds the log and associates it with task `T14`.

### Show the available log commands

```bash
ctx log --help
```

Displays the available log operations and log creation arguments.
