## Light and dark

`MainWindow.set_theme("dark")` (or `"light"`) sets `data-wapyt-theme` on
`<html>`. Layouts, tabs, forms, tables, trees, modals and card panels follow
it. `Chat` has its own `ChatConfig(theme=...)` and `chat.set_theme()`.

## Font

Layouts and modals take their typeface from the **`--wapyt-font-family`**
custom property, a system-UI stack by default. They do not inherit from `body`,
so change it on `:root`:

```python
style = js.document.createElement("style")
style.textContent = ':root { --wapyt-font-family: "Inter", system-ui, sans-serif; }'
js.document.head.appendChild(style)
```

Forms, tables, trees, the context menus, Chat and CardPanel still set their own
`system-ui` stack and ignore the property.

## Colours

`wapyt.css` defines `--wapyt-bg`, `--wapyt-surface`, `--wapyt-text`,
`--wapyt-border`, `--wapyt-divider` (separators) and `-dark` variants. Coverage is uneven: Chat uses its own
palette (Sidebar moved onto the tokens on 2026-10-06), and CardPanel and ResourceBoard keep private variable
sets. Unifying them is on the [Roadmap](Roadmap).

**Accent, status and radius** (since 0.3.0, [#81](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/81)):
`--wapyt-accent`, `-accent-strong` (hover), `-accent-text` (text on an accent tint), `-on-accent`
(text on an accent fill), `-focus`, `-muted`, `-danger`, `-danger-strong`, `-success`,
`-success-strong`, `-warning`, and `--wapyt-radius` (6px; other corners scale from it). Each colour
has a `-light` and a `-dark` value and the plain name switches with the theme, so **override the
`-light` / `-dark` values**:

```css
:root { --wapyt-accent-light: #0f766e; --wapyt-accent-dark: #14b8a6; --wapyt-radius: 10px; }
```

Or let people choose with the [ThemeEditor](ThemeEditor), and apply a saved theme with
`apply_theme` / `restore_theme`.

## Icons

Use **Material Design Icons** classes: `icon="mdi-server"` (or `"mdi mdi-server"`).
pyTincture serves MDI from its own origin on every page. Material Symbols names
such as `"dashboard"` or `"settings"` are mapped onto MDI by `wapyt.icons`; an
unmapped name falls back to a small dot.

**Never add a ligature icon font** (a Material Icons or Material Symbols
`<link>`). pyTincture's CSP blocks the stylesheet, and the icon spans then
typeset their names as text, so buttons overlap one another.

To add a name mapping, add a `LIGATURE_TO_MDI` entry in `assets/icons.js` and
check the MDI class exists (see [Development](Development)).
