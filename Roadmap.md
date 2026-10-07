Planning for widgets wapyt does not have yet. The candidates come from the
[dhxpyt comparison](Comparison-with-dhxpyt). The order comes from what the apps
built on wapyt hand-roll today. Counts are matching lines in each app's UI module on
2026-10-06 (Monguana / IguanaXterm / wAwesomeChat).

When one ships, move it to the shipped table in the [Widget Catalog](Widget-Catalog).

**Shipped from this list:** [Sidebar groups](Sidebar) (Priority 3, [#40](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/40)), [Message](Message), [Toolbar](Toolbar), [ContextMenu](ContextMenu), [ProgressBar](ProgressBar), the [Form](Form) field types, [Pagination](Pagination), [resizable layout cells](Layout-and-MainWindow#resizable-cells), [Popup and tooltips](Popup) and DataTable editing, frozen columns and CSV export, all 2026-10-06.

## Priority 1: the apps are already building these

All four shipped on 2026-10-06: [Message](Message), [Toolbar](Toolbar),
[ContextMenu](ContextMenu) and [ProgressBar](ProgressBar).

## Priority 2: common gaps

All shipped on 2026-10-06.

Form field types shipped on 2026-10-06: `date`, `time`, `datetime-local`,
`color`, `range`, `radio`, `toggle` and `checkbox_group` in
[#31](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/31), and `combo` in [#32](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/32) / [#33](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/33). Follow-ups if an app asks: combo options loaded from
the server as you type, and a toggle group.

Also shipped on 2026-10-06: [Pagination](Pagination) ([#34](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/34)),
[resizable layout cells](Layout-and-MainWindow#resizable-cells)
([#35](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/35)) and [Popup and tooltips](Popup) ([#36](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/36)).
Follow-ups if an app asks: linking a `Pagination` to a `DataTable` directly
(today the app calls `page_rows`), and saving splitter sizes for you.

DataTable: inline cell editing ([#37](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/37); see
[DataTable](DataTable#editing-cells)), frozen columns
([#38](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/38); see [DataTable](DataTable#frozen-columns)) and CSV export
([#39](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/39); see [DataTable](DataTable#csv-export)). Follow-ups if an
app asks: footer rows, Excel (.xlsx) export, and editors for the remaining
Form field types (time, color, combo).

## Priority 2b: from the dhxpyt gap review

Added 2026-10-06 from the [gap review](Comparison-with-dhxpyt#gaps-by-row) of
every 🟡 / 🔷 row. Three quick wins first, then two larger items.

**Quick wins shipped 2026-10-07:** [ModalWindow events](ModalWindow#events)
([#41](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/41)), [DataTable row and cell classes](DataTable#row-and-cell-classes)
and [hidden columns](DataTable#hidden-columns) ([#42](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/42)), and
[`Form.clear()` / `reset()`](Form#clearing-and-resetting) ([#43](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/43)).
Still to do here: the menu bar and the two-thumb range slider.

### ~~ModalWindow events~~ *(shipped, #41)*
Closing with ×, Escape or the backdrop tells the app nothing today, so it
cannot save a draft or clean up. `on_show`, `on_hide` and `on_close` (with
how it closed: button, escape, backdrop, code), matching dhxpyt's
`afterShow` / `afterHide`. A veto stays out, per wapyt's
act-then-revert shape.

### ~~DataTable row and cell classes~~ *(shipped, #42)*
`datatable.js` already honours an undocumented `row["_class"]`. Replace it
with a documented `row_class` (a row key naming the class) and
`ColumnConfig(cell_class=...)`, so apps can tint overdue rows or flag cells
without CSS selectors on ids (dhxpyt's `rowCss`, `add_row_css`,
`add_cell_css`).

### ~~Form `clear()` and DataTable hidden columns~~ *(shipped, #42 / #43)*
`Form.clear(values=True, errors=True)` to reset a form for the next entry.
`ColumnConfig(hidden=True)` plus `hide_column` / `show_column` /
`is_column_hidden`, kept in `get_column_state` so saved layouts restore it.

### Menu bar
A horizontal `MenuBar` mounted in a cell (dhxpyt `menu`): top-level labels
that open the existing [ContextMenu](ContextMenu) dropdowns, with
open-on-hover once one is open, Left / Right between menus, and the same
`MenuItem` model (shortcut hints, submenus, separators). Also gives
ContextMenu persistent `enable` / `disable` / `show` / `hide` by id and
checked items, which a menu bar needs.

### Two-thumb range slider
`FieldConfig(type="range", range=True)` reading back `[low, high]`, plus tick
marks (`ticks`, `major_ticks`, labels). One native input cannot have two
thumbs, so this is a small custom slider (pointer and keyboard, two
`role="slider"` thumbs); the single-thumb field can stay native.

### Backlog from the review
Not scheduled; picked up when an app asks. Details per row are in the
[gap review](Comparison-with-dhxpyt#gaps-by-row).

- **DataTable:** per-column header filters · `scroll_to(row)` · row
  drag-and-drop · cell templates and column `format` · hide/show rows · row
  spans · footer rows · per-cell click events · row height options ·
  fit-to-content widths · xlsx / pdf export.
- **Form:** labels on the left (`label_position`, `label_width`) · focus /
  blur events and `set_focus(name)` · `set_properties` at runtime · whole-form
  disable / hide · `maxlength` · field icons · validation callables ·
  `success_message` · custom buttons anywhere with `click(name)` · fieldsets
  (titled groups) and a spacer · a read-only text field · a file field (file
  list, drop zone, required files) · toggle group · avatar.
- **ModalWindow → Window:** movable, resizable, non-modal, position, full
  screen (the existing Priority 3 "Movable `Window`").
- **ContextMenu:** badge counts · placement relative to an element.
- **Pickers as custom widgets** (likely in a [Popup](Popup)): date ranges,
  disabled and highlighted days, an inline month view (toward the
  [Scheduler](Spec-Scheduler)) · colour palettes and alpha · combo item
  templates, server search while typing, virtual list, select-all.
- **Listbox:** drag-and-drop between lists, a header-less DataTable mode.
- **Cardflow:** sortable, groupable row cards that expand in place.
- **Theming:** set colour variables from Python · `prefers-color-scheme` ·
  Chat, CardPanel and ResourceBoard on the tokens (also under Foundations).

## Priority 3: when an app needs them

| Candidate | dhxpyt | Notes |
|---|---|---|
| `Chart` | `chart` | pyTincture's CSP (`script-src 'self'`) means vendoring a library; prefer small dependency-free SVG charts (line, bar, pie, sparkline) |
| `Scheduler` (was "standalone `Calendar`") | `calendar` (picker only) | **Spec written: [Scheduler spec](Spec-Scheduler).** Day / week / month / agenda views with drag-and-drop appointments; a mini month picker could ship first |
| Movable `Window` | `window` | Non-modal, draggable, resizable |
| `Kanban` | `kanban` | Columns of draggable cards; could build on `CardPanel` |
| Tree drag-and-drop and checkboxes | `tree` | Reorder and multi-check |
| `Listbox` | `listbox` | A one-column `DataTable` covers most uses |

## Not planned

| dhxpyt | Why |
|---|---|
| `ribbon` | Office-style ribbon; `Toolbar` with groups covers the need |
| `cardflow` | `CardPanel` and `ResourceBoard` cover card lists |
| `gpu` | A WebGPU helper, not a widget |
| `theme` module | wapyt themes through `data-wapyt-theme` and `--wapyt-*` CSS properties |

## Foundations

Housekeeping that makes the widgets above cheaper to build:

- **One theming system.** Move Chat, CardPanel and ResourceBoard onto the
  `--wapyt-*` tokens (Sidebar moved in [#40](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/40)), and add
  `prefers-color-scheme` support.
- **A shared base class.** `_resolve_root`, `_bind_event` and `_clean` are
  copied across widgets with three different event-argument behaviours; a
  `_base.py` mixin removes about 150 lines and makes payloads uniform.
- **One `None` convention** for configs, and a way to explicitly clear an
  optional field.
- **Proxy lifetimes.** `destroy()` methods drop their event proxies without
  calling `.destroy()` on them, so they leak.
- **Quiet imports.** `chat.py` and `cardpanel.py` print to stdout on import.
