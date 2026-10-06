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
