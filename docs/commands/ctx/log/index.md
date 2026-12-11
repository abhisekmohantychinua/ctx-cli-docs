---
sidebar_position: 7
description: Manage project logs.
---

# ctx log

Manage project logs.

## Log (`l`)

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

### Subcommands

- [add, a](./add/) - Add a new log.
- [list, ls](./list/) - List recent logs.
- [update, u](./update/) - Update one or more existing logs.
- [delete, d](./delete/) - Delete a log.
- [query, q](./query/) - Search logs using filters and sorting.

## What it does

The `log` command manages project logs.

Use its subcommands to add, list, update, delete, and search logs.

A log records a small piece of information about the work, such as an observation, an idea, an issue, or an attempt. A log can optionally be associated with a session or task.

## When to use it

Use `ctx log` when you need to manage logs that record small events, observations, issues, ideas, or attempts during project work.

Use [`ctx log add`](./add/) to record a new log. Use the other subcommands when you need to list, modify, remove, or search existing logs.

For a quicker entry, use [`ctx note`](../note/), [`ctx attempt`](../attempt/), [`ctx issue`](../issue/), or [`ctx idea`](../idea/). Each one records a log with the matching tag and takes the note as an argument.

## How it works

The `log` command acts as a container for log-related operations.

It does not add a log on its own. A subcommand must be provided to add, list, update, delete, or query logs.

## Examples

### View available log commands

```bash
ctx log --help
```

Displays the available log operations.

### Add a log

```bash
ctx log add "Stripe timeout occurs after 10 seconds."
```

Adds a log using the default `NOTE` tag.

### Add an issue log

```bash
ctx log add ISSUE "Payment API returns an invalid response."
```

Adds an issue log with the specified note.

### Search logs

```bash
ctx log query -x equals:ISSUE
```

Runs the log query operation.
