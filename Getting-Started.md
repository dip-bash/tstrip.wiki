# Getting Started

Follow these steps to build, install, and run ananta for the first time.

## Step 1 — Download or build

### Option A: Install from a release (easiest)

```bash
curl -fsSL https://raw.githubusercontent.com/dip-bash/ananta/main/install.sh | bash
ananta --init
```

### Option B: Build from source

You need Go 1.22 or newer.

```bash
git clone https://github.com/<you>/ananta
cd ananta
go mod tidy
make build
```

This produces a file called `ananta` in the current folder.

<img src="https://github.com/user-attachments/assets/23ba3163-dfa8-4c3c-a702-3d7c7a679803" alt="welcome-ant" width="100%" />


## Step 2 — Create your config

Run:

```bash
./ananta --init
```

This writes two files to `~/.config/ananta/`:

* `config.toml` — your settings and key bindings
* `wallpaper.toml` — the program that draws behind your panes

You do not need to edit anything yet. The built-in defaults work great.

<img src="https://github.com/user-attachments/assets/d7b4614c-ff1f-4840-a39c-5574b43db250" alt="welcome-ant" width="100%" />

## Step 3 — Start ananta

```bash
./ananta
```

This opens session "main". The first time, it starts a background server and attaches to it. You will see an empty workspace.

<img width="100%" alt="empty-ant" src="https://github.com/user-attachments/assets/a563f09a-9897-4375-ba9d-e96f6a870f50" />


## Step 4 — Your first minutes inside ananta

The default leader key is **alt**. All shortcuts are written as `leader+<key>`, so `leader+enter` means `alt+enter`.

Try these right away:

| Press | What happens |
|---|---|
| `alt+enter` | Open a new pane (a new column) |
| `alt+s` | Stack a new pane below the focused one |
| `alt+h` / `alt+l` / `alt+j` / `alt+k` | Focus left / right / down / up |
| `alt+1` … `alt+9` | Switch to workspace 1 … 9 |
| `alt+o` | Open the overview (see all workspaces at once) |
| `alt+a` | Enter copy mode (vim-style selection) |
| `alt+d` | Detach — the session keeps running |
| `alt+Q` | Quit the session for good |


<img width="100%" alt="one-pane-ant" src="https://github.com/user-attachments/assets/fb06e0fe-464f-4031-bd8d-d3646ee38c22" />


### A tiny demo to try

Open a pane and run a command that keeps printing, so you can see scrollback in action:

1. `alt+enter` — open a new pane
2. Type `yes` and press Enter — the pane fills with `y` lines
3. `shift+pageup` — scroll back through the history
4. Type anything — you jump back to the live screen
5. `alt+d` — detach
6. Close your terminal
7. Reopen a terminal and run `./ananta` — your `yes` process is still running

<img width="100%" alt="scrollback-ant" src="https://github.com/user-attachments/assets/0a625fd7-4a46-4128-9a83-8a593f1425b9" />


## Step 5 — Detach and come back later

Detaching is the superpower of ananta. Your programs keep running on the server even when no terminal is attached.

```bash
# From inside ananta:
alt+d        # detach; close your terminal if you want

# Later, from any terminal:
./ananta            # attach to "main"
./ananta -s work    # attach to session "work"
./ananta ls         # list all live sessions
./ananta kill work  # end a session and everything in it
```
<img width="100%" alt="session-ls-ananta" src="https://github.com/user-attachments/assets/9a4ea9de-c38a-4362-b162-c47cb18da0c6" />


## Step 6 — Control ananta from outside

You can drive a running session from any shell or script. The program always goes in double quotes, as one argument:

```bash
ananta open "htop" -n 3 -w 0.33    # htop in workspace 3, one third width
ananta open "tail -f /var/log/syslog" --below
ananta open "make watch" -k        # keep focus where it is
ananta workspace 3                 # switch view
ananta focus left                  # move focus
ananta width 50%                   # resize focused column
ananta send -e "make test"         # type into a pane, press Enter after
ananta close                       # close the focused pane
ananta list                        # list panes
ananta action overview             # run any action by name
```

## Next steps

Now that you are up and running, dig deeper:

* [Key Bindings](Key-Bindings) — the full shortcut cheat sheet
* [Sessions](Sessions) — how the background server works
* [Workspaces and Layout](Workspaces-and-Layout) — columns, stacks, overview
* [Configuration](Configuration) — every option in `config.toml`

---

**Tip:** Press `alt+/` inside ananta to open a scrollable help overlay that shows *your* current key bindings.
