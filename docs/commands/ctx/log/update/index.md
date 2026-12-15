---
sidebar_position: 3
description: Update one or more existing logs.
---

# ctx log update

Update one or more existing logs.

## Update (`u`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more log identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --note | | | Log notes. |
| --tag | | | Log tag (`NOTE`, `IDEA`, `ISSUE`, `ATTEMPT`; case-insensitive). |
| --timestamp | | | Log timestamp as an ISO-8601 instant. |
| --reference | | | Enable reference updates. |
| --session | -S | | Session reference identifier. Requires `--reference`. |
| --task | -T | | Task reference identifier. Requires `--reference`. |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Updates one or more existing logs and prints the identifier of each updated log.

You can change the log note, tag, and timestamp, and you can change or remove its session or task reference.

## When to use it

Use `ctx log update` when information recorded in an existing log needs to be corrected or changed, or when the same correction applies to several logs.

This is a log management operation for adjusting existing context rather than recording a new log.

## How it works

The command accepts one or more log identifiers. Every identifier and field value is validated before any log is saved.

Only the options you provide are applied. Fields that are not provided remain unchanged. `ctx log update` always sets `lastModifiedAt` to the current time.

`--note` is limited to **300 characters**. `--tag` accepts `NOTE`, `IDEA`, `ISSUE`, or `ATTEMPT`; tag values are case-insensitive and are stored in uppercase. `--timestamp` accepts an ISO-8601 instant such as `2026-08-30T16:20:53Z`.

Reference changes happen only when `--reference` is provided:

- `--reference --task=t14` sets an explicit task reference.
- `--reference --task` sets a reference to the active task.
- `--reference --session=s2` sets an explicit session reference.
- `--reference --session` sets a reference to the active session.
- `--reference` alone removes the existing reference.

`--session` and `--task` are mutually exclusive, and an explicit identifier must identify an existing record. Supplying `--session` or `--task` without `--reference` is rejected. Omitting `--reference` leaves the existing reference unchanged.

If any identifier does not exist or any proposed reference is invalid, CTX changes nothing and reports every error grouped by log identifier.

:::info
The command returns `420` when one or more proposed updates fail validation. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Update the log note

```bash
ctx log update l4 --note="Payment API timeout confirmed."
```

Updates the note of log `l4`.

### Update the log tag

```bash
ctx log update l4 --tag=ISSUE
```

Changes the tag of log `l4` to `ISSUE`.

### Correct the log timestamp

```bash
ctx log update l4 --timestamp=2026-08-30T16:20:53Z
```

Sets the timestamp of log `l4`.

### Update multiple fields

```bash
ctx log update l4 --tag=ATTEMPT --note="Retry strategy tested successfully."
```

Updates both the tag and note of log `l4`.

### Reference a log to a task

```bash
ctx log update l4 --reference --task=t14
```

Associates log `l4` with task `t14`.

### Reference a log to the active session

```bash
ctx log update l4 --reference --session
```

Associates log `l4` with the active session.

### Remove the log reference

```bash
ctx log update l4 --reference
```

Removes the existing session or task reference from log `l4`.

### Update several logs

```bash
ctx log update l3 l4 --tag=NOTE --reference --task=t14
```

Applies the same tag and task reference to logs `l3` and `l4`. Both logs are validated before either is saved.

### Update without changing fields

```bash
ctx log update l4
```

Validates log `l4` and prints its identifier without changing its other fields.
