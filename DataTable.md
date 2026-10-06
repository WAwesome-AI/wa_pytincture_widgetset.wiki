A table of dict rows: sortable, filterable, selectable, with a right-click menu,
resizable and reorderable columns, and drop-to-upload.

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

`ColumnConfig(id, header, width, align, sortable, sort_by, type, ellipsis, icon_by)`:

- `type="icon"`: the value is an MDI class, drawn as a glyph.
- `icon_by="key"`: draw the MDI class in `row[key]` before a text cell's value;
  `row[key + "_title"]` is its tooltip.
- `ellipsis` (default on): truncate, with a [tooltip](Popup#tooltips) of the full
  text that shows only when the text is actually cut off.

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
| `drop_upload` | Accept dropped files |
| `filter_placeholder`, `empty_text`, `loading_text` | Copy |

Once any column is resized, every column gets a pixel width and the table can
scroll sideways. Persist layouts from `on_columns`; restore them with
`set_columns` (widths included).

## Events

| Method | Payload |
|---|---|
| `on_select` | `{ids, id, rows}` |
| `on_activate` | `{id, row}` (double-click) |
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
`destroy`.

## Not yet

No inline editing, frozen columns, footers or export; see the
[Roadmap](Roadmap).
