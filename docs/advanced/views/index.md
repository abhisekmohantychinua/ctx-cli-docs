---
sidebar_position: 2
description: Learn how CTX presents sessions, tasks, logs, and decisions in default, verbose, short, JSON, and pretty JSON output formats, plus the task list and tree views.
---

# Views

CTX provides multiple view modes for displaying project context in the CLI.

The same record can be presented with different levels of detail depending on what you are trying to accomplish. Everyday usage should remain concise and readable, while detailed inspection and machine-readable output are available when needed. These views do not change the underlying data; they only change how CTX presents it.

CTX provides five general output formats, selected with `-o` or `--output`:

| Output | Name | Description |
| --- | --- | --- |
| `default` | Default View | Concise human-readable output for everyday use |
| `verbose` | Verbose View | Complete human-readable output with identifiers and metadata |
| `short` | Short View | Compact single-line output for scanning |
| `json` | JSON View | Compact structured output for tools and automation |
| `pretty-json` | Pretty JSON View | Formatted structured output for human inspection |

`--output` accepts one of these five values. When it is omitted, CTX uses the `default` format.

Tasks additionally provide two structural views:

- **List View**
- **Tree View**

These are separate task commands (`ctx task list` and `ctx task tree`), not values of `--output`.

## Default View

The default view is the primary presentation mode for everyday use.

It provides the information that is most useful for understanding a record without exposing every available field. The output is structured for human reading and prioritizes situational awareness.

It is used when `--output` is omitted or set to `default`.

### Session

```text
Status       INACTIVE
Started      29 Aug 2026 09:43:16 PM IST
Ended        29 Aug 2026 11:13:34 PM IST
Duration     1h 30m

Session Notes
Working on MultiStack CLI
```

### Task

```text
Task         Implement User Management
Status       IN PROGRESS
Created      30 Aug 2026 03:55:17 PM IST

Description
Implement user registration, login, profile management, and basic user administration features.
```

### Log

```text
30 Aug 2026 09:50:53 PM IST     ISSUE   Google oauth2 has incorrect origin.
```

### Decision

```text
Use PostgreSQL for the application database

PostgreSQL provides strong relational integrity and transaction support, which fits our application requirements.

30 Aug 2026 09:53:36 PM IST
```

## Verbose View

The verbose view provides a more complete representation of a record.

It includes information that may not be necessary during normal use, such as the record identifier and additional fields or metadata.

Verbose output is useful when you need to inspect a specific record, identify it by its ID, debug a problem, or check fields that are omitted from the default view. The verbose view prioritizes completeness over brevity.

It is used when `--output=verbose` (`-o verbose`) is provided.

### Session

```text
ID           s1
Status       INACTIVE
Started      29 Aug 2026 09:43:16 PM IST
Ended        29 Aug 2026 11:13:34 PM IST
Duration     1h 30m

Session Notes
Working on MultiStack CLI
```

### Task

```text
ID           t8
Task         Implement User Management
Status       IN PROGRESS
Created      30 Aug 2026 03:55:17 PM IST

Description
Implement user registration, login, profile management, and basic user administration features.

Block Reason
--
```

### Log

```text
ID               l1
Timestamp        30 Aug 2026 09:50:53 PM IST
Tag              ISSUE

Note
Google oauth2 has incorrect origin.
```

### Decision

```text
ID               d1
Timestamp        30 Aug 2026 09:53:36 PM IST
Topic            Use PostgreSQL for the application database

Tags
database, architecture, backend

Reasoning
PostgreSQL provides strong relational integrity and transaction support, which fits our application requirements.
```

## Short View

The short view provides a compact, single-line representation of a record. It is intended for situations where several records need to be scanned quickly. The short view prioritizes compactness, scanability, consistent single-line output.

It is used when `--output=short` (`-o short`) is provided.

### Session

```text
s1  INACTIVE  29 Aug 2026 09:43:16 PM IST  1h 30m
```

### Task

```text
t8       IN PROGRESS   Implement User Management
```

### Log

```text
30 Aug 2026 09:50:53 PM IST  ISSUE  Google oauth2 has incorrect origin.
```

### Decision

