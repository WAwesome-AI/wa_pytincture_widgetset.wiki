Planning for widgets wapyt does not have yet. The candidates come from the
[dhxpyt comparison](Comparison-with-dhxpyt). The order comes from what the apps
built on wapyt hand-roll today. Counts are matching lines in each app's UI module on
2026-10-06 (Monguana / IguanaXterm / wAwesomeChat).

When one ships, move it to the shipped table in the [Widget Catalog](Widget-Catalog).

**Shipped from this list:** [Sidebar groups](Sidebar) (Priority 3, [#40](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/40)), [Message](Message), [Toolbar](Toolbar), [ContextMenu](ContextMenu), [ProgressBar](ProgressBar), the [Form](Form) field types, [Pagination](Pagination), [resizable layout cells](Layout-and-MainWindow#resizable-cells), [Popup and tooltips](Popup) and DataTable editing, frozen columns and CSV export, all 2026-10-06. Then [ModalWindow events](ModalWindow#events), DataTable row classes and hidden columns, `Form.clear()`, the [MenuBar](MenuBar), [Listbox](Listbox) and [Kanban](Kanban) on 2026-10-07, and on 2026-10-08 the [two-thumb range slider](Form#two-thumb-ranges-and-ticks) ([#49](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/49)), [Toolbar dropdowns](Toolbar#dropdown-and-split-buttons) ([#50](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/50)) and the Form's [buttons and left labels](Form#buttons) ([#53](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/53)), [fieldsets](Form#fieldsets-spacers-and-static-fields) ([#54](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/54)) and [validators](Form#validators) ([#55](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/55)), then the rest of [Form parity](Form) ([#56](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/56)–[#62](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/62): focus events, `set_properties`, whole-form disable, icons and disabled options, async validators, file and avatar fields, toggle groups) and [Tree checkboxes and drag-and-drop](Tree#drag-and-drop) ([#63](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/63)), and the movable, resizable [Window](Window) ([#64](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/64)).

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
The [MenuBar](MenuBar) shipped the same day ([#44](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/44)). The
[two-thumb range slider](Form#two-thumb-ranges-and-ticks) shipped 2026-10-08
([#49](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/49)), which completes Priority 2b.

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

### ~~Menu bar~~ *(shipped, #44)*
A horizontal `MenuBar` mounted in a cell (dhxpyt `menu`): top-level labels
that open the existing [ContextMenu](ContextMenu) dropdowns, with
open-on-hover once one is open, Left / Right between menus, and the same
`MenuItem` model (shortcut hints, submenus, separators). Also gives
ContextMenu persistent `enable` / `disable` / `show` / `hide` by id and
checked items, which a menu bar needs.

### ~~Two-thumb range slider~~ *(shipped, #49)*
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
- **Form:** done for parity on 2026-10-08: buttons and left labels ([#53](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/53)),
  fieldsets, spacers and static fields ([#54](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/54)), validators ([#55](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/55), async in [#60](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/60)),
  focus events ([#56](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/56)), `set_properties` ([#57](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/57)), whole-form disable / hide
  ([#58](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/58)), `max_length`, icons and disabled options ([#59](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/59)), file and avatar
  fields ([#61](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/61)) and toggle groups ([#62](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/62)). Left if an app asks: `on_keydown`, a
  form title, combo item templates and server search, toggle-group
  full-width segments.
- ~~**ModalWindow → Window:**~~ shipped as a separate [Window](Window) in [#64](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/64).
- **ContextMenu:** badge counts · placement relative to an element.
- **Toolbar:** a search input · a loading state on buttons · hotkeys ·
  a date-picker button. Dropdown and split buttons shipped in [#50](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/50).
- **Pickers as custom widgets** (likely in a [Popup](Popup)): date ranges,
  disabled and highlighted days, an inline month view (toward the
  [Scheduler](Spec-Scheduler)) · colour palettes and alpha · combo item
  templates, server search while typing, virtual list, select-all.
- **Listbox:** now its own item, [Priority 2c](#priority-2c-listbox-then-kanban).
- **Cardflow:** sortable, groupable row cards that expand in place.
- **Theming:** ~~set colour variables from Python~~ ([ThemeEditor](ThemeEditor), #81) ·
  ~~`prefers-color-scheme`~~ (#80) · Chat, CardPanel and ResourceBoard on the
  tokens (also under Foundations).

## Priority 2c: Listbox, then Kanban

Requested 2026-10-07: a proper `Listbox` widget, designed from the start to be
the column of a `Kanban` board. A one-column DataTable is not enough: items
must hold rich HTML and live widgets, and be dragged within and between lists.

### ~~`Listbox`~~ *(shipped 2026-10-07, [#45](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/45); see [Listbox](Listbox))*
Everything below shipped except virtual rendering for very long lists.

*dhxpyt: `listbox` (drag modes, templates, virtual list), wapyt-only in what
items can hold.*

- **Rich items, safely.** Each item renders from an `item_template`, escaped by
  default with the same `{keyHtml}` opt-out ResourceBoard uses, so app data
  cannot inject markup. Plain `title` / `subtitle` / `icon` / `badge` / `meta`
  fields cover the common card without a template.
- **Live widgets inside items.** `list.item_body(id)` returns an element to
  mount wapyt widgets into (a [Toolbar](Toolbar), a [ProgressBar](ProgressBar),
  a small [Form](Form)), like `ModalWindow.body`. Declared `ListAction`s
  (icon buttons on each item, shown on hover / focus) cover the simple case and
  fire `on_action {id, action}`.
- **Interaction does not fight the drag.** Buttons, inputs and links inside an
  item stay clickable and focusable; a drag starts only from the item itself
  or a `drag_handle=True` grip, and only past a small movement threshold.
- **Drag and drop:** reorder within a list, and move between lists that share
  a `group` name (with `copy` and `accept` rules per list). Pointer events,
  not HTML5 drag-and-drop, so it works on touch and shows a real placeholder;
  auto-scroll near the edges; Escape cancels. **Keyboard too:** Space picks an
  item up, arrows move it (Left / Right to the neighbouring list), Space drops,
  Escape cancels, with live-region announcements.
- **The app decides.** A drop applies at once and fires
  `on_move {id, from_list, to_list, from_index, to_index}`; if the server
  refuses, `move(id, to_list, index)` / `set_items` puts it back. Same
  act-then-revert shape as DataTable editing; no veto events.
- **List features:** single / multi selection, keyboard navigation,
  `on_activate`, a filter box, an empty state, `add_item` / `update_item` /
  `remove_item` without a full redraw, and virtual rendering for long lists.

### ~~`Kanban`~~ *(shipped 2026-10-07, [#46](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/46); see [Kanban](Kanban))*
Everything below shipped except swimlanes.

*dhxpyt: `kanban`.* A row of `Listbox` columns sharing one drag group: column
headers with counts and optional WIP limits, add-card buttons, collapsible and
reorderable columns, horizontal scroll, and swimlanes later. A card is a
Listbox item, so everything above (templates, widgets in cards, keyboard
moves, revert on refusal) comes with it. `on_move` reports column changes and
order changes alike.

## Priority 3: when an app needs them
| Candidate | dhxpyt | Notes |
|---|---|---|
| ~~`Chart`~~ | `chart` | Shipped as [Chart](Chart) in [#65](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/65), on a vendored Chart.js (the CSP rules out a CDN) |
| ~~`Scheduler`~~ | `calendar` (picker only) | Shipped as [Scheduler](Scheduler) in [#67](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/67) (day / week / work week / month / agenda, iCal, print). Next: the resource timeline |
| ~~Movable `Window`~~ | `window` | Shipped as [Window](Window) in [#64](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/64) |
| ~~Tree drag-and-drop, checkboxes~~ and inline rename | `tree` | Checkboxes and drag-and-drop shipped in [#63](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/63); inline rename, copy-drag and dragging between trees remain. See the [Tree gaps](Comparison-with-dhxpyt#tree--tree-) |
## Not planned

| dhxpyt | Why |
|---|---|
| `ribbon` | Office-style ribbon; `Toolbar` with groups covers the need |
| `cardflow` | `CardPanel` and `ResourceBoard` cover card lists. Expand-in-place row cards stay in the backlog in case an app asks |
| `gpu` | A WebGPU helper, not a widget |
| `theme` module | wapyt themes through `data-wapyt-theme` and `--wapyt-*` CSS properties |

## Foundations

Housekeeping that makes the widgets above cheaper to build:

- **One theming system.** Still to do: move Chat, CardPanel and ResourceBoard
  onto the `--wapyt-*` tokens so palettes reach them (Sidebar moved in
  [#40](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/40)).
  ~~`prefers-color-scheme`~~ shipped in [#80](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/80).
- ~~**A shared base class**~~ and ~~**proxy lifetimes**~~: `wapyt/_base.py`
  `WidgetBase`, [#78](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/78).
- ~~**One `None` convention**~~: `wapyt/_config.py` `drop_none`,
  [#79](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/79). Explicitly
  clearing an optional field is still not possible.
- ~~**Quiet imports**~~: [#77](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/77).
