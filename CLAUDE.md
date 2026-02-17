# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-file bash script (`niri-workspace-stash`) that saves and restores windows on niri Wayland compositor workspaces. It uses `niri msg -j` IPC for window/workspace queries and `gtk-launch` for restoring apps.

## Architecture

- **No build system** — the script is the entire project
- Save data goes to `~/.local/share/niri-workspace/<name>.json`
- App detection resolves `app_id` → `.desktop` file via: exact filename match → `StartupWMClass` match → partial filename match
- Edge/Chrome PWA app_ids are normalized (strip leading underscore from hash)

## Save format

New format wraps per-window entries in `{"windows": [...]}` with layout data (column_index, tile_index, width, height, floating position). Old format (plain array of app groups with count) is still supported for restore (backwards compat detected by presence of `"windows"` key).

## Key functions

- `find_desktop_file()` — desktop file resolution with multi-strategy fallback
- `cmd_save()` — queries niri IPC, saves per-window layout data (column/tile position, size)
- `cmd_close()` — fires `close-window` for all workspace windows in parallel
- `cmd_restore()` — launches apps, waits for windows, applies layout (column grouping, sizing, positioning)
- `wait_for_windows()` — polls niri IPC until expected windows appear on workspace (timeout: 10s)
- `apply_layout()` — groups windows into columns, sets sizes, reorders columns to match saved layout
- `cmd_save_close()` — combines save + close using the same workspace ID

## Testing

No automated tests. Manual testing requires a running niri session with the IPC socket available. Test by running commands (`save`, `close`, `save-close`, `restore`, `list`) on workspaces with windows open.

## Linting

```bash
shellcheck niri-workspace-stash
```

## Dependencies

`bash`, `jq`, `bc`, `niri` (IPC socket), `gtk-launch` (gtk3/gtk4).
