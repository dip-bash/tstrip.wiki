# Welcome to ananta

**ananta** is a friendly, scrollable tiling terminal multiplexer written in Go. It keeps your terminal sessions alive in the background and arranges your panes in neat columns on one endless horizontal strip — like a window manager, but inside your terminal.

<img src="https://github.com/user-attachments/assets/9adab221-6cbd-445f-85e9-23db34a96f3f" alt="welcome-ant" width="100%" />


[welcome-ant.webm](https://github.com/user-attachments/assets/19133bd9-32c3-4e54-b5ac-2ff1911008d7)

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

---

*The name "ananta" (Sanskrit) means "infinite" — like the endless strip of columns your panes live on.*
