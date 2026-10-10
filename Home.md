**wapyt** (wA PyTincture widgetset) is a DHTMLX-free widgetset for
[pyTincture](https://github.com/pytincture/pytincture). You declare widgets in
Python; they render as plain DOM through wapyt's bundled JavaScript, inside
Pyodide in the browser. It is the MIT-licensed alternative to
[dhxpyt](https://github.com/pytincture/dhx_pytincture_widgetset), which wraps
the commercial DHTMLX suite.

Apps built on it: [Monguana](https://github.com/El-Iguana/monguana_wapyt)
(MongoDB manager), [IguanaXterm](https://github.com/El-Iguana/iguanaxterm_wapyt)
(SSH/SFTP/remote-desktop client), wAwesomeChat (multi-provider AI chat) and the
the Orpheus media server's browser player.

## Start here

| I want to… | Read |
|---|---|
| Build my first wapyt app | [Getting Started](Getting-Started) |
| See every widget at a glance | [Widget Catalog](Widget-Catalog) |
| Lay out a page and mount widgets | [Layout and MainWindow](Layout-and-MainWindow) |
| Handle events and call the backend | [Events and Async](Events-and-Async) |
| Show a toast or ask for confirmation | [Message](Message) |
| Build a form: fields, buttons, sections, validation | [Form](Form) |
| Show nested items people can tick or drag around | [Tree](Tree) |
| Open a window people can move, resize and stack | [Window](Window) |
| Draw a chart, or fill a resizable dashboard with them | [Chart](Chart) |
| Show a calendar people can book and drag appointments in | [Scheduler](Scheduler) |
| Play video or music, with a queue, a docked music bar and subtitles | [MediaPlayer](MediaPlayer) |
| Connect the player to my own media server, or play files from disk | [MediaPlayer: connecting your media server](MediaPlayer-Integration) |
| Put buttons and dropdown menus along the top | [Toolbar](Toolbar) |
| Add a right-click menu | [ContextMenu](ContextMenu) |
| Add a File / Edit / View menu bar | [MenuBar](MenuBar) |
| Show draggable cards, or lists you can move items between | [Listbox](Listbox) |
| Run a board of columns (to do / doing / done) | [Kanban](Kanban) |
| Show progress | [ProgressBar](ProgressBar) |
| Page through results | [Pagination](Pagination) |
| Let people resize panes | [Layout and MainWindow](Layout-and-MainWindow#resizable-cells) |
| Open a popover or add tooltips | [Popup and tooltips](Popup) |
| Change colours, fonts, icons | [Theming and Icons](Theming-and-Icons) |
| Put user or model data on screen safely | [Security and Escaping](Security-and-Escaping) |
| Move from dhxpyt, or find what wapyt lacks | [Comparison with dhxpyt](Comparison-with-dhxpyt) |
| See what is planned | [Roadmap](Roadmap) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Work on wapyt itself | [Development](Development) |

## A minimal app

```python
# dashboard.py -- the browser entrypoint
import widget  # noqa: F401  (literal __widgetset__ = "wapyt", __version__ = "0.2.0.dev0")
from wapyt import CellConfig, ColumnConfig, DataTableConfig, LayoutConfig, MainWindow

APP_ENTRYPOINT = "Dashboard"


class Dashboard(MainWindow):
    layout_config = LayoutConfig(rows=[
        CellConfig(id="header", height="auto", html="<h3>Dashboard</h3>"),
        CellConfig(id="main", grow=1),
    ])

    def load_ui(self):
        self.set_theme("dark")
        table = self.add_datatable("main", DataTableConfig(
            columns=[ColumnConfig(id="name", header="Name")],
            rows=[{"id": "1", "name": "Hello, wapyt"}],
        ))
```

[Getting Started](Getting-Started) covers the rest: `widget.py`, the browser
wheel and `service.py`.

## How it works

Every widget follows one path: a `*Config` dataclass → `.to_dict()` (camelCase)
→ `js.wapyt.<Widget>.new(root, payload)`. Events come back through `.on_*`
handlers. The Python side is a typed facade and holds no widget state; the JS
in `wapyt/assets/` does the rendering. pyTincture hash-verifies those assets
before loading them.
