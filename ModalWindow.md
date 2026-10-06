A modal dialog shell. Build a widget into its body, or give it markup.

```python
from wapyt import Form, FormConfig, ModalConfig, ModalWindow

modal = ModalWindow(ModalConfig(title="Add item", width=420, height=460, dispose_on_close=True))
form = Form(FormConfig(fields=[...], submit_text="Add", cancel_text="Cancel"),
            container=modal.body)
form.on_cancel(lambda _values: modal.close())
modal.show()
form.focus_first()
```

## Config

`ModalConfig(title, width=520, height=360, closable=True, dispose_on_close=False)`.
`width` and `height` take pixels or any CSS size.

- **The height is honest.** Content taller than it scrolls inside the body
  instead of growing the dialog, so size it for the fields **plus** the button
  row.
- `dispose_on_close=True` makes ×, Escape and a backdrop click **remove** the
  dialog (`close()`) instead of hiding it. Use it for dialogs built per use; leave
  it off for one built once and shown repeatedly.

## Methods

| Method | |
|---|---|
| `body` (property) | The content element. Mount widgets here with `container=modal.body` |
| `set_content(component)` | **Replaces** the body, destroying anything mounted in it |
| `set_title(title)` | |
| `show()` / `hide()` | `hide()` leaves the overlay in the DOM |
| `close()` | Removes the dialog and its Escape listener |

The modal is mounted on `<body>`, outside any layout, and takes its font from
`--wapyt-font-family` ([Theming and Icons](Theming-and-Icons)).

## Not yet

No movable, resizable or non-modal windows; see the [Roadmap](Roadmap). For
alert, confirm and prompt dialogs, use [Message](Message).
