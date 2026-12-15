---
sidebar_position: 1
description: Reference for the CTX session data model, including identity, notes, timestamps, and active status.
---

# Session

A **Session** represents a continuous period of active work on a project.
The session data model contains the information CTX uses to identify the session, describe its purpose, track its lifecycle, and determine whether it is currently active.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| id | [Identifier](../../identifier/) | Yes | Unique identifier for the session. |
| schemaVersion | String | Yes | Major CTX version of the session's data schema. |
| startedAt | Instant | Yes | Timestamp at which the session started. |
| endedAt | Instant | No | Timestamp at which the session ended. `null` while the session is active. |
| notes | String | No | Short notes describing the purpose or context of the session. |
| createdAt | Instant | Yes | Timestamp at which the session record was created. |
| lastModifiedAt | Instant | Yes | Timestamp at which the session record was last modified. |
| status | Enum | Yes | Current state of the session: `ACTIVE` or `INACTIVE`. |

## Field Details

### id

- The session identifier uniquely identifies a session within the project context.
- The identifier is generated when the session is created and does not change during the session's lifetime.

### schemaVersion

- `schemaVersion` records the major version of the CTX data schema used by the session.
- The value is a string, such as `"1"` or `"2"`.
- It is required and does not change during the session's lifetime.

### startedAt

- `startedAt` records when the period of work began.
- It is required for a valid session and can be corrected with `ctx session update --started-at`.
- The timestamp is stored in UTC. CTX uses the configured time representation when displaying the timestamp.
- Older records that do not contain `startedAt` are presented using `createdAt` as their start time.

### endedAt

- `endedAt` records when the session ends.
- The field remains `null` while the session is active.
- Setting `--ended-at` to an instant marks the session `INACTIVE`.
- Setting `--ended-at=null` clears the end time and marks the session `ACTIVE`.
- The timestamp is stored in UTC. CTX uses the configured time representation when displaying the timestamp.

### notes

- Session notes provide a short description of what the session is about.
- They are optional and limited to **300 characters**.
- They can be changed with `ctx session update --notes`.

### createdAt

- `createdAt` is an audit field that records when the session record was created.
- It is set once when the record is created and is not changed by session updates.
- It is separate from `startedAt`, which records the beginning of the period of work.

### lastModifiedAt

- `lastModifiedAt` is an audit field that records when the session record was last changed.
- CTX updates it automatically when a session is started, ended, or updated.
- It is never set directly by the user.

### status

- The session status indicates whether the session is currently active.
- Supported values are:

    | Value | Meaning |
    | --- | --- |
    | ACTIVE | The session is currently active. |
    | INACTIVE | The session has ended. |

- The status follows `endedAt`: a null end time means `ACTIVE`, and a non-null end time means `INACTIVE`.
- A project can have at most one `ACTIVE` session at a time.
