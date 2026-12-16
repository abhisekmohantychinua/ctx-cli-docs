---
sidebar_position: 3
description: Update one or more existing sessions.
---

# ctx session update

Update one or more existing sessions.

## Update (`u`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more session identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --started-at | | | Replacement start time as an ISO-8601 instant. |
| --ended-at | | | Replacement end time as an ISO-8601 instant, or `null` to make the session active. |
| --notes | | | Session notes. |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Updates one or more existing sessions and prints the identifier of each updated session.

You can change the start time, end time, and notes. The session status follows the end time.

## When to use it

Use `ctx session update` to correct session timing or notes, to make an ended session active again, or to apply the same change to several sessions.

This command is intended for adjusting existing session records rather than as part of the normal session workflow.

## How it works

The command accepts one or more session identifiers. Every identifier and field value is validated before any session is saved.

Only the options you provide are applied. Fields that are not provided remain unchanged. `ctx session update` always sets `lastModifiedAt` to the current time.

`--started-at` and `--ended-at` accept ISO-8601 instants such as `2026-08-29T16:13:16Z`. `--ended-at=null` clears the end time and marks the session `ACTIVE`. Any non-null end time marks the session `INACTIVE`. `--notes` is limited to **300 characters**.

After applying the options, CTX validates each proposed session:

- `startedAt` is required.
- An `ACTIVE` session must have no `endedAt`.
- An `INACTIVE` session must have an `endedAt`.
- `endedAt` cannot precede `startedAt`.

The project may have only one active session. If the update would leave more than one session active, CTX rejects the whole batch.

If any identifier does not exist or any proposed session is invalid, CTX changes nothing and reports every error grouped by session identifier.

:::info
The command returns `220` when one or more proposed updates fail validation and `202` when the update would leave multiple sessions active. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Update session notes

```bash
ctx session update s4 --notes="Working on payment retry tests."
```

Updates the notes of session `s4`.

### Correct the session start time

```bash
ctx session update s4 --started-at=2026-08-29T16:13:16Z
```

Sets the start time of session `s4`.

### Make an ended session active again

```bash
ctx session update s4 --ended-at=null
```

Clears the end time and marks session `s4` as `ACTIVE`.

### Update several sessions

```bash
ctx session update s2 s4 --notes="Reviewed payment retry handling."
```

Applies the same notes to sessions `s2` and `s4`. Both sessions are validated before either is saved.

### Update without changing fields

```bash
ctx session update s4
```

Validates session `s4` and prints its identifier without changing its other fields.
