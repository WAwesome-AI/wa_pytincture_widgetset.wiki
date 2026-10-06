Nested, collapsible nodes with selection, a filter box and right-click menus.

```python
from wapyt import TreeAction, TreeConfig, TreeItem

tree = self.add_tree("nav", TreeConfig(
    items=[TreeItem(id="prod", label="Production", data={"kind": "server"}, items=[
        TreeItem(id="prod:web", label="web-01", icon="mdi-server", data={"kind": "host"}),
    ])],
    filterable=True,
    context_actions=[
        TreeAction("connect", "Connect", "mdi-lan-connect", kinds=["host"]),
        TreeAction(separator=True),
        TreeAction("delete", "Delete", "mdi-delete", danger=True, requires=["deletable"]),
    ],
))
tree.on_activate(lambda p: connect(p["node"]))
tree.on_action(lambda p: handle(p["action"], p["id"]))
```

## Nodes

`TreeItem(id, label, icon, open_icon, badge, tooltip, items, data)`. A
`tooltip` always shows on hover; without one, the label shows as a
[tooltip](Popup#tooltips) only when it is cut off. A node with
`items` is a **branch**, otherwise a **leaf**; branches default to folder icons.
`data` travels in every event payload.

- **Use deterministic ids.** Expansion is keyed by id and survives
  `set_items()`, so a reload keeps what the user opened. Persist it across
  sessions with `get_expanded()` / `set_expanded(ids)`.
- `on_activate` (double-click) fires for **leaves only**. A lazily loaded branch
  needs at least one child to render as a branch.

## Context menus

`TreeAction(id, label, icon, scope, kinds, requires, danger, separator)`:

- `scope`: `"any"`, `"branch"` or `"leaf"`.
- `kinds=[...]`: only on nodes whose `data["kind"]` is listed. For trees whose
  branches are different things, a server and a database say.
- `requires=[...]`: only on nodes whose `data["flags"]` holds **every** name.
  For per-node capabilities. A node without `flags` shows no `requires` entry.
- Separators between hidden groups, or first or last, hide themselves.
- Action ids may repeat (two `delete` entries for different kinds); each is
  reported as its own `id`.
- Right-clicking a node selects it.

The menu is a [ContextMenu](ContextMenu): ↑/↓, Home/End and Enter work,
Escape closes it, Shift+F10 or the Menu key opens it from the keyboard, and focus
returns to where it was.

## Events

| Method | Payload |
|---|---|
| `on_select` | `{id, node}`; both are `None` when the selection clears |
| `on_activate` | `{id, node}`, leaves only |
| `on_action` | `{action, id, node}` |
| `on_toggle` | `{id, expanded}` |
| `on_filter` | `{value}` |

## Methods

`set_items`, `get_node`, `get_parent_id`, `select`, `get_selected`, `expand`,
`collapse`, `toggle`, `expand_all`, `collapse_all`, `get_expanded`,
`set_expanded`, `set_filter`, `set_empty_text`, `destroy`.

`TreeConfig` also takes `selected`, `expand_all`, `filter_placeholder`,
`empty_text`, `indent` and `extra`.
