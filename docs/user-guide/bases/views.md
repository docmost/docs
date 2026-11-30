---
sidebar_position: 2
tags:
  - enterprise
---

# Views

A view is a saved way of looking at the rows in a base. Each view remembers its own filters, sorts, visible properties, column layout, and grouping, so you can keep a table for editing and a board for tracking the same records. Views appear as tabs above the base. Click a tab to switch to it.

A base supports four view types: **Table**, **Kanban**, **Calendar**, and **Timeline**.

## Table View

The table view is a grid of rows and columns. It is the default when you create a base.

- Add a row — use the add-row control at the bottom of the grid. The first editable cell is focused so you can start typing.
- Edit a cell — click into it. Each property type has its own editor: a text box, a number input, a dropdown for Select and Status, a picker for Person and Page, a date picker, a checkbox toggle, and so on.
- Reorder rows — drag a row by its row number on the left.
- Select rows — use the checkbox on the row number. Select several to act on them together.
- Delete rows — select one or more rows and delete them from the selection bar.
- Expand a row — open a row as a record to see and edit every property at once (see below).
- Hide or show columns — use the properties control in the toolbar to choose which properties are visible.
- Reorder and resize columns — drag column headers and their resize handles. See [Properties](./properties.md).

## Kanban View

The Kanban view is a board of cards grouped into columns.

- The board is grouped by a **Select** or **Status** property. Each option becomes a column, and rows without a value are collected in a **No value** column.
- Move a card between columns to change its value for the grouping property.
- Reorder cards within a column by dragging them.
- Reorder or hide columns to focus on the stages that matter.
- **Card properties** — choose which properties appear on each card, in addition to the title.

To group a board, the base needs at least one Select or Status property.

## Calendar View

The calendar view shows rows on a calendar, placed by a date property. Rows without a date don't appear on it.

In the calendar settings (gear icon), choose the property under **Calendar by**. It can be a **Date**, **Created at**, or **Last edited at** property. If the base has none, click **Create date property**. A Date property with an end date spans several days, and one with a time shows at that time in the week view.

- Switch between **Month** and **Week**, and use **Today** and the arrows to move through time. Small screens show the month view only.
- Each row shows its title. Choose more properties to show under **Card properties**. In the month view, they appear when you hover over a row.
- When a day has more rows than fit, click **+N more** to see the rest.
- To hide Saturdays and Sundays, turn off **Show weekends** in the calendar settings.

If you can edit the base:

- Double-click a day, or a time slot in the week view, to add a row on that date. Drag across days or slots to add a row with a date range.
- Drag a row to another day to change its date. In the week view, dragging also changes the time.
- Drag the edge of a row to change its start or end.
- Changes to **Month** or **Week**, **Calendar by**, **Show weekends**, and **Card properties** are saved for everyone.

Dragging only works with a **Date** property, because **Created at** and **Last edited at** are filled in automatically. Click a row to open it.

You can filter a calendar like any other view. Rows are ordered by date. Times show in your own time zone, and dates without a time show on the same day for everyone.

## Timeline View

The timeline view lays rows out along time. Each row has its own line, and a bar shows when it starts and ends. Use it to plan projects, launches, and schedules.

In the timeline settings (gear icon), choose the property under **Timeline by**. It can be a **Date**, **Created at**, or **Last edited at** property. A Date property with an end date sets each bar's length. To keep the start and the end in two properties, turn on **Separate end date** and choose the **End date** property. If the base has no date property, click **Create date property**.

- Choose a zoom level from the menu next to **Today**: **Hours**, **Day**, **Week**, **2 weeks**, **Month**, **Quarter**, **Year**, or **5 years**. Use **Today** and the arrows to move through time, or scroll sideways.
- The table on the left lists every row, including rows without dates. Hide or show it with the arrows at its top, drag its edge to resize it, and choose its columns under **Table properties**. On small screens the table starts hidden.
- Each bar shows the row's title. Choose more properties for the bars under **Bar properties**.
- When a bar is outside the dates on screen, an arrow appears at the edge of its line. Click it to jump to the bar.
- Hover a bar to see its start and end dates above the timeline.

