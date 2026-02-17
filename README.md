# niri-workspace-stash

Stash and restore workspaces for the [niri](https://github.com/niri-wm/niri) Wayland compositor.

Save all windows on a workspace, close them, and restore them later — like a workspace "pocket". Useful for switching contexts (e.g. stashing work apps at end of day, restoring them the next morning).

## Features

- **Save** windows on the current workspace with full layout data (column positions, sizes, floating coordinates)
- **Close** all windows on a workspace in parallel
- **Restore** saved windows with layout — column grouping, window sizes, column ordering, and floating window positions
- **Auto-cleanup** — save files are deleted after restore to prevent loops
- **PWA support** — detects Edge and Chrome PWAs (Teams, Outlook, YouTube, etc.)
- **Desktop file resolution** — matches `app_id` → `.desktop` files via filename, `StartupWMClass`, and partial matching
- Works with named or indexed workspaces

## Dependencies

- `bash`
- `jq`
- `bc`
- `niri` (with IPC socket)
- `gtk-launch` (from `gtk3` or `gtk4`)

## Installation

Copy the script to your `$PATH`:

```bash
cp niri-workspace-stash ~/.local/bin/
chmod +x ~/.local/bin/niri-workspace-stash
```

## Usage

```bash
niri-workspace-stash save [name]        # Save windows (default name: workspace index or name)
niri-workspace-stash close              # Close all windows on current workspace
niri-workspace-stash save-close [name]  # Save then close (stash)
niri-workspace-stash restore [name]     # Restore saved windows (default: current workspace)
niri-workspace-stash list               # List saved workspaces
```

### Keybindings

Add to your `~/.config/niri/config.kdl`:

```kdl
binds {
    Mod+X { spawn "niri-workspace-stash" "save-close"; }
    Mod+Z { spawn "niri-workspace-stash" "restore"; }
}
```

**Mod+X** stashes the current workspace (save + close all windows).
**Mod+Z** pops it back (restore windows, delete save file).

## How it works

1. **Save** queries `niri msg -j windows` and `niri msg -j workspaces` to get all windows on the focused workspace
2. Records each window individually with layout data: column index, tile index within column, tile size, and floating position
3. Resolves each `app_id` to a `.desktop` file and writes a JSON file to `~/.local/share/niri-workspace/<name>.json`
4. **Close** collects all window IDs on the workspace and fires `close-window` for each in parallel
5. **Restore** reads the JSON, launches each app via `gtk-launch`, waits for windows to appear (polling up to 10s), then applies layout:
   - Groups windows into columns via `consume-or-expel-window-right`
   - Sets window widths and heights via `set-window-width`/`set-window-height`
   - Reorders columns to saved positions via `move-column-to-index`
   - Positions floating windows via `move-floating-window`

### Save format

```json
{
  "windows": [
    {
      "app_id": "Alacritty",
      "desktop_file": "/usr/share/applications/Alacritty.desktop",
      "is_floating": false,
      "column_index": 1,
      "tile_index": 1,
      "width": 960,
      "height": 800
    },
    {
      "app_id": "Alacritty",
      "desktop_file": "/usr/share/applications/Alacritty.desktop",
      "is_floating": false,
      "column_index": 1,
      "tile_index": 2,
      "width": 960,
      "height": 400
    },
    {
      "app_id": "firefox",
      "desktop_file": "/usr/share/applications/firefox.desktop",
      "is_floating": false,
      "column_index": 2,
      "tile_index": 1,
      "width": 1200,
      "height": 800
    }
  ]
}
```

### App detection

The script resolves `app_id` to `.desktop` files using:

1. Exact filename match (case-insensitive)
2. `StartupWMClass` match
3. Partial filename match

Edge PWA `app_id`s are normalized (`msedge-_hash` → `msedge-hash`) to match their desktop entry filenames.

Search order: `~/.local/share/applications` → `/usr/share/applications` → Flatpak dirs.

## Limitations

- Restored windows open on whatever workspace is default for the app, not necessarily the workspace you're on — configure with niri window rules if needed
- Terminal sessions (tmux, etc.) are not restored — only the terminal app itself is relaunched
- Layout restore is best-effort — apps that take longer than 10s to open may miss layout application
- Window matching is by `app_id`, so multiple instances of the same app are assigned greedily (order may differ from original)

## License

MIT