```text
Use PostgreSQL for the application database  database, architecture, backend  30 Aug 2026 09:53:36 PM IST
```

## JSON View

The JSON view outputs the underlying record as JSON.

JSON output represents the data itself rather than its human-view. This makes it suitable for shell pipelines, scripts, automation, programmatic processing, integration with other tools.

JSON output does not use the human-readable default, verbose, or short presentation.

It is used when `--output=json` (`-o json`) is provided.

### Session

```json
{"createdAt":"2026-08-29T16:13:16.711Z","endedAt":"2026-08-29T17:43:34.200Z","id":"s1","schemaVersion":"1","notes":"Working on MultiStack CLI","status":"INACTIVE"}
```

### Task

```json
{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:25:17.383Z","description":"Implement user registration, login, profile management, and basic user administration features.","id":"t8","schemaVersion":"1","status":"IN_PROGRESS","subtasks":[],"task":"Implement User Management"}
```

### Log

```json
{"id":"l1","schemaVersion":"1","note":"Google oauth2 has incorrect origin.","referenceIdentifier":null,"referenceType":null,"tag":"ISSUE","timestamp":"2026-08-30T16:20:53.884Z"}
```

### Decision

```json
{"id":"d1","schemaVersion":"1","reasoning":"PostgreSQL provides strong relational integrity and transaction support, which fits our application requirements.","referenceIdentifier":null,"referenceType":null,"tags":["database","architecture","backend"],"timestamp":"2026-08-30T16:23:36.600Z","topic":"Use PostgreSQL for the application database"}
```

## Pretty JSON View

Pretty JSON provides the same structured JSON representation as JSON view, but formats it across multiple lines with indentation.

Pretty JSON is useful when JSON needs to be inspected or read by a person. The difference between the two JSON modes is presentation only:

| View | Purpose |
| --- | --- |
| JSON | Compact structured output for tools and automation |
| Pretty JSON | Formatted structured output for human inspection |

It is used when `--output=pretty-json` (`-o pretty-json`) is provided.

### Session

```json
{
  "createdAt" : "2026-08-29T16:13:16.711Z",
  "endedAt" : "2026-08-29T17:43:34.200Z",
  "id" : "s1",
  "schemaVersion" : "1",
  "notes" : "Working on MultiStack CLI",
  "status" : "INACTIVE"
}
```

### Task

```json
{
  "blockReason" : null,
  "completedAt" : null,
  "createdAt" : "2026-08-30T10:25:17.383Z",
  "description" : "Implement user registration, login, profile management, and basic user administration features.",
  "id" : "t8",
  "schemaVersion" : "1",
  "status" : "IN_PROGRESS",
  "subtasks" : [ ],
  "task" : "Implement User Management"
}
```

### Log

```json
{
  "id" : "l1",
  "schemaVersion" : "1",
  "note" : "Google oauth2 has incorrect origin.",
  "referenceIdentifier" : null,
  "referenceType" : null,
  "tag" : "ISSUE",
  "timestamp" : "2026-08-30T16:20:53.884Z"
}
```

### Decision

```json
{
    "id" : "d1",
    "schemaVersion" : "1",
    "reasoning" : "PostgreSQL provides strong relational integrity and transaction support, which fits our application requirements.",
    "referenceIdentifier" : null,
    "referenceType" : null,
    "tags" : [ "database", "architecture", "backend" ],
    "timestamp" : "2026-08-30T16:23:36.600Z",
    "topic" : "Use PostgreSQL for the application database"
}
```

## Choosing a View

The output format should match the purpose of the command.

| Output | Best for |
| --- | --- |
| `default` | Everyday use and situational awareness |
| `verbose` | Inspecting complete record details |
| `short` | Quickly scanning multiple records |
| `json` | Scripts, automation, and structured processing |
| `pretty-json` | Reading structured data manually |

The formats do not represent different versions of the data. They are different representations of the same underlying record.

## Special Task Views

Tasks have a hierarchical structure that cannot always be understood from an individual task view. For this reason, CTX provides two additional task-specific views:

- **List**
- **Tree**

These views are designed to understand relationships between multiple tasks rather than the details of a single task.

### Task List

