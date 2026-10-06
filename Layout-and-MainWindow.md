`Layout` arranges **cells** in flexbox rows and columns; widgets mount into
cells. `MainWindow` is a `Layout` bound to the page's `#maindiv`, and is the base
class of every wapyt app.

## MainWindow

```python
from wapyt import CellConfig, LayoutConfig, MainWindow

APP_ENTRYPOINT = "Inventory"

class Inventory(MainWindow):
    layout_config = LayoutConfig(rows=[
        CellConfig(id="header", height="auto"),
        CellConfig(id="body", grow=1, cols=[
            CellConfig(id="nav", width="220px", header="Categories", collapsible=True),
            CellConfig(id="items", width="100%"),
        ]),
    ])

    def load_ui(self):
        self.set_theme("dark")
        self.tree = self.add_tree("nav", TreeConfig(...))
        self.table = self.add_datatable("items", DataTableConfig(...))
```

- **Implement `load_ui()` only.** The `LoadUICaller` metaclass calls it after
  construction; an `__init__` that also calls it builds the UI twice.
- Without a class-level `layout_config`, `MainWindow` has two rows:
  `mainwindow_header` (`height="auto"`) and `mainwindow` (`grow=1`).
- `set_theme("dark" | "light")` sets `data-wapyt-theme` on `<html>`.
- Declare `APP_ENTRYPOINT` (see [Getting Started](Getting-Started)).

## Cells

| `CellConfig` field | Meaning |
|---|---|
| `id` | What every `add_*` helper and cell method takes |
| `rows` / `cols` | Nested cells, stacked or side by side |
| `width` / `height` | `"100%"` fill the remaining space · `"auto"` size to content · `"220px"`, `"30%"`, `220` fixed |
| `grow` / `shrink` | Flex grow and shrink for cells without a size |
| `min_size` | Minimum along the parent's axis |
| `header` | Title bar text |
| `collapsible` / `collapsed` / `hidden` | Initial state |
| `html` | Static markup |
| `css` | Extra class names |

`LayoutConfig` takes `rows` or `cols`, plus `gap`, `css` and `borderless`.

Cells get `min-width: 0; min-height: 0`, so a wide table or terminal scrolls
inside its cell instead of pushing the layout wider.

## Mounting

| Helper | Returns |
|---|---|
| `add_layout(id, layout_config)` | nested `Layout`; its helpers take **its** cell ids |
| `add_toolbar` (defaults to `mainwindow_header`) · `add_tree` · `add_datatable` · `add_form` · `add_tabwidget` · `add_sidebar` · `add_chat` · `add_terminal` · `add_cardpanel` · `add_resourceboard` | the widget |
| `attach_html(id, html)` | raw markup (escape any data in it) |
| `attach(id, component)` | a JS component |
| `get_cell(id)` | the cell, for `Widget(cfg, container=cell)` |

The `id` is always an **existing** cell id.

## Cell operations

`collapse`, `expand`, `toggle`, `hide`, `show`, `is_visible`, `remove_cell`,
`detach`, `progress_show(id, text)` / `progress_hide(id)`, `resize(id)`.
Layout events: `after_add`, `after_remove`, `after_show`, `after_hide`,
`before_remove`.

## Not yet

No drag-to-resize splitters between cells; see the [Roadmap](Roadmap).