If you can edit the base:

- Drag a bar to move it. Drag its left or right edge to change the start or the end.
- On the line of a row without dates, click to give it a date, or drag to give it a date range.
- Click **New** at the bottom to add a row. Click or drag on that line to add a row with dates.
- Changes to the zoom, **Timeline by**, the table, and **Bar properties** are saved for everyone.

Dragging only works with **Date** properties, because **Created at** and **Last edited at** are filled in automatically. Click a bar to open its row.

Sort and filter a timeline like a table. Times show in your own time zone, and dates without a time show on the same day for everyone.

### Dependencies

Dependencies let you say that one task can't start until another one ends. The timeline draws an arrow from the end of the blocking task to the start of the task that is waiting on it.

To turn them on, hover over a task bar and click or start dragging the dot at either end. Switch on **Dependencies** in the popover that opens beside the bar. You can also use the gear icon in the timeline toolbar.

If the base has no relation to itself, Docmost creates two for you, **Blocked by** and **Blocking**. If the base already has one, choose which relation means **Waiting on**. Only people who can edit the base can turn dependencies on or change these settings.

- An arrow turns red when the waiting task starts before its blocker ends, or when tasks wait on each other in a loop.
- If the other task isn't loaded yet, is hidden by a filter, or has no dates, the arrow shows as a short stub that names that task. Stubs become full arrows as you scroll the other task into view.
- People who can only view the base see the arrows but can't change them.

If you can edit the base:

- Hover a bar to see a dot at each end. Drag from the end dot onto another bar to make that task wait on this one. Drag from the start dot onto another bar to make this task wait on the other one. Linking never moves any task.
- Click or tap a dependency line to show a red **×** at its arrowhead beside the waiting task. Select the **×** to remove that dependency.

Under **When a task moves**, choose what happens to waiting tasks when you drag a bar:

- **Move waiting tasks only if they'd overlap**: a waiting task moves later, only as far as needed to start after its blocker ends. Nothing moves earlier. If you drag only the start edge of a bar, nothing else moves. This is the default.
- **Move waiting tasks by the same amount**: waiting tasks keep the gap they had and move by the same amount, earlier or later.
- **Don't move waiting tasks**: waiting tasks stay where they are.

Only dragging in the timeline moves waiting tasks. Changing dates in the table, in a record, or anywhere else doesn't. Waiting tasks that are hidden by a filter or not loaded yet move too.

After a drag that moved other tasks, a notice shows how many moved and offers **Undo** for a few seconds. It also closes when you next drag a bar or add or remove a dependency in that view, switch views, or leave the page. **Undo** puts back the dates of every task that drag moved, except tasks that were changed since, which keep their new dates. Only the person who dragged sees the notice.

If a drag would move tasks that wait on each other in a loop, only the task you dragged moves. A very large move is refused, and nothing changes.

## Creating and Managing Views

1. Click **+** next to the view tabs.
2. Choose **Table**, **Kanban**, **Calendar**, or **Timeline**.
3. For a Kanban view, pick the Select or Status property to group by. If the base has exactly one such property, it is used automatically.
4. For a Calendar or Timeline view, pick the date property. If the base has exactly one Date property, it is used automatically.

To rename, reorder, or delete a view, use its tab.

## The Row Record

Expanding a row opens it as a record in a dialog that lists every property for that row. From the record you can:

- Edit any property.
- Add a new property to the base.
- Move to the previous or next row.
- Delete the row.

## Exporting to CSV

Use the export control in the toolbar to download the base as a CSV file. The export includes the rows and the visible columns.

## Opening an Inline Base Full-Screen

A base embedded in a document has an expand control in its toolbar that opens it as a full page, giving you the full grid to work in. Close it to return to the document.
