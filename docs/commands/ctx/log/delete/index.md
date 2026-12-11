---
sidebar_position: 4
description: Delete one or more logs.
---

# ctx log delete

Delete one or more logs.

## Delete (`d`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more log identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Deletes one or more logs from the project context and prints the identifier of each deleted log.

## When to use it

Use `ctx log delete` when one or more logs should no longer be part of the project's context.

This is a log management operation for removing existing logs when they are no longer needed or were recorded incorrectly.

## How it works

The command accepts one or more log identifiers. An identifier that appears more than once is processed once.

Every identifier is checked before anything is deleted. If any identifier does not refer to an existing log, CTX deletes nothing and reports the missing identifiers.

When every selected log exists, CTX deletes them and prints each identifier on its own line.

:::info
The command returns `410` when any log does not exist. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Delete a log

```bash
ctx log delete l3
```

Deletes log `l3` and prints its identifier.

### Delete several logs

```bash
ctx log delete l3 l4
```

Deletes logs `l3` and `l4`, printing each identifier.

### Delete a batch containing a missing log

```bash
ctx log delete l3 l99
```

Reports an error and deletes neither log when `l99` does not exist.
