---
sidebar_position: 4
description: Delete one or more inactive sessions.
---

# ctx session delete

Delete one or more inactive sessions.

## Delete (`d`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more session identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Deletes one or more inactive sessions and prints the identifier of each deleted session.

## When to use it

Use `ctx session delete` when one or more sessions are no longer needed and should be removed from the project context.

This is a session management operation intended for special cases rather than the normal session workflow.

## How it works

The command accepts one or more session identifiers. An identifier that appears more than once is processed once.

Every identifier is checked before anything is deleted. If any identifier does not refer to an existing session, CTX deletes nothing and reports the missing identifiers.

Every selected session must be inactive. If any selected session is active, CTX deletes nothing. End the active session before deleting it.

When every selected session exists and is inactive, CTX deletes them and prints each identifier on its own line.

:::info
The command returns `210` when any session does not exist and `230` when any selected session is active. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Delete an inactive session

```bash
ctx session delete s4
```

Deletes session `s4` and prints its identifier.

### Delete several inactive sessions

```bash
ctx session delete s4 s5
```

Deletes sessions `s4` and `s5`, printing each identifier.

### Try to delete the active session

```bash
ctx session delete s5
```

Reports an error when the specified session is currently active.

### Delete a batch containing an active session

```bash
ctx session delete s4 s5
```

Reports an error and deletes neither `s4` nor `s5` when `s5` is active.
