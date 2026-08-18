# Repository Guidelines

## Project Structure & Module Organization

`main.py` is the AstrBot plugin entry point and composes the feature mixins. Keep focused implementation code in `utils/`: statistics and ranking behavior lives in `stats_mixin.py` and `ranking_mixin.py`, persistence in `data_manager.py`/`data_stores.py`, and rendering in `image_generator.py`. Jinja2 HTML templates are under `templates/`; edit both light and dark variants when changing shared layouts. `pages/overview/` contains the Web panel, `.astrbot-plugin/i18n/` stores locale JSON, and `_conf_schema.json`, `metadata.yaml`, and `data/*.json` define plugin metadata and defaults. Treat `logo.png` as the packaged visual asset.

## Build, Test, and Development Commands

This plugin has no separate build step. From a virtual environment, install dependencies with:

```bash
python -m pip install -r requirements.txt
python -m playwright install chromium
```

Run `python -m compileall main.py utils` for a quick syntax/import compilation check. For integration testing, clone or copy the repository into `/AstrBot/data/plugins/`, restart AstrBot, and exercise commands such as `#发言榜` in a test group. Inspect AstrBot logs and verify both text and image rendering modes.

## Coding Style & Naming Conventions

Use Python 4-space indentation, UTF-8 files, type hints for public interfaces, and `async`/`await` for I/O. Follow existing naming: `snake_case` for functions and modules, `PascalCase` for classes, and `UPPER_SNAKE_CASE` for constants. Keep AstrBot handlers thin and move reusable behavior into the appropriate mixin or helper. Preserve the established import grouping: standard library, AstrBot/third-party packages, then local modules. HTML templates use Jinja2; escape untrusted values unless a value is deliberately generated safe markup.

## Testing Guidelines

No automated tests or coverage threshold are currently tracked. New logic should include focused `pytest` tests under `tests/`, named `test_<module>.py`; note that `.gitignore` currently excludes `tests/*`, so update it when adding the suite. Test date boundaries, malformed persisted JSON, platform-specific IDs, and renderer fallback paths. Always perform an AstrBot smoke test for command or template changes.

## Commit & Pull Request Guidelines

History follows Conventional Commit-style prefixes, chiefly `feat:`, `fix:`, and `chore:`, with concise Chinese summaries; include a version only for release-related work. Keep commits scoped to one behavior. Pull requests should explain the user-visible change, list verification steps, link relevant issues, and include before/after screenshots for Web panel or rendered-card changes. Call out configuration-schema, migration, or platform-compatibility impacts explicitly.
