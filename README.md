# Workspace Titles

![The title popup](docs/popup.png)

Every workspace gets a title. Switch workspace and a small card appears under the bar clock with its number and title, a pencil to rename it and a cross to close it. It closes by itself after 10 seconds.

- **Automatic titles**: a workspace without a custom title is named after its focused window ("Ghostty +1", "Google Chrome"), or by your default text when empty. It is never blank. Rename it and the name is yours; save an empty name to go back to automatic.
- **Cleared when empty**: when the last window of a workspace closes (or moves away), its custom title is cleared, and so are titles of workspaces found empty at startup. The workspace then falls back to an automatic title the next time it has windows. Renaming a workspace that has no windows keeps its title until windows come and go.
- **Rename**: click the title or the pencil, type, Enter to save, Esc to cancel. `SUPER + ALT + R` renames the current workspace without switching; right-click the bar button does the same.
- **Bar button** (a tag icon, centerEnd by default): click for all ten workspaces (click a row to switch, pencil to rename) and the settings below.

## Popup position

Put the popup where you want it: top (under the bar clock), bottom, left or right. Pick it in the bar button's settings panel.

![Top, bottom, left and right positions](docs/positions.png)

(The four-position image is an illustration built from a real capture of the popup.)

## Settings

Saved in `~/.config/omarchy/extensions/ws-title.json`:

| Setting | Default | |
|---|---|---|
| Show on workspace switch | on | turn the popup off entirely |
| Show | Number + title | `Number + title`, `Title`, or `Number only` |
| Seconds before it closes | 10 | 1 to 120 |
| Name new workspaces after their window | on | off: use the default text |
| Default text | `Workspace {n}` | `{n}` is the workspace number |
| Keep open while hovered | on | |
| Position | Top | `Top` (under the bar clock), `Bottom`, `Left` or `Right` (centred on that edge) |
| Gap below the bar / from the edge | 8 px | |

Titles are in `~/.local/state/ws-titles.json`.

## Install

Drop this folder into `~/.config/omarchy/plugins/gpappas.ws-title/`, then `omarchy plugin enable gpappas.ws-title`. The plugin offers once, by notification, to add the `SUPER + ALT + R` line to `~/.config/hypr/bindings.lua` (a backup is saved first); or run `setup.sh apply`.

## IPC

`omarchy-shell gpappas.ws-title show | rename | renameWs <n> | setTitle <n> <text> | hide`
