A table of dict rows: sortable, filterable, selectable, editable in place,
with a right-click menu, resizable, reorderable and frozen columns, and
drop-to-upload.

```python
from wapyt import ColumnConfig, DataTableConfig, TableAction

table = self.add_datatable("files", DataTableConfig(
    columns=[
        ColumnConfig(id="name", header="Name", icon_by="icon"),
        ColumnConfig(id="size", header="Size", align="right", width=90, sort_by="size_bytes"),
    ],
    selection="multi",
    filterable=True,
    group_dirs_first="is_dir",
    context_actions=[TableAction("download", "Download", "mdi-download")],
))
table.set_rows(rows)
table.on_activate(lambda p: open_entry(p["row"]))
```

## Sorting and filtering are local

They run in the browser on the rows already loaded, with no round trip.
Pre-format display values in Python (`size` as `"1.2 MB"`) and point
`sort_by` at the raw field so the order stays right. For server-side sorting,
see how Monguana points every column's `sort_by` at a hidden rank key.

## Columns

`ColumnConfig(id, header, width, align, sortable, sort_by, type, ellipsis, icon_by, editable, editor, options, required)`:

- `type="icon"`: the value is an MDI class, drawn as a glyph.
- `icon_by="key"`: draw the MDI class in `row[key]` before a text cell's value;
  `row[key + "_title"]` is its tooltip.
- `ellipsis` (default on): truncate, with a [tooltip](Popup#tooltips) of the full
  text that shows only when the text is actually cut off.

## Editing cells

Added in [#37](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/37).

```python
DataTableConfig(columns=[
    ColumnConfig(id="name", header="Name", editable=True, required=True),
    ColumnConfig(id="qty", header="Qty", align="right", editable=True, editor="number"),
    ColumnConfig(id="status", header="Status", editable=True, editor="select",
                 options=["open", {"value": "done", "label": "Done"}]),
    ColumnConfig(id="done", header="Done", editable=True, editor="checkbox"),
    ColumnConfig(id="due", header="Due", editable=True, editor="date"),
])

def saved(e):                       # {id, column, value, old_value, row}
    if not api.update(e["id"], e["column"], e["value"]):
        table.set_cell(e["id"], e["column"], e["old_value"])
        table.set_cell_error(e["id"], e["column"], "The server refused this change")

table.on_edit(saved)
```

| `editor` | Edits with | `value` in `on_edit` |
|---|---|---|
| `text` (default) | a text box | string |
| `number` | a text box that must parse as a number | number, or `None` when emptied |
| `select` | a dropdown of `options`; the cell shows the option's label | the option's value |
| `checkbox` | a checkbox drawn in the cell; click or Space toggles and saves | bool |
| `date` | the browser's date picker | `"YYYY-MM-DD"`, or `None` |

- **Start editing** by double-clicking an editable cell (other cells still
  fire `on_activate`), or on a focused cell press Enter or F2, or just start
  typing. Arrow keys move between editable cells, and the whole table is one
  Tab stop.
- **Finish** with Enter (save), Tab / Shift+Tab (save and move on), or Escape
  (cancel; an enclosing [ModalWindow](ModalWindow) stays open). Clicking away
  saves, or drops a value that is not valid.
- **Validation:** a number that does not parse, or an emptied `required`
  cell, keeps the editor open with the reason.
- **Saving changes the row in place.** Only that cell is redrawn, so the row
  stays where it is until the next sort, filter or `set_rows`.
- **When the server says no,** `set_cell` puts a value back without firing
  `on_edit`, and `set_cell_error` marks the cell red with the message as its
  tooltip (`None` clears it; a successful edit clears it too).
- `edit_cell(id, column)` opens an editor from code, for example on a row
  you just added; `cancel_edit()` closes one without saving.

## Context menu

`TableAction(id, label, icon, danger, separator)` entries in
`context_actions`. Right-clicking a selected row keeps a multi-selection;
right-clicking any other row selects just that row. The menu is a [ContextMenu](ContextMenu): ↑/↓, Home/End and Enter work,
Escape closes it, Shift+F10 or the Menu key opens it from the keyboard, and focus
returns to where it was.

## Table options

| `DataTableConfig` | |
|---|---|
| `id_field` | Row key holding the stable id (default `"id"`) |
| `selection` | `"none"`, `"single"` (default) or `"multi"` (checkboxes, ctrl/shift clicks) |
| `sort_by`, `sort_dir` | Initial sort |
| `group_dirs_first` | Row key whose truthy rows stay on top whatever the sort |
| `resizable_columns`, `reorderable_columns`, `min_column_width` | Opt-in column layout editing |
| `frozen_columns` | Leading columns that stay put while the table scrolls sideways; see [Frozen columns](#frozen-columns) |
| `drop_upload` | Accept dropped files |
| `filter_placeholder`, `empty_text`, `loading_text` | Copy |

Once any column is resized, every column gets a pixel width and the table can
scroll sideways. Persist layouts from `on_columns`; restore them with
`set_columns` (widths included).

## Frozen columns

```python
DataTableConfig(columns=[...], frozen_columns=2)   # dhxpyt's leftSplit
table.set_frozen_columns(3)                        # later; 0 unfreezes
```

Added in [#38](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/38). The first N columns stay in place while the
rest scroll sideways; with `selection="multi"` the checkbox column goes with
them.

- **Only matters once the table is wider than its panel**, which happens when
  the column widths add up to more than the panel (fixed `width`s or
  `resizable_columns`).
- **They stay right as things change:** resizing a column or the panel moves
  the frozen offsets, and sorts, `set_rows` and edits keep them.
- **They look solid:** frozen cells carry the row's hover and selected tints,
  so scrolled cells never show through, and the top-left corner stays on top
  when you scroll both ways. The frozen edge has a line, and a shadow once the
  table is scrolled.

## Events

| Method | Payload |
|---|---|
| `on_select` | `{ids, id, rows}` |
| `on_activate` | `{id, row}` (double-click; on an editable cell, a double-click edits instead) |
| `on_edit` | `{id, column, value, old_value, row}` |
| `on_action` | `{action, id, row, selected}` |
| `on_sort` | `{column, direction}` |
| `on_filter` | `{value}` |
| `on_columns` | `{reason: "resize" \| "reorder", column, columns: [{id, width}]}` |
| `on_drop` | `{files: [{name, size, type}]}` (metadata only) |

Dropped files: read the handles with `get_dropped_files()` and pass them to
[`filetransfer.adopt()`](File-Transfer). Bytes never cross into Python.

## Methods

`set_rows`, `get_rows`, `get_row`, `set_columns`, `get_column_state`,
`move_column`, `get_selected_ids`, `get_selected_rows`, `select`,
`clear_selection`, `sort`, `set_filter`, `set_busy`, `set_empty_text`,
`set_cell`, `set_cell_error`, `edit_cell`, `cancel_edit`, `set_frozen_columns`,
`destroy`.

Selecting rows updates them in place without redrawing the table (since
[#37](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/37)), so focus and row positions hold steady while you click.

## Not yet

No footer rows or export yet; see the [Roadmap](Roadmap).
