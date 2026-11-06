# Welcome to ananta

**ananta** is a friendly, scrollable tiling terminal multiplexer written in Go. It keeps your terminal sessions alive in the background and arranges your panes in neat columns on one endless horizontal strip — like a window manager, but inside your terminal.

> 📸 **Screenshot coming here:** Ananta showing several panes in columns, with the status bar at the bottom.
> 🎬 **Video coming here:** A 30-second clip showing focus moving between columns and panes opening.

## What ananta does

* **Persistent sessions** — Start work, detach, close your terminal or drop SSH, and come back later. Everything keeps running.
* **Tiling columns** — Panes live in columns that slide smoothly into view when you focus them.
* **Animated** — Scrolling, zooming and resizing glide instead of jumping.
* **Overview mode** — See every workspace and every pane at once, zoomed out.
* **Copy mode** — Vim-style keyboard selection across your full scrollback history.
* **Status bar** — Built-in widgets (CPU, memory, time, battery…) plus your own shell commands.
* **Mouse support** — Click to focus, drag to select text inside a pane.

## Quick start (2 minutes)

```bash
git clone https://github.com/<you>/ananta
cd ananta
go mod tidy && make build
./ananta --init        # writes ~/.config/ananta/config.toml
./ananta               # opens session "main"
```

That is all. The default leader key is **alt**:
* `alt+enter` — open a new pane
* `alt+h/j/k/l` — move focus around
* `alt+d` — detach (keep working in the background)
* `alt+o` — open the overview

> 📸 **Screenshot coming here:** The first-run screen after `./ananta`, empty with a hint.
> 🎬 **Video coming here:** End-to-end: build, init, open a pane, move focus, detach.

## Where to go next

| If you want to… | Read |
|---|---|
| Install and run for the first time | [Getting Started](Getting-Started) |
| See every keyboard shortcut | [Key Bindings](Key-Bindings) |
| Understand detach / reattach | [Sessions](Sessions) |
| Learn columns, workspaces, overview | [Workspaces and Layout](Workspaces-and-Layout) |
| Edit `config.toml` | [Configuration](Configuration) |
| Customise the status bar | [Status Bar](Status-Bar) |
| Use scrollback history | [Scrollback](Scrollback) |
| Use vim-style copy mode | [Copy Mode](Copy-Mode) |
| Use the mouse and select text | [Mouse and Selection](Mouse-and-Selection) |
| Copy and paste between panes | [Copy and Paste](Copy-and-Paste) |
| Understand how it works inside | [Architecture](Architecture) |
| Answers to common questions | [FAQ](FAQ) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| What is planned / not yet done | [Roadmap and Limitations](Roadmap-and-Limitations) |

## Requirements

* Linux (macOS builds and runs too; system-stat widgets hide where `/proc` is missing)
* Go 1.22+ to build from source
* A terminal — foot, kitty, konsole, wezterm, ghostty and alacritty work best

> 📸 **Screenshot coming here:** Ananta running inside a modern terminal emulator.
> 🎬 **Video coming here:** Quick tour of the default layout and key shortcuts.

---

*The name "ananta" (Sanskrit) means "infinite" — like the endless strip of columns your panes live on.*
