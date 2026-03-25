# bbpipe-rs: ratatui TUI Explorer

**Date:** 2026-03-19
**Scope:** Replace the readline `explore` loop in `bbpipe-rs` with a full ratatui TUI

---

## Goal

The Rust port of `bbpipe` (`bbpipe-rs`) currently implements `explore` as a simple readline loop — a list is printed, you type commands, and it re-prints. The Python version has a proper curses TUI with keyboard navigation and a split-pane layout. This spec covers rebuilding the Rust `explore` command as a first-class TUI using `ratatui` + `crossterm`, with three switchable layouts and richer interaction than the Python version.

---

## Dependencies

Two new crates added to `Cargo.toml`:

```toml
ratatui   = { version = "0.29", features = ["crossterm"] }
crossterm = "0.28"
```

The `features = ["crossterm"]` flag is required — without it `ratatui::backend::CrosstermBackend` is not compiled in.

Existing deps (`clap`, `serde`, `serde_json`, `time`, `ureq`) are unchanged.

---

## Module Structure

The current single `src/main.rs` (724 lines) is split into four focused modules:

```
src/
  main.rs      — CLI parsing (clap), entry point, wires modules
  api.rs       — BitbucketClient, data models, HTTP request logic
  format.rs    — timestamp, duration, truncate formatting helpers
  tui.rs       — ratatui App state, event loop, all draw functions
```

The `list`, `show`, and `watch` commands are moved to `main.rs` as thin call-throughs to `api.rs` — no behaviour changes.

---

## App State

Defined in `tui.rs`:

```rust
struct App {
    pipelines: Vec<PipelineSummary>,
    selected: usize,
    detail: Option<PipelineDetail>,
    branch: String,
    view: ViewMode,
    overlay_open: bool,   // ViewMode::Overlay only — detail popup visible
    watch_mode: bool,
    last_refresh: Instant,
    interval: Duration,
    limit: usize,          // propagated from --limit CLI arg
    message: String,
    loading: bool,
    branch_input: Option<String>,  // Some(_) while user is typing branch filter
    should_quit: bool,
}

// Named ViewMode to avoid shadowing ratatui::layout::Layout in tui.rs
enum ViewMode {
    HorizontalSplit,  // list top 60%, detail bottom 40%
    VerticalSplit,    // list left 35%, detail right 65%
    Overlay,          // full list, detail as popup on Enter
}
```

`ViewMode::Overlay` is the startup default. `limit` is carried in from the `Commands::Explore { limit }` CLI arg and used in every `list_pipelines` call inside `refresh()`.

---

## Key Bindings

| Key | Action |
|-----|--------|
| `j` / `↓` | Move selection down |
| `k` / `↑` | Move selection up |
| `v` | Cycle view: Overlay → HorizontalSplit → VerticalSplit → Overlay |
| `r` | Force refresh now |
| `w` | Toggle auto-refresh on/off |
| `b` | Enter branch filter (inline input in status bar) |
| `Enter` / `→` | Open detail overlay (ViewMode::Overlay only) |
| `Esc` / `←` | Close overlay; or quit if no overlay open |
| `o` | Open selected pipeline URL in browser (`open` command) |
| `q` | Quit |

While `branch_input` is `Some(_)`, all keys except `Enter` (confirm) and `Esc` (cancel) feed into the input string.

---

## Layouts

### A — HorizontalSplit

```
┌─ title bar ──────────────────────────────────────────────────┐
│ bbpipe explore  repo=owner/repo  branch=all  [v] horizontal  │
├─ hints ───────────────────────────────────────────────────────┤
│ j/k move  v layout  r refresh  w auto-refresh  b branch  ...  │
├─ pipeline list (top ~60%) ────────────────────────────────────┤
│  Build   Status          Branch               Commit   ...    │
│ ▶ 1842   SUCCESSFUL      development          a3f9c2d  ...    │  ← selected row highlighted
│   1841   FAILED          feature/auth-fix     7c1a4b8  ...    │
│   ...                                                         │
├─ detail pane (bottom ~40%) ───────────────────────────────────┤
│ Build #1842  SUCCESSFUL  branch=development  commit=a3f9c2d   │
│ Created 2026-03-19 17:42  Duration 4m 12s                     │
│ Steps:                                                        │
│   ✓ install & cache       [SUCCESSFUL]  1m 04s               │
│   ✓ lint & typecheck      [SUCCESSFUL]  0m 48s               │
│   ✓ build & deploy        [SUCCESSFUL]  2m 20s               │
└─ status bar ─────────────────────────────────────────────────┘
│ Loaded 20 pipelines · 17:46:18 · ● auto-refresh on           │
```

