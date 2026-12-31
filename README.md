# Omarchy Dock Folders

iOS-style folder containers for the [Omarchy](https://omarchy.org/) dock. Group related apps—like all your browsers—into a single 2×2 tile that opens a popover on hover or click.

![Browsers folder open on the Omarchy dock](assets/browsers-folder.png)

## Features

- **2×2 container tile:** Shows a rounded preview of the first 4 app icons inside, with a running indicator dot whenever any app in the folder is open.
- **Grouped running windows:** Open apps inside a folder stay grouped under the folder tile instead of spawning duplicate icons on the dock.
- **Hover or click to open:**
  - Hover over a folder tile to peek at its apps (it stays open while your pointer moves onto the popup).
  - Click a folder tile to pin it open with full keyboard navigation (`Arrow` keys / `hjkl`, `Enter` or `Space` to open/focus, `Shift+Enter` for a new window, `Escape` to close).
  - Inside the popover: left-click opens/focuses, middle-click opens a new window, and right-click shows quick actions (*New window / Open*, *Move out to dock*, *Quit*).
- **Easy management right from the dock:**
  - Click a folder's title in the popover to rename it inline, or click **`+`** to search and toggle installed apps in/out.
  - Right-click a folder tile for *Open Folder*, *Rename Folder*, *Manage Apps…*, *Ungroup Folder*, or *Remove from Dock*.
  - Right-click any regular app icon to *Add to Folder ›* (existing folders or *New Folder…*).
  - Right-click the apps grid button for *New Folder*.
  - Drag folders along the dock to reorder them just like normal apps.
- **Live config watching:** Edits to `~/.config/omarchy/dock-folders.json` and `~/.config/omarchy/shell.json` reload automatically.

## Install

```bash
omarchy plugin add https://github.com/coastalnotes/omarchy-dock-folders.git
omarchy plugin disable omarchy.dock
omarchy plugin enable coastalnotes.dock-folders
omarchy restart shell
```

To switch back to the built-in Omarchy dock:

```bash
omarchy plugin disable coastalnotes.dock-folders
omarchy plugin enable omarchy.dock
omarchy restart shell
```

> **Note:** Because cloned service plugins aren't hot-reloaded like bar widgets, run `omarchy restart shell` after editing QML files. Changes to `dock-folders.json` and `shell.json` apply live.

## Configuration

Folders live in `~/.config/omarchy/dock-folders.json` (see [`dock-folders.example.json`](dock-folders.example.json)):

```json
{
  "folders": [
    {
      "id": "browsers",
      "name": "Browsers",
      "apps": [
        "firefox",
        "microsoft-edge",
        "brave-browser",
        "google-chrome"
      ]
    }
  ]
}
```

Then pin `"folder:browsers"` anywhere in `dock.pinned` in `~/.config/omarchy/shell.json`—or just right-click an app in the dock and pick **Add to Folder › New Folder…** to have it created automatically.

## IPC Commands

This plugin keeps the `omarchy.dock` IPC target so Omarchy's layout commands keep working:

- `omarchy-shell omarchy.dock openFolder <id>`
- `omarchy-shell omarchy.dock closeFolder`
- `omarchy-shell omarchy.dock toggleFolder <id>`
- `omarchy-shell omarchy.dock reloadFolders`

## Credits & License

Built on top of Omarchy's built-in `omarchy.dock` plugin (`omacom/omarchy`). Released under the MIT License—see [LICENSE](LICENSE).


## Dependencies

This plugin has no external dependencies to install separately. It runs as an Omarchy shell plugin cloned from the built-in `omarchy.dock` plugin.

## Removal

To switch back to the built-in Omarchy dock and remove Dock Folders:

```bash
omarchy plugin disable coastalnotes.dock-folders
omarchy plugin enable omarchy.dock
omarchy restart shell
omarchy plugin remove coastalnotes.dock-folders
```

You can also delete `~/.config/omarchy/dock-folders.json` if you no longer need your folder configuration.
