# Workspaces and Layout

Ananta is a **scrolling strip manager**, not a classic fixed grid. Workspaces contain columns, columns contain vertically stacked panes, and the strip is usually wider than your screen — so you scroll left and right to see more columns.

> 📸 **Screenshot coming here:** Three columns on a strip, with the viewport showing only part of them.
> 🎬 **Video coming here:** Columns sliding into view as you focus them.

## The model

```
strip (endless width)                    screen (your terminal)
[col A][ col B ][ col C ][ col D ... ]   <------ viewport ------>
```

* There are always **9 workspaces** (`alt+1` … `alt+9`).
* A **column** is a vertical stack of 1…N panes. Every pane in a column has the same width.
* Column width is stored as a **fraction of the screen** (default 0.5), so proportions survive resizes.
* The focused column gets a bright border and title. Inside a column, the focused pane receives your keystrokes.

## Focus navigation

| Press | What it does |
|---|---|
| `alt+h` / `alt+left` | Focus column left |
| `alt+l` / `alt+right` | Focus column right |
| `alt+j` / `alt+down` | Focus pane below |
| `alt+k` / `alt+up` | Focus pane above |
| `alt+home` | Focus first column |
| `alt+end` | Focus last column |

Clicking also focuses. The mouse wheel on a pane scrolls it; horizontal wheel focuses columns.

There are two scrolling modes (toggle with `alt+c`):

* **`fit`** (default, PaperWM style) — the strip glides just enough to reveal the focused column.
* **`center`** (niri-like) — the focused column stays in the exact middle.

Animation can be turned off with `animate = false` in `config.toml`.

## Stacks

A column with more than one pane is a **stack**. Its panes split the height evenly.

| Press | What it does |
|---|---|
| `alt+enter` | Open a new **column** to the right |
| `alt+s` | Open a new pane **below** the focused one (new stack entry) |
| `alt+,` | Stack the focused pane into the column to its left |
| `alt+.` | Pop the focused pane out into its own column |
| `alt+H` / `alt+L` | Move the focused column left / right |
| `alt+J` / `alt+K` | Move the focused pane down / up |

> 📸 **Screenshot coming here:** A column stacked with three panes.
> 🎬 **Video coming here:** Stacking panes, then popping one back out.

## Widths

| Press | What it does |
|---|---|
| `alt+r` | Cycle through preset widths (`column_widths`) |
| `alt+f` | Maximize the focused column, or restore |
| `alt+=` | Widen by `resize_step` (default 0.05) |
| `alt+-` | Narrow by `resize_step` |

Default presets: `0.33`, `0.5`, `0.66`, `1.0` (one third, half, two thirds, full).

Columns never get narrower than 12 cells, so layouts degrade gracefully on narrow terminals.

## Workspaces

There are always 9 workspaces.

| Press | What it does |
|---|---|
| `alt+1` … `alt+9` | Go to workspace N directly |
| `alt+pagedown` | Next workspace (including empty ones) |
| `alt+pageup` | Previous workspace |

`alt+1` never creates panes. Entering an empty workspace shows: *"empty workspace — press alt+enter to open a terminal"*.

> 📸 **Screenshot coming here:** The status bar showing workspace tabs.
> 🎬 **Video coming here:** Switching between workspaces with `alt+1`…`alt+9`.

## Overview (`alt+o`)

The overview zooms the whole layout out (default scale 0.3) and stacks all workspaces vertically with a small gap. It shows live-scaled **thumbnails** of the real pane content — the PTYs are never resized, only redrawn smaller.

| Press / action | What it does |
|---|---|
| `alt+o` | Toggle the overview |
| Mouse wheel / `k` / `j` | Move between workspaces |
| Horizontal wheel / `h` / `l` | Move between columns |
| Click a pane (or `enter`) | Zoom in and focus it |

> 📸 **Screenshot coming here:** The overview showing all workspaces with live thumbnails.
> 🎬 **Video coming here:** Using the overview to find and focus a pane.

## Geometry notes (for the curious)

* While a resize animation plays, apps are already reflowed to the target layout — exactly one reflow per resize.
* The status bar takes one row (top or bottom); the tile area excludes it.
* Narrow terminals clamp columns to a minimum of 12 cells.

---

**Next:** [Configuration](Configuration) explains how to change widths, scrolling mode, borders, and more.
