# Open Notes Graph Highlight

An [Obsidian](https://obsidian.md) plugin that visually highlights currently open notes in the graph view.

> **About the code:** This plugin's code was written with [Claude](https://claude.ai) (Anthropic) and is curated by the author.

## Features

- **Color highlight** — open notes appear in a custom color
- **Size boost** — open notes are enlarged by a multiplier of your choice
- **Pulse** (optional) — open and pinned notes emit a soft pulsing halo in their highlight color
- **Dim other nodes** — non-open notes are faded out so open notes stand out
- **Highlight linked notes** (optional) — notes directly linked to an open/pinned note are tinted in the same color at reduced opacity, so you can spot neighbors without confusing them for open notes
- **Highlight edges** (optional) — edges connecting to an open/pinned note are tinted in that note's color, the same effect Obsidian applies when you hover a node in the graph
- **Workspace scope** (optional) — pick any saved workspace and highlight the notes *it* has open, without loading it and disturbing your current layout
- **In-graph control panel** — adjust color, size, and opacity directly in the graph view without opening settings

![Graph view with two open notes highlighted, their linked notes and edges tinted, and the in-graph control panel](https://raw.githubusercontent.com/4Cjyxbq25Cb/obsidian-open-notes-highlight/main/screenshot.png)

## Installation

### Via Community Plugins (recommended)

1. Open Obsidian Settings → Community Plugins
2. Disable Safe Mode if prompted
3. Click **Browse** and search for **Open Notes Graph Highlight**
4. Click **Install**, then **Enable**

### Manual installation

1. Download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/4Cjyxbq25Cb/obsidian-open-notes-highlight/releases/latest)
2. Create a folder `open-notes-graph-highlight` inside your vault's `.obsidian/plugins/` directory
3. Copy the three files into that folder
4. Reload Obsidian and enable the plugin in Settings → Community Plugins

## Usage

1. Open the **Graph View**
2. Open one or more notes in Obsidian
3. The open notes will immediately appear highlighted in the graph

A small **control panel** appears in the bottom-right corner of the graph view for quick adjustments.

## Settings

| Setting | Description | Default |
|---|---|---|
| **Scope** | Which notes count as open: all panels, the active panel only, or a saved workspace | `All panels` |
| **Workspace** | Which saved workspace to read (only shown in workspace scope) | active workspace |
| **Open note color** | Color used to highlight open notes | `#e06c75` (red) |
| **Pinned note color** | Color used to highlight pinned notes | `#61afef` (blue) |
| **Size multiplier** | How much larger open notes appear (1 = normal size) | `1` |
| **Pulse open notes** | Soft pulsing halo behind open and pinned notes | off |
| **Pulse strength** | How strong the halo is when a pulse starts (only shown while pulsing is on) | `0.6` |
| **Dim opacity** | Opacity of non-open nodes (0 = invisible, 1 = normal) | `1` |
| **Highlight linked notes** | Also tint notes directly linked to an open or pinned note | off |
| **Linked note opacity** | Opacity of those linked notes | `1` |
| **Highlight edges** | Tint edges that touch an open or pinned note | off |
| **Edge opacity** | Opacity of those edges | `1` |

All settings are also accessible directly in the graph view via the control panel.

### Workspace scope

With **Scope → Saved workspace**, the plugin reads the layout of a workspace saved
by Obsidian's **Workspaces** core plugin and highlights the notes stored in it.
The workspace is *not* loaded — your current layout, and the graph you are looking
at, stay exactly as they are. Notes pinned inside that workspace keep the pinned
color, just as they do in the live scopes.

This scope needs the **Workspaces** core plugin to be enabled
(Settings → Core plugins). If it is off, or no workspace has been saved yet, the
picker says so and no notes are highlighted.

## Compatibility

- Obsidian 1.4.0 and later
- Works on desktop and mobile

## License

MIT
