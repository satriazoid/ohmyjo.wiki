# ohmyjo Wiki

Welcome to the **ohmyjo** wiki! This is a comprehensive guide to the terminal, covering everything from installation and configuration to internals and design philosophy.

## Overview

**ohmyjo** is a **GPU-free, mouse-first terminal for Windows**, written in Go. It opens a native window, runs your shell in a **ConPTY**, parses the ANSI/VT stream itself, and draws every pixel with GDI. There is no browser engine, no webview, no HTML, and no JavaScript at runtime.

The project emphasizes **directness** and **determinism**: one renderer, no fallback paths; rows are derived, not stored; the emulator is pure and testable; and ConPTY sizes are always forwarded, never guessed.

---

## Features

- **Native Windows Terminal** – The entire surface is one `Format32bppArgb` DIB blitted into the window’s client area. Text is rendered with GDI’s `DrawTextW` from monospace font slots, on a grid the emulator lays out itself.
- **Frameless Window** – No caption; the tab strip doubles as the title bar. Dragging it moves the window. Minimise, maximise, and close buttons are drawn and hit-tested by the application.
- **Mouse-First Design** – Every affordance has a click target. Shortcuts exist and are configurable, but nothing *only* has a shortcut.
- **Tabs & Split Panes** – Create tabs, split panes right or down, drag dividers to resize, click to focus.
- **Side Panel** – Lists running sessions with state, lets you switch or kill them without touching the keyboard.
- **Live Configuration** – The config file is watched; changes to themes, fonts, scrollback, and keybindings apply without a restart.
- **Command History** – History is recorded as you type and seeded into each new shell.
- **Pure Emulator Core** – `internal/vt` has no Windows dependencies, enabling thorough unit testing.
- **Windows 10 and 11 (x64)** – Requires ConPTY, so older releases are unsupported.

---

## Requirements

