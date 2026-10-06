A collapsible navigation rail with icons and badges.

```python
from wapyt import SidebarConfig, SidebarItem

nav = self.add_sidebar("nav", SidebarConfig(
    title="Dashboards",
    items=[SidebarItem(id="overview", label="Overview", icon="mdi-view-dashboard"),
           SidebarItem(id="alerts", label="Alerts", icon="mdi-bell", badge="1")],
    active="overview",
))
nav.on_select(lambda p: show_page(p["id"]))
```

## Config

`SidebarItem(id, label, icon, badge, data)`.
`SidebarConfig(title, collapse_button=True, collapsed=False, items, active)`.

## Events and methods

`on_select` → `{id, data}`. Methods: `collapse`, `expand`, `toggle`,
`set_active`, `get_active`.

## Not yet

Items are flat: no nested groups, separators or spacers. For a hierarchy use a
[Tree](Tree).
