## Layout of the repository

```text
wapyt/
  __init__.py           # __widgetset__ / __version__ and the public exports
  _runtime.py           # Pyodide bridge: require_js, create_proxy, offline asset fallback
  <widget>/
    <widget>.py         # thin Python wrapper over the JS constructor
    <widget>_config.py  # @dataclass config; to_dict() emits camelCase
  assets/               # the JS/CSS that renders: one file per widget + wapyt.css
    icons.js            # icon resolution onto MDI; must load before sidebar.js and chat.js
  pytincture-assets.json  # hashed asset manifest, generated
scripts/
  dev_wheel.sh                 # build the browser wheel into an app's modules folder
  generate_assets_manifest.py  # regenerate / --check the manifest
  check_dist.py                # verify a built wheel and sdist like pyTincture does
.github/workflows/
  ci.yml                # every push to main and every pull request
  release.yml           # a v* tag publishes to PyPI
tests/
  test_*.py             # CPython unit tests for the Python half
  *_demo.py             # small pyTincture demo apps
```

Every widget follows the same path: config dataclass → `to_dict()` →
`json.dumps` → `js.JSON.parse` → `js.wapyt.<Widget>.new(root, payload)`, with
events returning through `create_proxy`.

## Running

```bash
uv run --group dev pytest tests/        # unit tests, no browser needed

./scripts/dev_wheel.sh tests            # demos: build the wheel into tests/ first
cd tests && uv run layout_demo.py       # http://localhost:8070/layout_demo
```

## Asset manifest

pyTincture hash-verifies every widget JS/CSS file against
`wapyt/pytincture-assets.json`, which also records the wapyt version, and
evaluates the files **in manifest order**. After **any** asset edit or version
change, regenerate it and commit the JSON:

```bash
python3 scripts/generate_assets_manifest.py .          # regenerate
python3 scripts/generate_assets_manifest.py . --check  # what CI runs
```

CI fails a pull request whose manifest is out of date. (Before CI existed the
manifest on `main` had gone stale across many PRs, which would have made a
PyPI wheel unusable; [#47](https://github.com/WAwesome-AI/wa_pytincture_widgetset/pull/47) fixed it.)

Keep `icons.js` first among the scripts: `sidebar.js` and `chat.js` call
`wapyt.icons` while rendering. Otherwise each widget's JS touches only its own
`globalThis.wapyt.*` entry.

## Adding a widget

1. `wapyt/<widget>/<widget>_config.py`: `@dataclass` config(s) with `to_dict()`
   returning camelCase keys, dropping `None` so JS defaults win, and an
   `extra: dict` passthrough.
2. `wapyt/<widget>/<widget>.py`: the wrapper. Take `config, *, container=None,
   root=None`; call `require_js("<Widget>")`; expose `on_*` methods that
   convert payloads with `to_py()` and keep their proxies.
3. `wapyt/assets/<widget>.js`: an IIFE registering `globalThis.wapyt.<Widget>`,
   with `on(event, fn)` and the methods the wrapper calls. Use `textContent`
   for text and `escapeHtml()` on anything interpolated into `innerHTML`.
   Styles go in `wapyt.css` using the `--wapyt-*` tokens and the
   `[data-wapyt-theme="dark"]` selector.
4. Add the JS file to the `ASSETS` list in `scripts/generate_assets_manifest.py`
   (after `icons.js`), then regenerate
   the manifest.
5. Export the classes from `wapyt/__init__.py` and `__all__`; add
   `Layout.add_<widget>(id, <widget>_config)` if it mounts into a cell.
6. Unit-test `to_dict()` in `tests/test_new_widget_configs.py`.
7. Try it in a demo or a real app through `dev_wheel.sh`.
8. Update the wiki: the [Widget Catalog](Widget-Catalog), a widget page, the
   sidebar, and move its [Roadmap](Roadmap) entry.

## Icons

Add Material Symbols name mappings as `LIGATURE_TO_MDI` entries in
`assets/icons.js`, never a font `<link>`. Check each MDI class exists in
pyTincture's vendored stylesheet, since a missing one renders nothing. The repo's
CLAUDE.md has the one-line check.

## Chat's two classes

`chat.js` defines `WapytChatApp` (the implementation) and `ChatWidget` (the
exported facade on `globalThis.wapyt`). Methods do not proxy automatically: a
method added only to `WapytChatApp` is invisible to Python. Events must go out
through `this.host.emit(...)`, because the Python wrapper listens on
`ChatWidget`'s bus.

## Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and every pull
request:

1. the unit tests;
2. `node --check` on every file in `wapyt/assets/`;
3. the asset manifest `--check`;
4. `uv build`;
5. `scripts/check_dist.py dist`, which opens the wheel and the sdist and
   checks them the way pyTincture will: the manifest names the right version,
   every asset's SHA-256 matches, and the wheel declares no runtime
   dependencies (micropip would try to resolve them in the browser).

## Versioning and releasing

The version lives in three places that must agree: `pyproject.toml`,
`__version__` in `wapyt/__init__.py` (a plain string literal, because
pyTincture reads it by parsing the file) and the asset manifest.
`tests/test_release_metadata.py` checks they do.

`main` is **`0.2.0.dev0`**, a development release on the way to 0.2.0. 0.2.0
is released once the [Roadmap](Roadmap)'s parity items and the
[Scheduler](Spec-Scheduler) are done.

**To release** (a maintainer):

1. Set the version in all three places (for a final release, drop `.dev0`),
   run `python3 scripts/generate_assets_manifest.py .`, and merge.
2. Tag `main` and push the tag:

   ```bash
   git tag v0.2.0 && git push origin v0.2.0
   ```

3. `.github/workflows/release.yml` checks the tag equals all three versions,
   re-runs the CI checks, builds and verifies the files, publishes them to
   PyPI, and creates a GitHub release with them. Versions ending in `aN`,
   `bN`, `rcN` or `.devN` are marked pre-release, and pip installs them only
   with `--pre`.

Publishing uses PyPI **trusted publishing**: no API token is stored anywhere.

**One-time setup before the first release:**

- On PyPI, an owner of the `wapyt` project adds a trusted publisher: owner
  `WAwesome-AI`, repository `wa_pytincture_widgetset`, workflow
  `release.yml`, environment `pypi`. (wapyt 0.1.0 was published in December
  2025 from the original `schapman1974/wA_pytincture_widgetset` repository.)
- On GitHub, create the `pypi` environment in this repository's settings;
  adding required reviewers means a tag cannot publish without approval.
- TestPyPI cannot be used to rehearse: the name `wapyt` there belongs to an
  unrelated project. Rehearse with a `.devN` tag on PyPI instead.

## Contributing

Work on a feature branch and open a pull request against `main`; CI must pass.
Apps pin wapyt by commit (`WAPYT_REF` in their Containerfiles), so a change
reaches them only when they bump that pin. Moving an app to 0.2.x also means
updating its `widget.py` version and any pinned or vendored 0.1.0 wheel.
