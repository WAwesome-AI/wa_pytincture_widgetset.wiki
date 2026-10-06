A row of buttons, toggles, one-of-several groups, text, separators and spacers.
When it runs out of room, buttons drop to icons.

```python
from wapyt import ToolbarButton, ToolbarConfig, ToolbarSeparator, ToolbarSpacer, ToolbarText

toolbar = self.add_toolbar("mainwindow_header", ToolbarConfig(items=[
    ToolbarButton("new", "New connection", "mdi-plus"),
    ToolbarButton("delete", "Delete", "mdi-delete", variant="danger"),
    ToolbarSeparator(),
    ToolbarButton("tabbed", "Tabs", "mdi-table-row", group="layout", active=True, show_label=False),
    ToolbarButton("tiled", "Tiles", "mdi-view-grid", group="layout", show_label=False),
    ToolbarSpacer(),
    ToolbarButton("update", "Update", "mdi-arrow-up-circle", variant="accent", hidden=True),
    ToolbarText("user"),
    ToolbarButton("logout", "Logout", "mdi-logout"),
]))
toolbar.on_click(lambda p: self.on_toolbar(p["id"]))
toolbar.set_text("user", me["username"])
```

`Layout.add_toolbar(id, toolbar_config)` mounts it; `id` defaults to
`MainWindow`'s `mainwindow_header` cell. Elsewhere, use
`Toolbar(cfg, container=...)`.

## Items

| Item | |
|---|---|
| `ToolbarButton(id, label, icon, ...)` | A button (options below) |
| `ToolbarText(id, text, hidden)` | Plain text, such as the signed-in user's name |
| `ToolbarSeparator()` | A thin divider |
| `ToolbarSpacer()` | Takes the free space, pushing what follows to the right |

Ids must be unique within a toolbar.

## Buttons

| `ToolbarButton` | |
|---|---|
| `label`, `icon`, `tooltip` | Text, MDI class, hover text (defaults to the label); shown as a styled [tooltip](Popup#tooltips), also on keyboard focus |
| `variant` | `"default"`, `"primary"`, `"accent"` (a highlighted call to action, such as an update notice) or `"danger"` |
| `toggle=True` | Stays pressed until clicked again |
| `group="..."` | One of several: pressing one releases the rest of its group |
| `active` | Initial pressed state for toggles and groups |
| `badge` | A small count or tag; `0` is shown |
| `disabled`, `hidden` | Initial state |
| `show_label=False` | Icon-only; the label becomes the tooltip and accessible name |
| `keep_label=True` | Keep the label in compact mode |

## Events

`on_click` → `{id, group, active}`. `active` is the new pressed state for
toggle and group buttons, otherwise `None`; `group` is `None` outside a group.

## Changing it at runtime

| Method | |
|---|---|
| `set_hidden(id, hidden=True)` | Show or hide, e.g. a "Reconnect all" button that only matters sometimes |
| `set_text(id, text)` | Relabel a button ("Reconnect 3") or change a text item |
| `set_badge(id, badge)` | `None` or `""` removes it |
| `set_disabled`, `set_icon`, `set_tooltip` | |
| `set_active(id, active=True)`, `is_active(id)`, `get_active(group)` | Pressed state |
| `set_items(items)` | Replace everything |

All text is set as text, never markup.

## Compact mode

`ToolbarConfig(compact="auto")` (the default) watches the toolbar's width.
Once the labelled toolbar no longer fits, buttons with an icon drop their
labels. They come back when there's room for the labelled width again. Labels
remain the tooltip and accessible name. `compact="always"` or `"never"` force
it.

## Keyboard

Following the WAI-ARIA toolbar pattern, the toolbar is one Tab stop. ←/→ move
between buttons and wrap, Home and End jump to the ends, and Enter or Space
press. Toggles and group buttons expose `aria-pressed`.
