# Key Bindings

Ananta is controlled mostly with the keyboard. Every shortcut is a **chord**: a modifier key plus another key, written like `leader+enter`.

By default the leader key is **alt**, so `leader+enter` means `alt+enter`. You can change the leader in `config.toml` (see [Configuration](Configuration)).

> 🎬 **Video coming here:** A quick tour of the most-used shortcuts.

## The most important shortcuts (leader = alt)

| Press | What it does |
|---|---|
| `alt+enter` | Open a new pane (new column to the right) |
| `alt+s` | Stack a new pane below the focused one |
| `alt+w` | Close the focused pane |
| `alt+h` / `alt+l` / `alt+j` / `alt+k` | Focus column left / right / pane down / pane up |
| `alt+arrows` | Same as `h`/`l`/`j`/`k` (left/right/down/up) |
| `alt+1` … `alt+9` | Go to workspace 1 … 9 |
| `alt+o` | Open the overview (see all workspaces at once) |
| `alt+a` | Enter copy mode (select text with the keyboard) |
| `alt+b` | Show or hide the status bar |
| `alt+/` | Open the help overlay (shows your live bindings) |
| `alt+d` | Detach (session keeps running in the background) |
| `alt+Q` | Quit the session for good |

> 📸 **Screenshot coming here:** The help overlay opened with `alt+/`.
> 🎬 **Video coming here:** Using the shortcuts above, one by one.

## Moving and rearranging

| Press | What it does |
|---|---|
| `alt+H` / `alt+L` | Move the focused column left / right |
| `alt+J` / `alt+K` | Move the focused pane down / up in its stack |
| `alt+,` | Stack the focused pane into the column to its left |
| `alt+.` | Pop the focused pane out into its own column |
| `alt+home` | Focus the first column |
| `alt+end` | Focus the last column |

## Resizing columns

| Press | What it does |
|---|---|
| `alt+r` | Cycle through preset widths |
| `alt+f` | Maximize the focused column (or restore it) |
| `alt+=` | Widen the focused column |
| `alt+-` | Narrow the focused column |
| `alt+c` | Toggle between "fit" and "centered" scrolling |

## Workspaces

There are always 9 workspaces (`alt+1` … `alt+9`).

| Press | What it does |
|---|---|
| `alt+pagedown` | Next workspace |
| `alt+pageup` | Previous workspace |
| `alt+!` … `alt+(` | Move the focused pane to workspace 1 … 9 |

> 📸 **Screenshot coming here:** The overview showing all 9 workspaces stacked.
> 🎬 **Video coming here:** Moving panes between workspaces.

## Copy mode (`alt+a`)

Copy mode turns your pane into a vim-style text browser over the whole screen and scrollback history.

| Press | What it does |
|---|---|
| `h j k l` | Move the cursor by cells |
| `w b e` | Move by word |
| `0 ^ $` | Start of line / first non-blank / last non-blank |
| `gg` `G` | Top of history / last row |
| `H M L` | Top / middle / last of the visible screen |
| `{` `}` | Previous / next paragraph |
| `ctrl+u` / `ctrl+d` | Half page up / down |
| `ctrl+b` / `ctrl+f` | Page up / down |
| `v` | Start character-wise selection |
| `V` | Start line-wise selection |
| `ctrl+v` | Start block selection |
| `o` | Swap the two ends of the selection |
| `y` | Copy the selection |
| `Enter` | Copy and leave copy mode |
| `Esc` | Leave without copying |

Counts work too: `3j` moves down 3 cells, `5w` moves 5 words.

> 📸 **Screenshot coming here:** Copy mode with a selection active and the bar showing the selection type.
> 🎬 **Video coming here:** Selecting and copying text in copy mode.

## Mouse

| Action | What it does |
|---|---|
| Click inside a pane | Focus that pane |
| Drag inside a pane | Select text (released copies it) |
| Mouse wheel over a pane | Scroll its history |
| Click in the overview | Focus and center that pane |
| Hold `shift` + click | Force ananta's selection over an app that owns the mouse |

See [Mouse and Selection](Mouse-and-Selection) for details.

> 📸 **Screenshot coming here:** A drag selection inside a pane being copied.
> 🎬 **Video coming here:** Mouse focus, drag selection, and wheel scrolling.

## Changing the bindings

All bindings live in `[keys]` of `~/.config/ananta/config.toml`:

```toml
[keys]
"leader+h" = "focus_left"        # change freely
"alt+1"    = "goto_workspace 1"  # exact chord, ignores the leader
"leader+w" = "none"              # remove this default binding
```

The first word after `=` is the action name. Everything after the first space is its argument.

Press `alt+/` inside ananta to see a scrollable help overlay generated from **your** live config — including any bindings you added or removed.

> 📸 **Screenshot coming here:** A custom `config.toml` with rebound keys.
> 🎬 **Video coming here:** Changing a key binding in `config.toml` and seeing it take effect.

---

**Tip:** If a shortcut seems to do nothing, it may be forwarded to the program running inside the pane instead. Apps like vim or htop that ask for the mouse receive mouse events themselves; hold `shift` to force ananta's own selection.
