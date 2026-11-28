---
tags:
  - business
  - enterprise
---

import DocCardList from '@theme/DocCardList';

# Bases

A base is a database inside Docmost. Instead of writing content in a document, you organize it as structured records: a set of rows, each with the same properties. The same data can be shown in more than one view, so a list of tasks can appear as a table for editing and as a Kanban board for tracking.

<p align="center">
<img src="/docs/img/base-table.png" width="100%" alt="Bases table view"/>
</p>

:::note
Bases is a commercial feature available on all self-hosted paid plans. An active Business or Enterprise license is required. Bases is not available in the free, open source edition.
:::

## Key Concepts

| Term | Meaning |
|------|---------|
| **Base** | A database. It lives in a space and appears in the sidebar, alongside your pages. |
| **Row** | A single record in the base, like one task or one contact. |
| **Property** | A typed field shared by every row, such as Text, Number, Date, or Select. Properties are the columns in the table view. |
| **Cell** | The value of one property on one row. |
| **View** | A saved way of looking at the rows. Each view keeps its own filters, sorts, visible properties, and grouping. A base can have several views. |

## Creating a Base

There are two ways to create a base.

### As a Full Page

A base can take up a whole page, the same way a document does.

1. Create a new page.
2. On the empty page, find the **Get started with** prompt.
3. Click **Base** to start with a table, **Kanban** to start with a board, **Calendar** to start with a calendar, or **Timeline** to start with a timeline.

The page becomes a base and shows the grid. It appears in the sidebar with a table icon and is titled **Untitled base** until you name it.

### Inline, Inside a Document

You can also embed a base in the middle of a regular page.

1. In the editor, type `/base` for a table, `/kanban` for a board, `/calendar` for a calendar, or `/timeline` for a timeline.
2. Choose **Base (Inline)**, **Kanban**, **Calendar**, or **Timeline** from the slash menu.

The base is inserted as a block in the document. Each command creates a base. **Kanban** starts on a board view, and **Calendar** and **Timeline** start on a calendar or timeline view with a **Date** property. Use the expand control in its toolbar to open it as a full page when you need more room.

## Views

Every base supports four view types:

- **Table**: a spreadsheet-style grid of rows and columns. Best for editing and scanning data.
- **Kanban**: a board grouped by a Select or Status property, with one column per option. Best for moving records through stages.
- **Calendar**: a monthly or weekly calendar with rows placed by a date property. Best for schedules and deadlines.
- **Timeline**: one line per row with a bar from its start to its end, next to a table. Best for project plans and roadmaps. Available in the Enterprise edition.

See [Views](./views.md) for how to create and configure them.

### Kanban

The Kanban view groups your rows into columns by a Select or Status property — one card per row, one column per option. Drag a card from one column to another to update its status. It's best for tracking work as it moves through stages.

<p align="center">
<img src="/docs/img/base-kanban.png" width="100%" alt="Bases Kanban view"/>
</p>

### Calendar

The Calendar view places each row on the day of its date property. Drag a row to another day to change its date, or double-click a day to add a row there. It's best for schedules, events, and deadlines. See [Calendar View](./views.md#calendar-view).

### Timeline

The Timeline view gives each row its own line and draws a bar from its start date to its end date. Drag a bar to reschedule it, or drag its edges to change the dates. It's best for project plans and roadmaps, and it is available in the Enterprise edition. See [Timeline View](./views.md#timeline-view).

## Permissions & Access

A base lives in a [space](../spaces/index.md), and access to it follows the same rules as pages:

- **Viewer** — can open a base and read its rows, but cannot change anything.
- **Can Edit** and **Full Access** — can create bases and edit rows, properties, and views.

A base is a page, so [page permissions](../pages/page-permissions.md) can restrict an individual base to specific people and groups, just like any other page.

:::note
Public sharing of bases is not yet supported. When a page that contains a base is shared publicly, the base does not appear for public visitors. Support for this is planned.
:::

## Limits

Some values are capped to keep bases responsive:

| Limit | Value |
|-------|-------|
| Text property length | 1,000 characters |
| Long text property length | 25,000 characters |
| Choices selected in one Multi-select cell | 100 |
| People in one Person cell | 100 |
| Files in one File cell | 50 |
| Sort rules per view | 5 |
| Rows shown at once in a calendar month or week | 1,000 |

:::note
Bases are designed for small to medium datasets. For the best performance, keep a base under 5,000 rows.
:::

## In This Section

<DocCardList />
