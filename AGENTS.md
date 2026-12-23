# herdr-tasks

A task system for Herdr that helps prioritize and do work.

This repo is one Herdr plugin ("mod"): a `herdr-plugin.toml` manifest plus commands.

## This mod
- Likely shape: a `split` or `popup` TUI pane, plus actions for quick capture. A `popup` has no pane id or lifecycle events.
- Keep tasks in `HERDR_PLUGIN_STATE_DIR`. Lock and write atomically: actions and hooks can run at the same time.

## Structure
```
herdr-plugin.toml   # manifest, at the repo root
src/                # plugin code
scripts/            # build and dev helpers
tests/
README.md           # what it does, install, keybindings, config
```
Only the manifest is required; the rest is our convention. Add folders when needed.

## Manifest
```toml
id = "gogogoober.herdr-tasks"
name = "herdr-tasks"
version = "0.1.0"
min_herdr_version = "0.9.5"
platforms = ["macos", "linux"]

[[actions]]
id = "open"                      # no dots; full id is gogogoober.herdr-tasks.open
title = "Open"
contexts = ["workspace"]         # global | workspace | tab | pane | selection
command = ["node", "src/open.js"]  # example; any language works
```
- Other tables: `[[build]]`, `[[startup]]` (one-shot, not a daemon), `[[events]]` (`on`, `command`), `[[panes]]` (`id`, `title`, `command`, `placement`), `[[link_handlers]]` (`id`, `title`, `pattern`, `action`).
- `command` is an argv array with no shell: no `~`, `$VAR` or pipes.
- Unknown keys are silently ignored, so check spelling and `warnings`.
- Keybindings live in the user's `~/.config/herdr/config.toml` (`type = "plugin_action"`), so document them in the README.

## Writing code
- Call Herdr through `$HERDR_BIN_PATH`. Use the raw socket (`$HERDR_SOCKET_PATH`) only for what the CLI lacks, such as subscriptions.
- Context arrives in `HERDR_PLUGIN_CONTEXT_JSON` and `HERDR_PLUGIN_EVENT_JSON`; all context fields are optional.
- Config goes in `$HERDR_PLUGIN_CONFIG_DIR`, state in `$HERDR_PLUGIN_STATE_DIR`. Never write data or secrets to the plugin root.
- Build commands get none of the `HERDR_*` variables.
- IDs are opaque: read them from JSON, never construct them. Use `--no-focus` for background work.
- Plugins are not sandboxed. Treat pane output, selections, URLs and labels as untrusted.

## Develop and debug
```bash
herdr plugin link "$PWD"                      # does not run [[build]]
herdr plugin list --json                      # check warnings
herdr plugin action invoke open --plugin gogogoober.herdr-tasks
herdr plugin pane open --plugin gogogoober.herdr-tasks --entrypoint <pane_id>
herdr plugin log list --plugin gogogoober.herdr-tasks --limit 20
herdr server reload-config                    # after keybinding changes
herdr plugin unlink gogogoober.herdr-tasks
```
There is no `plugin reload`. Script edits apply on the next run; reopen panes; restart the server for startup hooks. `action invoke` returns early, so read results in the log.

## Test
- Keep logic separate from Herdr calls. In tests, point `HERDR_BIN_PATH` at a fake and pass context as env JSON.
- Unset the live `HERDR_*` variables so tests cannot touch real panes.
- For live smoke tests, use temporary `XDG_CONFIG_HOME` and `XDG_STATE_HOME`: named sessions share the plugin registry.

## Package and release
- Bump `version` in the manifest, commit, tag `vX.Y.Z`.
- Install: `herdr plugin install gogogoober/herdr-tasks [--ref vX.Y.Z]`. Unlink a linked copy first. `[[build]]` runs on install and must not change the manifest.
- Marketplace listing is automatic for a public repo with the `herdr-plugin` topic. Add the topic only when the owner asks.

## Reference
- Docs: https://herdr.dev/docs/plugins/
- Source and agent skill (`herdr --skill`): https://github.com/herdrdev/herdr
- Examples: https://github.com/ogulcancelik/herdr-plugin-examples

Written from docs and source for Herdr 0.9.5 (checked 2026-12-23), not yet run. If `herdr` disagrees, trust `herdr` and fix this file.
