---
sidebar_position: 3
description: Update one or more existing project decisions.
---

# ctx decision update

Update one or more existing project decisions.

## Update (`u`)

### Arguments

| argument | required | description |
| --- | --- | --- |
| id | yes | One or more decision identifiers. |

### Options

| options | shorthand | required | description |
| --- | --- | --- | --- |
| --topic | | | Decision topic. |
| --reasoning | | | Decision reasoning. Prompts for a value when none is provided. |
| --timestamp | | | Decision timestamp as an ISO-8601 instant. |
| --reference | | | Enable reference updates. |
| --session | -S | | Session reference identifier. Requires `--reference`. |
| --task | -T | | Task reference identifier. Requires `--reference`. |
| --help | -h | | Show this help message and exit. |
| --version | -V | | Print version information and exit. |

## What it does

Updates one or more existing decisions and prints the identifier of each updated decision.

You can change the decision topic, reasoning, and timestamp, and you can change or remove its session or task reference.

## When to use it

Use `ctx decision update` when an existing decision needs to be corrected, clarified, or adjusted after it has been recorded, or when the same correction applies to several decisions.

It changes existing context rather than recording a new decision.

## How it works

The command accepts one or more decision identifiers. Every identifier and field value is validated before any decision is saved.

Only the options you provide are applied. Fields that are not provided remain unchanged. `ctx decision update` always sets `lastModifiedAt` to the current time.

`--topic` is limited to **150 characters**. `--reasoning` is limited to **500 characters** and can be entered interactively by supplying the option without a value. `--timestamp` accepts an ISO-8601 instant such as `2026-08-30T16:23:36Z`.

Reference changes happen only when `--reference` is provided:

- `--reference --task=t5` sets an explicit task reference.
- `--reference --task` sets a reference to the active task.
- `--reference --session=s2` sets an explicit session reference.
- `--reference --session` sets a reference to the active session.
- `--reference` alone removes the existing reference.

`--session` and `--task` are mutually exclusive, and an explicit identifier must identify an existing record. Supplying `--session` or `--task` without `--reference` is rejected. Omitting `--reference` leaves the existing reference unchanged.

Tags are not changed by this command. Use [ctx decision tags](../tags/) to add or remove them.

If any identifier does not exist or any proposed reference is invalid, CTX changes nothing and reports every error grouped by decision identifier.

:::info
The command returns `520` when one or more proposed updates fail validation. See [Exit Codes](../../../../exit-codes/) for the full list.
:::

## Examples

### Update the decision topic

```bash
ctx decision update d1 --topic="Use PostgreSQL for the application database"
```

Updates the topic of decision `d1`.

### Update the decision reasoning

```bash
ctx decision update d1 --reasoning="PostgreSQL provides the relational integrity and transaction support required by the application."
```

Updates the reasoning of decision `d1`.

### Correct the decision timestamp

```bash
ctx decision update d1 --timestamp=2026-08-30T16:23:36Z
```

Sets the timestamp of decision `d1`.

### Enter the reasoning interactively

```bash
ctx decision update d1 --reasoning
```

Prompts for the new reasoning before updating the decision.

### Update multiple fields

```bash
ctx decision update d1 --topic="Use PostgreSQL for the application database" --reasoning="Fits the application's relational and transaction requirements."
```

Updates both the topic and reasoning of decision `d1`.

### Reference a decision to a task

```bash
ctx decision update d1 --reference --task=t5
```

Associates decision `d1` with task `t5`.

### Reference a decision to the active session

```bash
ctx decision update d1 --reference --session
```

Associates decision `d1` with the active session.

### Remove the decision reference

```bash
ctx decision update d1 --reference
```

Removes the existing session or task reference from decision `d1`.

### Update several decisions

```bash
ctx decision update d1 d2 --topic="Use PostgreSQL for the application database"
```

Applies the same topic to decisions `d1` and `d2`. Both decisions are validated before either is saved.

### Use the `u` alias

```bash
ctx decision u d1 --reasoning="Updated after reviewing the database requirements."
```

Updates decision `d1` using the command alias.
