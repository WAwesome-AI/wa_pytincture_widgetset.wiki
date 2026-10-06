Planning for widgets wapyt does not have yet. The candidates come from the
[dhxpyt comparison](Comparison-with-dhxpyt). The order comes from what the apps
built on wapyt hand-roll today. Counts are matching lines in each app's UI module on
2026-10-06 (Monguana / IguanaXterm / wAwesomeChat).

When one ships, move it to the shipped table in the [Widget Catalog](Widget-Catalog).

## Priority 1: the apps are already building these

### `Message`: toast, alert, confirm, prompt
*dhxpyt: `message`.* Monguana and IguanaXterm each define their own `_toast()`
(64 / 55 lines mention toasts), and both call the browser's blocking
`window.confirm()` (9 / 5 times), which can't be styled, freezes the page and is
suppressed in some embedded browsers.

- `message.toast(text, kind="info" | "success" | "warning" | "error", timeout_ms=4000)`.
- `await message.confirm(title, text, ok="Delete", danger=True) -> bool`,
  `await message.alert(...)`, `await message.prompt(...) -> str | None`. Async so
  callers can `await` them inside a `spawn`ed coroutine. Built on `ModalWindow`.
- One toast stack per page, mounted on `<body>`. Text only: messages are set
  with `textContent`.

### `Toolbar`
*dhxpyt: `toolbar`.* Both Monguana and IguanaXterm build toolbars from HTML
(20 / 33 lines), each with its own button, separator and spacer styling.

- `ToolbarConfig(items=[ToolbarButton(id, label, icon, tooltip, disabled, toggle), ToolbarSeparator(), ToolbarSpacer(), ToolbarText(id, text)])`.
- `on_click` → `{id}`, `set_disabled(id, bool)`, `set_active(id, bool)`, `set_text(id, text)`.
- `Layout.add_toolbar(id, toolbar_config)`; fits a `height="auto"` header cell.
- Labels that collapse to icons at narrow widths (Monguana hides them in CSS today).

### `ContextMenu`
*dhxpyt: `menu`, `ContextMenu` (0.9.19).* Tree, DataTable and Terminal each
build their own right-click menu with the same separator and danger logic.

- A standalone `ContextMenu(items).show_at(x, y)` / `.attach(element)`, items
  with icons, shortcuts, danger, separators and submenus.
- Then move the three widgets onto it, keeping `TreeAction` / `TableAction` as
  the public API.

### `ProgressBar`
*No dhxpyt equivalent.* IguanaXterm transfers and Monguana jobs draw their own
progress (9 / 17 lines).

- `ProgressBar(value, max, label, indeterminate)`, `set_value`, `set_label`;
  a compact inline variant for table cells and toasts.

## Priority 2: common gaps

### Form field types
*dhxpyt: `DatepickerConfig`, `TimepickerConfig`, `RadioGroupConfig`,
`ToggleConfig`, `SliderConfig`, `ComboConfig`, `CheckboxGroupConfig`,
`ColorpickerConfig`, plus `calendar`, `timepicker`, `combobox`, `slider`.*
Start with native inputs, which need no JS of their own: `date`,
`time`, `datetime-local`, `color`, `range`, plus `radio` and `toggle`
(checkbox-backed). Then `combo` (searchable select, optional multi-select) and
`checkbox_group`. Each is a `FieldConfig(type=...)` value with the same
validation and `set_values` behaviour.

### `Pagination`
*dhxpyt: `pagination`.* Monguana pages query results itself (8 lines).
`Pagination(total, page_size, page)`, `on_change` → `{page, page_size}`, a
page-size selector, and an optional link to a `DataTable`.

### Resizable layout cells
*dhxpyt: resizable `layout` cells.* `CellConfig(resizable=True)` puts a
drag handle between siblings; `on_resize` → sizes, to persist. Terminal panes
already debounce `fit()` for exactly this (`fit_debounce_ms`).

### `Popup` and tooltips
*dhxpyt: `popup`.* An anchored popover (`Popup(content).show(anchor_el)`) for
menus, pickers and help text; a `tooltip=` option on toolbar items and table
cells instead of `title` attributes.

### DataTable: editing, frozen columns, export
*dhxpyt: `grid` editing, `leftSplit`, export.* Inline cell editing
(`ColumnConfig(editable=True, editor="text" | "select" | ...)`, `on_edit`),
frozen leading columns, and CSV export of the visible rows.

## Priority 3: when an app needs them

| Candidate | dhxpyt | Notes |
|---|---|---|
| `Chart` | `chart` | pyTincture's CSP (`script-src 'self'`) means vendoring a library; prefer small dependency-free SVG charts (line, bar, pie, sparkline) |
| `Calendar` (standalone) | `calendar` | After the date field; month view with events |
| Movable `Window` | `window` | Non-modal, draggable, resizable |
| `Kanban` | `kanban` | Columns of draggable cards; could build on `CardPanel` |
| Tree drag-and-drop and checkboxes | `tree` | Reorder and multi-check |
| Sidebar groups | `sidebar` | Nested items, separators, spacers |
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

- **One theming system.** Move Chat, Sidebar, CardPanel and ResourceBoard onto
  the `--wapyt-*` tokens, and add `prefers-color-scheme` support.
- **A shared base class.** `_resolve_root`, `_bind_event` and `_clean` are
  copied across widgets with three different event-argument behaviours; a
  `_base.py` mixin removes about 150 lines and makes payloads uniform.
- **One `None` convention** for configs, and a way to explicitly clear an
  optional field.
- **Proxy lifetimes.** `destroy()` methods drop their event proxies without
  calling `.destroy()` on them, so they leak.
- **Quiet imports.** `chat.py` and `cardpanel.py` print to stdout on import.
