[dhxpyt](https://github.com/pytincture/dhx_pytincture_widgetset) wraps the
commercial DHTMLX Suite (0.9.18 is the release pyTincture 1.0 locks; 0.9.19 adds
`ContextMenu`). wapyt is a from-scratch, MIT-licensed widgetset with a
different, smaller API. This page maps every dhxpyt module to its wapyt
counterpart. Gaps feed the [Roadmap](Roadmap).

**Key:** ✅ equivalent · 🟡 partial or different shape · ❌ missing · ⭐ wapyt only, or well beyond dhxpyt

## Widgets

| dhxpyt | wapyt | Status | Notes |
|---|---|---|---|
| `layout` (`Layout`, `MainWindow`) | `Layout`, `MainWindow` | ✅ | Same idea and `add_*` helpers. Resizable cells with keyboard-accessible splitters; cells collapse, hide and show. wapyt needs `APP_ENTRYPOINT` because pyTincture only auto-detects dhxpyt's `MainWindow`. |
| `grid` | `DataTable` | 🟡 | Sort, filter, single/multi selection, context menu, resizable/reorderable columns, drop upload, inline cell editing (text, number, select, checkbox, date), frozen leading columns, CSV export with a formula-injection guard. No row spans or footer rows. |
| `tree` | `Tree` | ✅ | Filter box, context menus by node kind and flags, persisted expansion. No drag-and-drop or checkboxes. |
| `form` | `Form` | 🟡 | Text-like inputs, textarea, select, combo, checkbox, toggle, radio and checkbox groups, date/time, colour, range. No file, avatar or toggle-group fields. See the field table below. |
| `tabbar` (`Tabbar`) | `TabWidget` | ✅ | Badges, closable and disabled tabs, keep-alive panels. Mount with `container=tabs.get_cell(id)`, not `tabbar.add_*`. |
| `sidebar` | `Sidebar` | ✅ | Icons, badges, nested groups (a flyout when collapsed), headings, separators, spacers, keyboard navigation; see [Sidebar](Sidebar). |
| `window` | `ModalWindow` | 🟡 | Modal dialog only. No movable, resizable or non-modal windows. |
| `chat` | `Chat` | ✅⭐ | wapyt's is much larger: multiple chats with persistence, model picker, artifact panel, push-to-talk and hands-free voice capture. |
| `cardpanel` | `CardPanel` | ✅ | Searchable card grid with templates. |
| `toolbar` | `Toolbar` | ✅ | Buttons, toggles, one-of-several groups, text, badges, an icon-only compact mode; see [Toolbar](Toolbar). |
| `menu`, `ContextMenu` (0.9.19) | `ContextMenu` | 🟡 | Right-click menus with submenus; see [ContextMenu](ContextMenu). No menu bar yet. |
| `message` (alert/confirm/toast) | `message` | ✅ | Toasts plus awaitable `alert` / `confirm` / `prompt`; see [Message](Message). |
| `pagination` | `Pagination` | ✅ | Page box or numbered buttons, page sizes, summary, unknown totals; see [Pagination](Pagination). |
| `popup` | `Popup`, `tooltip` | ✅ | Anchored popover plus styled tooltips across the widgets; see [Popup](Popup). |
| `calendar` | `Form` `date` field | 🟡 | The browser's native date picker, as a form field only. A drag-and-drop `Scheduler` is specced: see [Spec: Scheduler](Spec-Scheduler). |
| `timepicker` | `Form` `time` field | 🟡 | Native picker, as a form field only. |
| `colorpicker` | `Form` `color` field | 🟡 | Native picker, as a form field only. |
| `combobox` | `Form` `combo` field | 🟡 | Search as you type, multi-select chips and custom values, as a form field only. |
| `listbox` | — | 🟡 | `DataTable` with one column covers most uses. |
| `slider` | `Form` `range` field | 🟡 | Native slider with a value readout, as a form field only. |
| `chart` | — | ❌ | |
| `kanban` | — | ❌ | |
| `ribbon` | — | ❌ | |
| `cardflow` | — | 🟡 | `ResourceBoard` and `CardPanel` cover the card-list cases. |
| `theme` (module) | `MainWindow.set_theme`, `--wapyt-*` tokens | 🟡 | Light/dark via `data-wapyt-theme`; font via `--wapyt-font-family`. |
| `gpu` (WebGPU helper) | — | ❌ | Not a widget; out of scope. |
| — | `Terminal` | ⭐ | xterm.js + WebSocket relay. |
| — | `ResourceBoard` | ⭐ | Master/detail browser. |
| — | `filetransfer` | ⭐ | Native pickers and streaming transfers. |
| — | `ProgressBar` | ⭐ | Progress bars and static `progress_html`; dhxpyt has none. |

## Form fields

| dhxpyt form control | wapyt `FieldConfig(type=...)` |
|---|---|
| `InputConfig` | ✅ `text`, `password`, `email`, `number`, `url`, `hidden` |
| `TextareaConfig` | ✅ `textarea` |
| `SelectConfig` | ✅ `select` |
| `CheckboxConfig` | ✅ `checkbox` |
| `ButtonConfig` | 🟡 submit/cancel buttons only (`submit_text`, `cancel_text`) |
| `FieldsetConfig`, `ContainerConfig`, `SpacerConfig` | 🟡 multi-column layout through `columns` and `span` |
| `TextConfig` | 🟡 a `help` line under a field |
| `ComboConfig` | ✅ `combo` (`multiple`, `allow_custom`) |
| `CheckboxGroupConfig` | ✅ `checkbox_group` |
| `RadioGroupConfig` | ✅ `radio` |
| `ToggleConfig` | ✅ `toggle` |
| `ToggleGroupConfig` | ❌ |
| `DatepickerConfig` | ✅ `date`, `datetime-local` (native picker) |
| `TimepickerConfig` | ✅ `time` (native picker) |
| `ColorpickerConfig` | ✅ `color` (native picker) |
| `SliderConfig` | ✅ `range` |
| `AvatarConfig` | ❌ |
| `SimpleVaultConfig` (file upload) | 🟡 `filetransfer.pick_files` + `upload`, outside the form |

## Moving code from dhxpyt

- Replace `from dhxpyt.layout import MainWindow` with `from wapyt import MainWindow`,
  add `APP_ENTRYPOINT`, and switch `widget.py` to `wapyt` / `0.1.0`.
- `Grid` → `DataTable`: `GridConfig(columns=[GridColumnConfig(...)], data=...)`
  becomes `DataTableConfig(columns=[ColumnConfig(...)], rows=...)`, with
  `id_field` naming the row key.
- `Tabbar.add_grid(id, ...)` → `DataTable(cfg, container=tabs.get_cell(id))`.
- Toolbar and sidebar handlers received `(id, event)` in dhxpyt; wapyt handlers
  receive one payload dict (see [Events and Async](Events-and-Async)).
- Icons carry over: wapyt accepts dhxpyt's `"mdi mdi-pencil"` as well as
  `"mdi-pencil"`, and maps Material Symbols names onto MDI.
