---
sidebar_position: 2
description: Reference for the CTX data models behind sessions, tasks, logs, and decisions.
---

# Models

CTX stores project context as structured records. Each core concept has its own data model, which defines the information CTX stores and how that information is represented.

This section documents the structure of those records. It is intended for users who need to understand the data behind CTX's sessions, tasks, logs, and decisions rather than how to use these concepts in everyday work.

## Data Models

### [Session](./session/)

Understand the data stored for each session, including its identity, state, timing, and notes.

### [Task](./task/)

Understand the structure of tasks, including their status, hierarchy, descriptions, and lifecycle information.

### [Log](./log/)

Understand the fields stored in log records, including their timestamp, tag, message, and references.

### [Decision](./decision/)

Understand the structure of decision records, including their topic, reasoning, tags, and references.

## Schema Version

Every model record stores a `schemaVersion` field immediately after its `id`. Lightweight references, such as `TaskReference`, contain only the identifier of the record they point to.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| schemaVersion | String | Yes | Major CTX version of the data schema used by the record. |

The value is the **major** version of CTX, not the full release version. Records written by `1.0.0` and `1.2.0` store `"1"`, while records written by `2.0.0` store `"2"`.

`schemaVersion` lets CTX determine which data schema a record was written with before reading, displaying, or migrating it. It is written when the record is created and does not change during the record's lifetime.

## Models and Concepts

The models describe how CTX stores information; they do not change what the concepts mean.

For an explanation of sessions, tasks, logs, and decisions and how they fit together, see [Concepts](../../concepts/).

The model pages are primarily useful when you need to understand the structure of a record, interpret structured output, or work with CTX data directly.