### B — VerticalSplit

```
┌─ title ──────────────────────────────────────────────────────┐
├─ hints ───────────────────────────────────────────────────────┤
├─ list (35%) ─────────┬─ detail (65%) ───────────────────────┤
│ Build  Status        │ Build #1842  SUCCESSFUL               │
│ ▶1842  SUCCESSFUL    │ Branch:   development                 │
│  1841  FAILED        │ Commit:   a3f9c2d1e8b4                │
│  1840  SUCCESSFUL    │ Duration: 4m 12s                      │
│  ...                 │ Steps:                                │
│                      │   ✓ install & cache   1m 04s          │
│                      │   ✓ lint & typecheck  0m 48s          │
│                      │   ✓ build & deploy    2m 20s          │
└──────────────────────┴───────────────────────────────────────┘
│ status bar                                                    │
```

### C — Overlay (default)

```
┌─ title ──────────────────────────────────────────────────────┐
├─ hints ───────────────────────────────────────────────────────┤
├─ full pipeline list (maximum rows) ───────────────────────────┤
│  Build   Status          Branch               Commit   ...    │
│ ▶ 1842   SUCCESSFUL      development          a3f9c2d  ...    │
│   1841   FAILED          feature/auth-fix     7c1a4b8  ...    │
│   1840   SUCCESSFUL      master               f2d8a7c  ...    │
│   ...                                                         │
│   ┌─ Build #1842 — SUCCESSFUL ─────────────────────────┐    │
│   │ Branch: development  ·  Commit: a3f9c2d1e8b4        │    │
│   │ Duration: 4m 12s  ·  2026-03-19 17:42 → 17:46       │    │
│   │ Steps:                                               │    │
│   │   ✓ install & cache   [SUCCESSFUL]  1m 04s           │    │
│   │   ✓ lint & typecheck  [SUCCESSFUL]  0m 48s           │    │
│   │   ✓ build & deploy    [SUCCESSFUL]  2m 20s           │    │
│   │ Esc/← close  o open in browser                       │    │
│   └──────────────────────────────────────────────────────┘    │
└─ status bar ─────────────────────────────────────────────────┘
```

The overlay is rendered using ratatui's `Clear` widget + a centered `Block`. It appears only when `overlay_open == true`. In `HorizontalSplit` and `VerticalSplit` view modes, the detail pane is always visible — `Enter`/`→` has no effect.

---

## Event Loop

Before entering the loop, a panic hook must be installed to restore terminal state if a panic occurs during an API call or render:

```rust
let original_hook = std::panic::take_hook();
std::panic::set_hook(Box::new(move |info| {
    let _ = crossterm::terminal::disable_raw_mode();
    let _ = crossterm::execute!(
        std::io::stdout(),
        crossterm::terminal::LeaveAlternateScreen
    );
    original_hook(info);
}));
```

Normal exit (q / Esc) must also call `disable_raw_mode()` and `LeaveAlternateScreen` before returning.

```rust
loop {
    terminal.draw(|frame| draw(frame, &app))?;

    if crossterm::event::poll(Duration::from_millis(250))? {
        match crossterm::event::read()? {
            Event::Key(key) => handle_key(&mut app, key),
            Event::Resize(_, _) => {}   // ratatui redraws automatically
            _ => {}
        }
    }

    // auto-refresh tick
    if app.watch_mode && app.last_refresh.elapsed() >= app.interval {
        refresh(&mut app, &client);
    }

    if app.should_quit { break; }
}
```

API calls during refresh happen synchronously on the main thread (same as Python version). The 250ms poll timeout keeps the UI responsive without burning CPU.

---

## Title Bar Layout Indicator

The title bar always shows the current layout name:

```
bbpipe explore  repo=kureapp/kureapp-node  branch=all  [v] overlay  ● auto 15s
```

`[v]` is a visual hint that `v` cycles the layout. The indicator updates immediately on keypress.

---

## Branch Input

When `b` is pressed, `branch_input` becomes `Some(String::new())`. The status bar is replaced with:

```
Branch filter: development_
```

All printable keys append to the string. `Backspace` deletes last char. `Enter` confirms (sets `app.branch`, clears input, triggers refresh). `Esc` cancels.

---

## Non-TTY Fallback

If `stdout` is not a terminal, `explore` prints an error and exits with code 1:

```
bbpipe-rs: explore mode requires an interactive terminal
```

This matches the Python version's behaviour.

---

## Out of Scope

- Step log streaming (fetch step log text from Bitbucket API) — deferred
- Mouse support — deferred
- Multiple repo tabs — deferred
- Config file for defaults (interval, layout, branch) — deferred
