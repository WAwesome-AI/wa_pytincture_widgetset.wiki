A master/detail browser: a selectable list on the left, a templated detail pane
on the right.

```python
from wapyt import ResourceBoardConfig, ResourceItem

board = self.add_resourceboard("users", ResourceBoardConfig(
    title="Users",
    add_button_text="Invite",
    list_width=280,
    detail_template="<h2>{title}</h2><p>{subtitle}</p><p>Role: {role}</p>",
    items=[ResourceItem(id="u1", title="Ada", subtitle="ada@example.com",
                        status="active", extra={"role": "admin"})],
))
board.on_select(lambda p: load_detail(p["id"]))
board.on_add(new_user)
```

## Templates and escaping

`detail_template` placeholders come from the item and its `extra`. **Values are
HTML-escaped.** A key ending in `Html` (`{modelsHtml}`) is inserted raw; use it
only for markup you built and escaped yourself.

## Config, events, methods

`ResourceItem(id, title, subtitle, status, badge, extra)`.
`ResourceBoardConfig(items, selected_id, list_width, add_button_text, detail_template, empty_state, title)`.
Events: `on_select` → `{id, item}`, `on_add` → —, `on_action` → `{action, item, id, data}`. Methods: `set_items`, `select`.
