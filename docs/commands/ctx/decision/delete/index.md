---
sidebar_position: 4
description: Delete one or more decisions.
---

# ctx decision delete

Delete one or more decisions.

## Delete (`d`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more decision identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Deletes one or more decisions from the project context and prints the identifier of each deleted decision.

## When to use it

Use `ctx decision delete` when one or more decisions should no longer be part of the project's context.

Use it to remove decisions that are no longer relevant or were recorded incorrectly.

## How it works

The command accepts one or more decision identifiers. An identifier that appears more than once is processed once.

Every identifier is checked before anything is deleted. If any identifier does not refer to an existing decision, CTX deletes nothing and reports the missing identifiers.

When every selected decision exists, CTX deletes them and prints each identifier on its own line.

:::info
The command returns `510` when any decision does not exist. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Delete a decision

```bash
ctx decision delete d1
```

Deletes decision `d1` and prints its identifier.

### Delete several decisions

```bash
ctx decision delete d1 d2
```

Deletes decisions `d1` and `d2`, printing each identifier.

### Delete a batch containing a missing decision

```bash
ctx decision delete d1 d99
```

Reports an error and deletes neither decision when `d99` does not exist.
