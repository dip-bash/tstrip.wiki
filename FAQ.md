# FAQ

Friendly answers to common questions.

## Is ananta a tmux replacement?

Partly. Sessions (detach/reattach, `ls`, `kill`, the server/client split) work like tmux. Layouts do not: ananta has one endless scrolling strip per workspace, not a fixed split grid, and there are no "windows" tiled by ratios — you stack panes into columns and the strip scrolls.

## Why columns of panes instead of arbitrary splits?

With a scrolling-first design (like niri and PaperWM), every column is a fixed fraction of the screen width. That makes resizing and animation predictable. Vertical stacking inside a column gives you as many panes as you want.

## Can I use it over SSH?

Yes — that is what the session model is for. `ananta ls` shows all your sessions on the remote box. Detach with `alt+d`, close SSH, and come back later. The OSC 52 clipboard even crosses the SSH hop (see [Copy and Paste](Copy-and-Paste)).

## How many clients can be attached?

One at a time. A second attach "steals" the session and the first client exits with a notice — handy for moving between machines.

## Why is my pane dim or cursor-less after a bad disconnect?

The client terminal is exactly the size it reported. A broken resize (SSH window shrinking mid-session) makes the server resize all panes. Attach again in a correctly-sized terminal, or resize the window to force a `SIGWINCH`. See [Troubleshooting](Troubleshooting).

## Does the mouse respect my app?

Yes. Apps that enable mouse reporting get the raw events. Ananta's own drag-selection and scrolling only happen for apps that did not ask for the mouse. Hold `shift` to force ananta's selection at any time.

## What does the leader key get typed through?

A chord that matches nothing in `[keys]` (with no `prefix` set) is forwarded verbatim to the pane. Under `prefix`, an unmatched key after the prefix is also typed through; pressing the prefix chord while pending sends the literal key.

## Why does scrolling the wheel send arrows to my pager?

Full-screen apps that disabled mouse mode get arrow keys for the wheel, like a regular terminal. Alternate screens have no history for them, so the wheel becomes arrows. See [Scrollback](Scrollback).

## Where is the state? Is anything saved to disk?

There is no folder of persisted sessions. A session is only the daemon process plus its unix socket — everything (panes, emulators) lives in memory. Killing the machine loses it, like tmux without plugins.

## What about /proc and /sys?

Stat-widget sampling happens server-side in its own goroutines. Errors (full disks, etc.) are non-fatal.

## What is a good minimal config?

```toml
leader = "alt"

[bar]
right = ["time"]
```

Everything else returns to its default.

## Where does the name come from?

"Ananta" (Sanskrit) means "infinite" or "endless" — like the horizontal strip of columns your panes live on.

> 🎬 **Video coming here:** A rapid-fire round of the most-asked questions, answered live.
