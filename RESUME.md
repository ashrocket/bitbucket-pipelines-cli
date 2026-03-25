# bbpipe-rs TUI — Resume Session

## What We're Building

Replacing the readline `explore` loop in `bbpipe-rs` (Rust Bitbucket pipeline CLI) with a proper ratatui TUI. Three switchable layouts (Overlay, HorizontalSplit, VerticalSplit), cycled with `v`.

## Project Location

```
~/ashcode/bitbucket-pipelines-cli/rust/
```

Git repo is inside `rust/`. All work happens there.

Cargo command: `~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo`

## Spec & Plan

- **Spec:** `docs/superpowers/specs/2026-03-19-bbpipe-rs-ratatui-tui-design.md`
- **UX Brief:** `docs/superpowers/specs/2026-03-19-bbpipe-rs-ux-design-brief.md`
- **Plan:** `docs/superpowers/plans/2026-03-19-bbpipe-rs-ratatui-tui.md`

## Git State (as of sleep)

```
4d94468 feat: add tui.rs skeleton with App state, ViewMode, and unit tests
2edbfbb refactor: extract api.rs, project compiles and list command works
0e322ae refactor: extract format.rs with unit tests
f43c893 Add ratatui + crossterm dependencies for TUI
e67d2cc initial: bbpipe-rs Rust port with readline explore
```

## Tasks Completed ✅

- **Task 1** ✅ — Added ratatui 0.29 + crossterm 0.28 to Cargo.toml
- **Task 2** ✅ — Extracted format.rs (status_label, friendly_timestamp, friendly_duration, truncate, is_terminal_state + 9 unit tests)
- **Task 3** ✅ — Extracted api.rs (BitbucketClient, all data models, HTTP logic + 3 unit tests)
- **Task 4** ✅ — Created tui.rs skeleton (App struct, ViewMode enum, run_tui stub, 3 unit tests)

## Tasks Remaining 🔲

- **Task 5** 🔲 — Terminal setup, teardown, panic hook (implement run_tui() with raw mode, alternate screen, event loop, `q` to quit)
- **Task 6** 🔲 — Refresh logic + full key handler (refresh(), auto-refresh tick, j/k/v/r/w/b/o/Enter/Esc)
- **Task 7** 🔲 — Draw helpers + Overlay layout (ratatui widgets, status_color(), render_title(), draw_overlay() with popup)
- **Task 8** 🔲 — HorizontalSplit + VerticalSplit draw layouts
- **Task 9** 🔲 — Release build + README update

## Current src/ Layout

```
src/
  main.rs    — CLI parsing (clap), print_list, print_detail, explore_loop (old readline, to be replaced)
  api.rs     — BitbucketClient, PipelineSummary, PipelineDetail, PipelineStep, RepoRef, HTTP logic
  format.rs  — status_label, friendly_timestamp, friendly_duration, truncate, is_terminal_state
  tui.rs     — App struct, ViewMode enum, run_tui() stub (returns Err — not yet implemented)
```

## How to Resume

Tell Claude:

> "Resume bbpipe-rs TUI work. Project is at ~/ashcode/bitbucket-pipelines-cli/rust. Plan is at docs/superpowers/plans/2026-03-19-bbpipe-rs-ratatui-tui.md. Tasks 1-4 are done (committed). Resume from Task 5 using subagent-driven development."

## UX Brief Highlights (incorporate during Tasks 7-8)

Key polish from `docs/superpowers/specs/2026-03-19-bbpipe-rs-ux-design-brief.md`:
- Use `Color::Rgb` palette (not named terminal colors) — see Section 1
- Status icons: ✓ ✗ ⚡ ⬡ ⊘ ⌛ per status
- Braille spinner `⠋⠙⠹⠸⠼⠴⠦⠧` for IN_PROGRESS (spinner_frame counter on App)
- SELECTED_BG = `Color::Rgb(38, 42, 66)` instead of Modifier::REVERSED
- Overlay popup border color = status color of the build
- Refresh flash: status bar bg pulses ACCENT_BLUE for 400ms
- Relative timestamps in list ("42m ago"), absolute in detail pane
- Layout mode names: "focused" / "split" / "wide" in title bar
- Quit prints `bbpipe  ·  goodbye` to stdout after LeaveAlternateScreen