- **Go 1.26 or newer** (`go.mod` declares `go 1.26`).
- **Windows 10 1809 or newer** – for ConPTY support.
- **Optional:** [`rsrc`](https://github.com/akavel/rsrc) – only needed to regenerate `rsrc.syso` from `assets/ohmyjo.ico` after icon changes. The generated `.syso` is committed, so an ordinary build does not need the tool.

---

## Build & Install

### Building from Source

Clone the repository and run:

```powershell
.\build.ps1
```

Or manually:

```powershell
go build -trimpath -ldflags '-H=windowsgui -s -w' -o ohmyjo.exe .
```

> **Note:** The linker flags are essential. Without `-H=windowsgui`, Go produces a console-subsystem executable, and Windows creates a console window beside your app – it looks like a second terminal, and startup logs go there instead of the log file.

### Keeping the Resource File Correct

`go build` links every `.syso` in the package directory. Keep **exactly one** `rsrc.syso` in the repository root. A second one causes a duplicate-resource link error.

### Running Tests & Checks

```powershell
gofmt -l internal/ main.go
go build ./...
go vet ./internal/...
go test ./internal/...
```

---

## Running

Execute the built binary:

```powershell
.\ohmyjo.exe
```

That’s it – no extra configuration is required. The terminal will detect available shells, create a default profile, and open a PowerShell (or your default) session.

---

## Configuration

The configuration file lives at `%AppData%\ohmyjo\config.json` (which is `os.UserConfigDir()/ohmyjo/config.json`). It is watched – saving it re-applies the theme, fonts, scrollback, and keybindings **live** without a restart. A `history.txt` file sits alongside it.

### Config Structure

```jsonc
{
  "version": 1,
  "appearance": {
    "theme": "dracula",
    "fontFamily": "Cascadia Mono",
    "fontSize": 14,
    "cursorBlink": true,
    "padding": 8
  },
  "behavior": {
    "defaultProfile": "powershell",
    "scrollback": 10000,
    "copyOnSelect": false,
    "rightClickPaste": true
  },
  "sidebar": {
    "visible": true,
    "side": "left",   // "left" or "right"
    "width": 260,
    "mode": "sessions"
  },
  "keybindings": {
    "newTab": "ctrl+shift+t",
    "splitRight": "alt+shift+d"
  }
}
```

### Keybindings Syntax

- Chords are written as `ctrl+shift+t`, `alt+arrowright`, `ctrl+comma`.
- Accepted names for special keys: `comma`, `equal`, `minus`, `space`, `plus`, `digit0`–`digit9`.
- **Note:** In a terminal, `ctrl+h` is usually Backspace, so history is bound to `ctrl+shift+h` by default.
- The shipped defaults are the whole binding table in `internal/config`. Any key omitted from `keybindings` keeps its default.

### Live Reload

The config watcher reapplies changes immediately:
- Theme and font changes repaint the screen.
- Scrollback size is updated for new output.
- New keybindings take effect instantly.

---

## Usage

### Tab Strip

- **Click a tab** to select it.
- **Click the `×`** on the active tab to close it.
- **Click `+`** to open a new tab.
- **Click the two small diagrams** next to `+` to split the focused pane *right* or *down*.
- **Pinned buttons** at the trailing edge (just inside the window buttons):
  - A small triangle hides/restores the tab bar.
  - A small square shows/hides the side panel (filled = panel visible, hollow = hidden).

> When the tab bar is hidden, the row still exists because it is the frameless window’s title bar. Dragging in that empty area moves the window. The pinned buttons keep their positions so you can always bring the bar back.

### Side Panel

- Lists all running sessions with their state.
- **Click a row** to bring that session forward (its tab becomes active, its pane gets focus, and a maximized sibling steps aside).
- **Click the `×`** on a row to end that session.
- The panel’s own `×` is anchored to the panel’s inner edge – it appears top-right when docked right, top-left when docked left.
- The panel **slides** rather than snapping and **floats over the panes** – opening it does not resize every shell.

### Panes

- **Drag a split’s divider** to resize.
- **Click a pane** to focus it (the focused pane of a split is outlined).
- **Selecting text** copies it when `copyOnSelect` is on.
- **Right-click** pastes when `rightClickPaste` is on.

### Tooling Scripts

- `scripts/make-icon.mjs` generates `assets/ohmyjo.ico`.
- `scripts/check-icon.mjs` decodes the icon back and asserts the mark matches the design. Run it after regenerating the icon – a stale or wrong icon is otherwise invisible until it reaches the taskbar.

---

## Architecture & Source Layout

The repository is split into focused packages:

| Package | Responsibility |
| --- | --- |
| `internal/vt` | The terminal emulator: ANSI/VT parser and screen state. No Windows dependencies, so unit tests are real. |
| `internal/ui` | The GDI layer: drawing surface, font slots, DPI handling, window message loop, input encoders. |
| `internal/session` | Shell processes: profile resolution, ConPTY attachment, reader goroutines, session registry. |
| `internal/app` | The application: view, tab/pane layout tree, key/mouse routing, side panel, window chrome. |
| `internal/profiles` | Shell discovery: which shells exist on this machine and whether each is usable. |
| `internal/config` | Config file parsing, defaults, and the live watcher. |
| `internal/history` | Command history recorded as you type, seeded into new shells. |

`main.go` wires the packages together and calls into `internal/app`.

---

## Design Notes & Philosophy

### One Renderer, No Fallback
Pane bounds, GDI clipping, and hit testing all derive from a single grid rectangle computed per layout pass. A pane does **not** have a drawn position separate from its clickable position – they cannot drift.

### Rows Are Derived, Not Stored
The panel’s rows, its close button, and the strip’s buttons are recomputed from the visible rectangle on every paint and hit test. A button stored as a rectangle is a button that stops working mid-slide.

### The Emulator Is Pure
`internal/vt` has zero Windows imports, so the parser and screen state can be tested without a window, an event loop, or a shell.

### ConPTY Sizes Are Forwarded, Never Guessed
A pane’s grid is resized first, and the result is reported to the shell. A shell that starts at the wrong width wraps its first output at the wrong column – so size forwarding is done precisely.

---

## Frequently Asked Questions

**Q: Can I use ohmyjo on Windows Server?**  
It requires ConPTY (available since Windows 10 1809), so any modern Windows Server should work.

**Q: Does it support GPU acceleration?**  
No. The project explicitly avoids GPU usage. It uses GDI for drawing, which is simple and reliable.

**Q: Can I change the theme without restarting?**  
Yes – save the config file and the theme will apply immediately.

**Q: Why is history bound to `ctrl+shift+h`?**  
Because `ctrl+h` sends a Backspace in most shells, so using it for history would be unintuitive.

**Q: How do I add a custom keybinding?**  
Add it to the `keybindings` object in your config. See the syntax above.

**Q: What shells are supported?**  
Any shell that works with ConPTY – PowerShell, cmd, WSL, Git Bash, etc. Profile discovery is automatic.

---

## Contributing

Contributions are welcome! The codebase is structured to be modular and testable. If you’re adding features, please:

- Run `gofmt` on all changed Go files.
- Ensure `go vet ./internal/...` passes.
- Add unit tests to `internal/vt` for any parser changes.
- Update the wiki if user-facing behavior changes.

---

## License

MIT License

---

*This wiki is based on the README and source structure of `ohmyjo`. For the latest information, always refer to the repository itself.*