The task list presents tasks as a flat collection. Parent-child relationships are intentionally not emphasized. Every task is presented as an independent entry.

The list is useful when the primary concern is finding a task, scanning many tasks, checking task status, viewing tasks without navigating their hierarchy.

Theres a command for this view i.e.

```bash
ctx task list
```

```text
t1       PENDING       Build Project Management System
t2       PENDING       Design System Architecture
t3       IN PROGRESS   Implement Core Features
t4       PENDING       Testing and Deployment
t5       COMPLETED     Design Database Schema
t6       COMPLETED     Design API Structure
t7       PENDING       Define Authentication Strategy
```

### Task Tree

The task tree preserves the parent-child relationships between tasks.

It displays the hierarchy so that larger units of work and their subtasks can be understood together. The tree is useful when the primary concern is understanding task hierarchy, seeing how work is divided, navigating parent and subtask relationships, understanding the structure of a larger unit of work. The task tree prioritizes structure and relationships.

Theres a command for this view i.e.

```bash
ctx task tree
```

```text
t1: Build Project Management System (PENDING)
+-- t2: Design System Architecture (PENDING)
|   +-- t5: Design Database Schema (COMPLETED)
|   +-- t6: Design API Structure (COMPLETED)
|   +-- t7: Define Authentication Strategy (PENDING)
+-- t3: Implement Core Features (IN PROGRESS)
|   +-- t8: Implement User Management (IN PROGRESS)
|   +-- t9: Implement Task Management (COMPLETED)
+-- t4: Testing and Deployment (PENDING)
    +-- t10: Write Unit Tests (BLOCKED)
    +-- t11: Run Integration Tests (PENDING)
```

## Query Views

Query results are presented as a view of the matching records, along with the information needed to understand and navigate the result set. The view includes the records matching the query, the field and value used for filtering, current page and page size, total matching records and pages, sorting field and direction.  

Query views are designed for inspection and exploration rather than the concise output used by everyday commands. All five output formats are available:

| Output | Query result |
| --- | --- |
| `default` | Human-readable list of matching records with query metadata |
| `verbose` | Full detailed view of each matching record with query metadata |
| `short` | Compact single-line view of each matching record |
| `json` | Compact JSON containing the records and metadata |
| `pretty-json` | Formatted JSON containing the records and metadata |

### Default

```text
t9       COMPLETED     Implement Task Management
t6       COMPLETED     Design API Structure
t5       COMPLETED     Design Database Schema

Showing 3 of 3 results
Page 1/1
Filter     status -> equals:COMPLETED
Sort       createdAt (DESC)
```

### Verbose

Applies the verbose record view to each matching record, together with the query metadata. Use `--output=verbose` when identifiers and complete record details matter for the records you found.

### Short

Applies the short record view to each matching record. Use `--output=short` when you need to scan many matching records quickly.

### JSON

