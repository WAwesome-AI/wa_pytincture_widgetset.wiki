> Added in [#81](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/81); first released in wapyt **0.3.0**.

A theme editor: pick a palette, then adjust any colour for light and dark,
the corner radius and the font. Changes show live on the whole page.

```python
from wapyt import ThemeEditorConfig, restore_theme

class app(MainWindow):
    def load_ui(self):
        restore_theme("myapp:theme")              # open themed, before building the UI
        editor = self.add_themeeditor("settings", ThemeEditorConfig(storage_key="myapp:theme"))
        editor.on_change(lambda e: api.save_theme(e["theme"]))   # optional: keep it per user
```

## What it shows

- **Palettes**: Default, Ocean, Forest, Sunset, Grape, Rose, Graphite, Paper and High
  contrast, plus your own (`ThemePalette`). The cards are a radio group (arrow keys).
- **Light / Dark**: which colours you edit. With `preview_mode` (the default) it also switches
  the page, so you see what you change, and it follows the page when something else switches it.
- **16 colours** in four groups: Surfaces (background, surface, border, divider), Text (text,
  muted), Accent (accent, hover, text on an accent tint, text on accent, focus ring) and Status
  (danger and its hover, success and its emphasis, warning). Each has a picker and a hex box, a
  **contrast badge** against what it sits on (pass, large text only, or fail), and a reset button
  once changed.
- **Changing the accent derives its family**: hover, tint text, focus ring and text on accent
  (black or white, whichever reads better), except any of those you set yourself.
- **Shape and type**: corner radius (0-16px) and font (System, Humanist, Rounded, Serif,
  Monospace; system fonts only, since web fonts need a CSP change).
- **Reset all, Copy, Download, Import** (JSON).

## Themes

A theme is a small dict; light and dark hold only your changes on top of the palette:

```python
{"palette": "ocean", "light": {"accent": "#0f766e"}, "dark": {}, "radius": 8, "font": "system"}
```

`font` is a built-in id or any CSS `font-family`. `check_theme(theme)` validates and normalises
one (lower-case 6-digit hex; unknown tokens or palettes raise `ValueError`).

| Function | |
|---|---|
| `apply_theme(theme, palettes=[...])` | Apply to the page; `None` goes back to the stylesheet |
| `restore_theme(key, palettes=[...])` | Apply what a ThemeEditor saved under `storage_key` |
| `current_theme()` | What is applied, or `None` |

Pass your `ThemePalette`s to these when a saved theme uses one.

## Config

`ThemeEditorConfig`:

| Option | Default | |
|---|---|---|
| `palettes` | all | Built-in ids and/or `ThemePalette`s, in order |
| `value` | — | Theme to start from (else what `storage_key` holds, else what is applied) |
| `mode` | page's | `"light"` or `"dark"` to edit first |
| `preview_mode` | `True` | The Light / Dark switch switches the page |
| `storage_key` | — | Save to the browser's localStorage on every change |
| `apply` | `True` | Apply while editing; `False` edits a theme without touching the page |
| `show_shape`, `show_font`, `show_export` | `True` | Radius slider, font picker, Copy / Download / Import |
| `title` | `"Theme"` | Heading; `None` for none |

`ThemePalette(id, label, light={...}, dark={...})`: overrides on the Default palette.

## Methods and events

`get_theme()`, `get_resolved()` (every token's value in both modes), `set_theme(theme, silent=)`,
`set_palette(id, silent=)` (drops adjustments; radius and font stay), `reset(silent=)`,
`set_mode("light" | "dark")`, `get_mode()`, `destroy()` (the theme stays applied).

- `on_change` → `{theme, source, key, mode}` when a change is committed (not on every step of a
  colour drag). `source`: `palette`, `token`, `reset-token`, `radius`, `font`, `reset`, `import`,
  `code`.
- `on_mode` → `{mode}`.

## What it reaches

Everything on the `--wapyt-*` tokens: layouts, forms, tables, trees, toolbars, menus, tabs,
progress bars, the scheduler, the media player and dialogs. **Chat, CardPanel and ResourceBoard**
keep their own colours until they move onto the tokens ([Roadmap](Roadmap#foundations)). Chart
series use the fixed data palette on purpose. See [Theming and Icons](Theming-and-Icons) for the
tokens.
