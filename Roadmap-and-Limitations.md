# Roadmap and Limitations

An honest list of what ananta cannot do yet, and what is planned. Pull requests are welcome.

## Known limitations today

| Limitation | What it means |
|---|---|
| **No double-width glyphs** (CJK, emoji) | Every rune counts as one cell. Text with CJK or emoji can look misaligned, and width math in the bar and help also counts runes. |
| **History is not re-wrapped on resize** | Old lines keep the width they had when captured. Widening shows extra space on the right instead of re-flowing words. |
| **One client per session** | A second attach displaces the first. There is no read-only observer mode yet. |
| **No bracketed paste emulation** | Multi-line paste works, but shells cannot distinguish it from typing. |
| **No insertion (IRM) mode** | Apps toggling mode 4 render imperfectly (rare). |
| **No session state on disk** | Everything is in memory. A server restart starts fresh from your shell. |
| **No screenshot/dump mode** | Panes render only to the attached client. There is no `capture-pane`-style text dump. |

## Planned

* wcwidth / wide-rune handling in the renderer and core.
* Line rewrap on pane resize.
* Multiple observers (read-only "spectator" attach).
* Sixel / image protocols — not on the list, but not ruled out either.
* Better copy-mode selection across wrapped lines.

## Notes if you want to contribute

* The action table (`config/actions.go`) is the cornerstone — the help screen is generated from it and keymaps validate against it.
* The emulator (`internal/vt`) is a vendored check-in. Keep changes conservative (upstream is unmaintained) and re-run the scrollback tests.
* Rendering lives on one goroutine. If you add live info sources for the bar, keep them notify-only (`m.dirty <- struct{}{}` + `default:`).

> 🎬 **Video coming here:** A quick tour of the codebase for new contributors.

---

Want to help? The contributing surface is deliberately small: mux actions, bar widgets, key parsing, and emulator fixes. See [Architecture](Architecture) for the map.