```json
{"elements":[{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:26:14.933Z","description":null,"id":"t13","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Configure Production Deployment"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:26:01.266Z","description":null,"id":"t12","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Run Integration Tests"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:25:38.633Z","description":null,"id":"t10","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Implement Notifications"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:25:01.466Z","description":null,"id":"t7","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Define Authentication Strategy"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:24:17.701Z","description":null,"id":"t4","schemaVersion":"1","status":"PENDING","subtasks":[{"blockReason":"Waiting for integration test environment","completedAt":null,"createdAt":"2026-08-30T10:25:45.333Z","description":null,"id":"t11","schemaVersion":"1","status":"BLOCKED","subtasks":[],"task":"Write Unit Tests"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:26:01.266Z","description":null,"id":"t12","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Run Integration Tests"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:26:14.933Z","description":null,"id":"t13","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Configure Production Deployment"}],"task":"Testing and Deployment"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:24:05.466Z","description":null,"id":"t3","schemaVersion":"1","status":"PENDING","subtasks":[{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:25:17.383Z","description":"Implement user registration, login, profile management, and basic user administration features.","id":"t8","schemaVersion":"1","status":"IN_PROGRESS","subtasks":[],"task":"Implement User Management"},{"blockReason":null,"completedAt":"2026-08-30T10:29:06.213Z","createdAt":"2026-08-30T10:25:29.684Z","description":null,"id":"t9","schemaVersion":"1","status":"COMPLETED","subtasks":[],"task":"Implement Task Management"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:25:38.633Z","description":null,"id":"t10","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Implement Notifications"}],"task":"Implement Core Features"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:23:51.732Z","description":null,"id":"t2","schemaVersion":"1","status":"PENDING","subtasks":[{"blockReason":null,"completedAt":"2026-08-30T10:29:04.684Z","createdAt":"2026-08-30T10:24:39.932Z","description":null,"id":"t5","schemaVersion":"1","status":"COMPLETED","subtasks":[],"task":"Design Database Schema"},{"blockReason":null,"completedAt":"2026-08-30T10:29:04.733Z","createdAt":"2026-08-30T10:24:50.466Z","description":null,"id":"t6","schemaVersion":"1","status":"COMPLETED","subtasks":[],"task":"Design API Structure"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:25:01.466Z","description":null,"id":"t7","schemaVersion":"1","status":"PENDING","subtasks":[],"task":"Define Authentication Strategy"}],"task":"Design System Architecture"},{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:23:38.265Z","description":null,"id":"t1","schemaVersion":"1","status":"PENDING","subtasks":[{"blockReason":null,"completedAt":null,"createdAt":"2026-08-30T10:23:51.732Z","description":null,"id":"t2","schemaVersion":"1","status":"PENDING","subtasks":{"elements":[{"blockReason":null,"completedAt":"2026-08-30T10:29:06.213Z","createdAt":"2026-08-30T10:25:29.684Z","description":null,"id":"t9","schemaVersion":"1","status":"COMPLETED","subtasks":[],"task":"Implement Task Management"},{"blockReason":null,"completedAt":"2026-08-30T10:29:04.733Z","createdAt":"2026-08-30T10:24:50.466Z","description":null,"id":"t6","schemaVersion":"1","status":"COMPLETED","subtasks":[],"task":"Design API Structure"},{"blockReason":null,"completedAt":"2026-08-30T10:29:04.684Z","createdAt":"2026-08-30T10:24:39.932Z","description":null,"id":"t5","schemaVersion":"1","status":"COMPLETED","subtasks":[],"task":"Design Database Schema"}],"metadata":{"field":"status","page":{"number":1,"size":10,"totalElements":3,"totalPages":1},"sort":{"direction":"DESC","field":"createdAt"},"value":"equals:COMPLETED"}}  
```

### Pretty JSON

```json
{
  "elements" : [ {
    "blockReason" : null,
    "completedAt" : "2026-08-30T10:29:06.213Z",
    "createdAt" : "2026-08-30T10:25:29.684Z",
    "description" : null,
    "id" : "t9",
    "schemaVersion" : "1",
    "status" : "COMPLETED",
    "subtasks" : [ ],
    "task" : "Implement Task Management"
  }, {
    "blockReason" : null,
    "completedAt" : "2026-08-30T10:29:04.733Z",
    "createdAt" : "2026-08-30T10:24:50.466Z",
    "description" : null,
    "id" : "t6",
    "schemaVersion" : "1",
    "status" : "COMPLETED",
    "subtasks" : [ ],
    "task" : "Design API Structure"
  }, {
    "blockReason" : null,
    "completedAt" : "2026-08-30T10:29:04.684Z",
    "createdAt" : "2026-08-30T10:24:39.932Z",
    "description" : null,
    "id" : "t5",
    "schemaVersion" : "1",
    "status" : "COMPLETED",
    "subtasks" : [ ],
    "task" : "Design Database Schema"
  } ],
  "metadata" : {
    "field" : "status",
    "page" : {
      "number" : 1,
      "size" : 10,
      "totalElements" : 3,
      "totalPages" : 1
    },
    "sort" : {
      "direction" : "DESC",
      "field" : "createdAt"
    },
    "value" : "equals:COMPLETED"
  }
}
```

## Views and Context

View does not alter project context. A session, task, log, or decision remains the same record regardless of how it is displayed. View only determines how these records are exposed to the user.

This separation allows CTX to keep its underlying context structured and consistent while providing different representations for different situations.
