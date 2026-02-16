# niri-workspace-stash

Stash and restore workspaces for the [niri](https://github.com/niri-wm/niri) Wayland compositor.

Save all windows on a workspace, close them, and restore them later — like a workspace "pocket". Useful for switching contexts (e.g. stashing work apps at end of day, restoring them the next morning).

## Features

- **Save** windows on the current workspace with app detection
- **Close** all windows on a workspace in parallel
- **Restore** saved windows, launching the correct number of instances per app
- **Auto-cleanup** — save files are deleted after restore to prevent loops
- **PWA support** — detects Edge and Chrome PWAs (Teams, Outlook, YouTube, etc.)
- **Desktop file resolution** — matches `app_id` → `.desktop` files via filename, `StartupWMClass`, and partial matching
- Works with named or indexed workspaces

## Dependencies

- `bash`
- `jq`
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
2. Groups windows by `app_id`, records the count per app, and resolves each to a `.desktop` file
3. Writes a JSON file to `~/.local/share/niri-workspace/<name>.json`
4. **Close** collects all window IDs on the workspace and fires `close-window` for each in parallel
5. **Restore** reads the JSON, launches each app the saved number of times via `gtk-launch`, then deletes the save file

### Save format

```json
[
  {
    "app_id": "Alacritty",
    "desktop_file": "/usr/share/applications/Alacritty.desktop",
    "is_floating": false,
    "count": 3
  },
  {
    "app_id": "msedge-_cifhbcnohmdccbgoicgdjpfamggdegmo-Default",
    "desktop_file": "/home/user/.local/share/applications/msedge-cifhbcnohmdccbgoicgdjpfamggdegmo-Default.desktop",
    "is_floating": false,
    "count": 1
  }
]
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
- Window sizes and positions are not restored (apps open at their default size)

## License

MIT
