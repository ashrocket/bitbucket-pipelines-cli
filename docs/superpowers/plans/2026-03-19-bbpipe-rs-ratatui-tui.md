# bbpipe-rs ratatui TUI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the readline `explore` loop in `bbpipe-rs` with a full ratatui TUI supporting three switchable layouts (Overlay, HorizontalSplit, VerticalSplit).

**Architecture:** Split the current monolithic `src/main.rs` into four modules (`main.rs`, `api.rs`, `format.rs`, `tui.rs`), add `ratatui` + `crossterm` as dependencies, and implement the TUI in `tui.rs` using an immediate-mode render loop with a `ViewMode` enum that cycles on `v`.

**Tech Stack:** Rust 2024 edition, ratatui 0.29 (crossterm backend), crossterm 0.28, clap 4, ureq 2, serde/serde_json, time 0.3

**Cargo command:** `~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo`

---

## File Map

| File | Action | Responsibility |
|------|--------|----------------|
| `rust/Cargo.toml` | Modify | Add ratatui + crossterm deps |
| `rust/src/main.rs` | Modify | CLI entry point only — strip all logic except argument parsing and dispatch |
| `rust/src/api.rs` | Create | BitbucketClient, all data models, HTTP logic, `pipeline_summary_from_api`, `pipeline_step_from_api` |
| `rust/src/format.rs` | Create | `friendly_timestamp`, `friendly_duration`, `truncate`, `status_label`, `is_terminal` |
| `rust/src/tui.rs` | Create | App state, ViewMode enum, event loop, all draw functions |

---

## Task 1: Add ratatui + crossterm to Cargo.toml

**Files:**
- Modify: `rust/Cargo.toml`

- [ ] **Step 1: Add the two new dependencies**

Open `rust/Cargo.toml` and add to `[dependencies]`:

```toml
ratatui   = { version = "0.29", features = ["crossterm"] }
crossterm = "0.28"
```

The `features = ["crossterm"]` is required — without it `ratatui::backend::CrosstermBackend` is not compiled.

- [ ] **Step 2: Verify the dependency tree resolves**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo fetch
```

Expected: exits 0, no version conflicts printed.

---

## Task 2: Extract `format.rs`

**Files:**
- Create: `rust/src/format.rs`
- Modify: `rust/src/main.rs` (add `mod format;` and `use format::*;`)

- [ ] **Step 1: Create `rust/src/format.rs` with these functions moved verbatim from `main.rs`**

```rust
use time::format_description::well_known::Rfc3339;
use time::{OffsetDateTime, UtcOffset};

pub fn status_label(state: &str, result: &str) -> String {
    if state.eq_ignore_ascii_case("COMPLETED") {
        result.to_uppercase()
    } else {
        state.to_uppercase()
    }
}

pub fn is_terminal_state(state: &str, result: &str) -> bool {
    state.eq_ignore_ascii_case("COMPLETED")
        || matches!(
            result.to_uppercase().as_str(),
            "SUCCESSFUL" | "FAILED" | "ERROR" | "STOPPED" | "EXPIRED" | "CANCELLED"
        )
}

pub fn friendly_timestamp(value: Option<&str>) -> String {
    let Some(raw) = value else {
        return "-".to_string();
    };
    let Ok(parsed) = OffsetDateTime::parse(raw, &Rfc3339) else {
        return raw.chars().take(19).collect();
    };
    let offset = UtcOffset::current_local_offset().unwrap_or(UtcOffset::UTC);
    let local = parsed.to_offset(offset);
    match time::format_description::parse("[year]-[month]-[day] [hour]:[minute]:[second]") {
        Ok(fmt) => local.format(&fmt).unwrap_or_else(|_| raw.chars().take(19).collect()),
        Err(_) => raw.chars().take(19).collect(),
    }
}

pub fn friendly_duration(seconds: Option<i64>) -> String {
    let Some(total) = seconds else {
        return "-".to_string();
    };
    let hours = total / 3600;
    let minutes = (total % 3600) / 60;
    let secs = total % 60;
    if hours > 0 {
        format!("{hours}h {minutes}m {secs}s")
    } else if minutes > 0 {
        format!("{minutes}m {secs}s")
    } else {
        format!("{secs}s")
    }
}

pub fn truncate(value: &str, width: usize) -> String {
    if value.chars().count() <= width {
        return value.to_string();
    }
    value.chars().take(width.saturating_sub(1)).collect::<String>() + "…"
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn status_label_completed_returns_result() {
        assert_eq!(status_label("COMPLETED", "SUCCESSFUL"), "SUCCESSFUL");
    }

    #[test]
    fn status_label_in_progress_returns_state() {
        assert_eq!(status_label("IN_PROGRESS", ""), "IN_PROGRESS");
    }

    #[test]
    fn is_terminal_state_completed() {
        assert!(is_terminal_state("COMPLETED", "SUCCESSFUL"));
    }

    #[test]
    fn is_terminal_state_in_progress_is_false() {
        assert!(!is_terminal_state("IN_PROGRESS", "IN_PROGRESS"));
    }

    #[test]
    fn friendly_duration_minutes_and_seconds() {
        assert_eq!(friendly_duration(Some(125)), "2m 5s");
    }

    #[test]
    fn friendly_duration_hours() {
        assert_eq!(friendly_duration(Some(3661)), "1h 1m 1s");
    }

    #[test]
    fn friendly_duration_none() {
        assert_eq!(friendly_duration(None), "-");
    }

    #[test]
    fn truncate_short_string_unchanged() {
        assert_eq!(truncate("hello", 10), "hello");
    }

    #[test]
    fn truncate_long_string_adds_ellipsis() {
        let result = truncate("hello world", 8);
        assert!(result.ends_with('…'));
        assert!(result.chars().count() <= 8);
    }
}
```

- [ ] **Step 2: Run format.rs tests**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo test format:: --lib 2>&1
```

Expected: `test result: ok. 9 passed`

- [ ] **Step 3: Add `mod format;` to `main.rs` and remove the duplicated functions**

At the top of `main.rs` add:
```rust
mod format;
use format::{friendly_duration, friendly_timestamp, is_terminal_state, status_label, truncate};
```

Remove these functions from `main.rs`: `status_label`, `is_terminal` (rename call sites to `is_terminal_state`), `friendly_timestamp`, `friendly_duration`, `truncate`.

- [ ] **Step 4: Verify project still compiles**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build 2>&1
```

Expected: `Finished` with no errors.

- [ ] **Step 5: Commit**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
git add -A
git commit -m "refactor: extract format.rs with unit tests"
```

---

## Task 3: Extract `api.rs`

**Files:**
- Create: `rust/src/api.rs`
- Modify: `rust/src/main.rs`

- [ ] **Step 1: Create `rust/src/api.rs`**

Move these items verbatim from `main.rs` into `api.rs`, making them `pub`:

- `const API_ROOT`
- `const DEFAULT_LIMIT`
- `const DEFAULT_INTERVAL`
- Structs: `RepoRef`, `PipelineSummary`, `PipelineStep`, `PipelineDetail`
- API deserialization structs: `PipelineListResponse`, `StepsResponse`, `PipelineApi`, `PipelineStepApi`, `StateApi`, `ResultApi`, `TargetApi`, `CommitApi`
- `struct BitbucketClient` and its `impl` block
- Free functions: `pipeline_summary_from_api`, `pipeline_step_from_api`, `duration_between`, `resolve_repo`, `parse_repo`, `detect_repo_from_git`, `resolve_auth_token`, `expand_home`, `home_dir`, `extract_api_error`, `encode_base64`

Add `use crate::format::{friendly_duration, friendly_timestamp, status_label, truncate};` at the top of `api.rs` wherever needed (only `print_list` / `print_detail` use formatting — those stay in `main.rs` for now, so `api.rs` doesn't need format imports).

Add to `api.rs`:

```rust
use serde::de::DeserializeOwned;
use serde::{Deserialize, Serialize};
use std::fs;
use std::path::PathBuf;
use std::process::Command;
use std::time::Duration;
use time::format_description::well_known::Rfc3339;
use time::OffsetDateTime;
```

Add a unit test for `pipeline_summary_from_api` at the bottom of `api.rs`:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    fn mock_repo() -> RepoRef {
        RepoRef { owner: "owner".to_string(), name: "repo".to_string() }
    }

    fn mock_pipeline_api(build_number: u32, state: &str, result: Option<&str>) -> PipelineApi {
        PipelineApi {
            uuid: "{test-uuid}".to_string(),
            build_number,
            state: StateApi {
                name: state.to_string(),
                result: result.map(|r| ResultApi { name: r.to_string() }),
            },
            target: Some(TargetApi {
                ref_name: Some("main".to_string()),
                commit: Some(CommitApi {
                    hash: Some("abcdef1234567890".to_string()),
                }),
            }),
            created_on: Some("2026-03-19T10:00:00Z".to_string()),
            completed_on: Some("2026-03-19T10:04:12Z".to_string()),
        }
    }

    #[test]
    fn pipeline_summary_branch_and_commit() {
        let summary = pipeline_summary_from_api(&mock_repo(), mock_pipeline_api(42, "COMPLETED", Some("SUCCESSFUL")));
        assert_eq!(summary.branch, "main");
        assert_eq!(summary.commit, "abcdef123456"); // first 12 chars
        assert_eq!(summary.build_number, 42);
    }

    #[test]
    fn pipeline_summary_result_falls_back_to_state() {
        let summary = pipeline_summary_from_api(&mock_repo(), mock_pipeline_api(1, "IN_PROGRESS", None));
        assert_eq!(summary.result, "IN_PROGRESS");
    }

    #[test]
    fn pipeline_summary_url_format() {
        let summary = pipeline_summary_from_api(&mock_repo(), mock_pipeline_api(99, "COMPLETED", Some("SUCCESSFUL")));
        assert_eq!(summary.url, "https://bitbucket.org/owner/repo/pipelines/results/99");
    }
}
```

- [ ] **Step 2: Run api.rs tests**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo test api:: --lib 2>&1
```

Expected: `test result: ok. 3 passed`

- [ ] **Step 3: Update `main.rs`**

Add at top:
```rust
mod api;
mod format;
use api::{BitbucketClient, PipelineDetail, PipelineSummary, RepoRef, resolve_auth_token, resolve_repo};
use format::{friendly_duration, friendly_timestamp, status_label, truncate};
```

Remove all moved items from `main.rs`. The remaining `main.rs` should contain only:
- `fn main()` / `fn run()`
- `struct Cli` + `enum Commands` (clap)
- `fn print_list`, `fn print_detail`, `fn wait_for_enter`, `fn parse_build_arg` (output helpers)
- `fn explore_loop` (the old readline loop — will be replaced in Task 6)

- [ ] **Step 4: Build cleanly**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build 2>&1
```

Expected: `Finished` with no errors.

- [ ] **Step 5: Smoke test list command still works**

```bash
~/ashcode/bitbucket-pipelines-cli/rust/target/debug/bbpipe-rs --repo kureapp/kureapp-node list --limit 3 2>&1
```

Expected: prints a table with 3 pipeline rows.

- [ ] **Step 6: Commit**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
git add -A
git commit -m "refactor: extract api.rs, project compiles and list command works"
```

---

## Task 4: Create `tui.rs` skeleton — App state + ViewMode

**Files:**
- Create: `rust/src/tui.rs`
- Modify: `rust/src/main.rs`

- [ ] **Step 1: Create `rust/src/tui.rs` with App state and ViewMode**

```rust
use std::time::{Duration, Instant};
use crate::api::{BitbucketClient, PipelineDetail, PipelineSummary};

/// View layout mode. Named ViewMode to avoid shadowing ratatui::layout::Layout.
#[derive(Debug, Clone, PartialEq)]
pub enum ViewMode {
    Overlay,         // default: full list, detail as popup on Enter
    HorizontalSplit, // list top 60%, detail bottom 40%
    VerticalSplit,   // list left 35%, detail right 65%
}

impl ViewMode {
    pub fn next(&self) -> Self {
        match self {
            ViewMode::Overlay => ViewMode::HorizontalSplit,
            ViewMode::HorizontalSplit => ViewMode::VerticalSplit,
            ViewMode::VerticalSplit => ViewMode::Overlay,
        }
    }

    pub fn label(&self) -> &'static str {
        match self {
            ViewMode::Overlay => "overlay",
            ViewMode::HorizontalSplit => "horizontal",
            ViewMode::VerticalSplit => "vertical",
        }
    }
}

pub struct App {
    pub pipelines: Vec<PipelineSummary>,
    pub selected: usize,
    pub detail: Option<PipelineDetail>,
    pub branch: String,
    pub view: ViewMode,
    pub overlay_open: bool,
    pub watch_mode: bool,
    pub last_refresh: Instant,
    pub interval: Duration,
    pub limit: usize,
    pub message: String,
    pub loading: bool,
    pub branch_input: Option<String>,
    pub should_quit: bool,
}

impl App {
    pub fn new(limit: usize, interval: u64, branch: Option<String>) -> Self {
        App {
            pipelines: vec![],
            selected: 0,
            detail: None,
            branch: branch.unwrap_or_default(),
            view: ViewMode::Overlay,
            overlay_open: false,
            watch_mode: true,
            last_refresh: Instant::now() - Duration::from_secs(9999), // force immediate refresh
            interval: Duration::from_secs(interval),
            limit,
            message: "Loading...".to_string(),
            loading: true,
            branch_input: None,
            should_quit: false,
        }
    }
}

pub fn run_tui(
    _client: &BitbucketClient,
    _limit: usize,
    _interval: u64,
    _branch: Option<String>,
    _state: Option<String>,
    _result: Option<String>,
) -> Result<(), String> {
    // TODO: implement in Task 5
    Err("TUI not yet implemented".to_string())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn viewmode_cycles_correctly() {
        assert_eq!(ViewMode::Overlay.next(), ViewMode::HorizontalSplit);
        assert_eq!(ViewMode::HorizontalSplit.next(), ViewMode::VerticalSplit);
        assert_eq!(ViewMode::VerticalSplit.next(), ViewMode::Overlay);
    }

    #[test]
    fn viewmode_labels() {
        assert_eq!(ViewMode::Overlay.label(), "overlay");
        assert_eq!(ViewMode::HorizontalSplit.label(), "horizontal");
        assert_eq!(ViewMode::VerticalSplit.label(), "vertical");
    }

    #[test]
    fn app_new_defaults() {
        let app = App::new(20, 15, None);
        assert_eq!(app.view, ViewMode::Overlay);
        assert!(app.watch_mode);
        assert!(!app.should_quit);
        assert_eq!(app.limit, 20);
        assert!(app.loading);
    }
}
```

- [ ] **Step 2: Add `mod tui;` to `main.rs`**

Add at top of `main.rs`:
```rust
mod tui;
```

Replace the `Commands::Explore` arm in `run()` with:
```rust
Commands::Explore { limit, interval } => {
    if !std::io::IsTerminal::is_terminal(&std::io::stdout()) {
        return Err("bbpipe-rs: explore mode requires an interactive terminal".to_string());
    }
    tui::run_tui(&client, limit, interval, cli.branch, cli.state, cli.result)?;
}
```

- [ ] **Step 3: Run tui module tests**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo test tui:: --lib 2>&1
```

Expected: `test result: ok. 3 passed`

- [ ] **Step 4: Build cleanly**

```bash
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build 2>&1
```

Expected: `Finished` with no errors.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat: add tui.rs skeleton with App state, ViewMode, and unit tests"
```

---

## Task 5: Terminal setup, teardown, and panic hook

**Files:**
- Modify: `rust/src/tui.rs`

- [ ] **Step 1: Add terminal setup/teardown to `tui.rs`**

Add these imports at the top of `tui.rs`:

```rust
use std::io::{self, IsTerminal};
use crossterm::{
    event::{self, Event, KeyCode, KeyModifiers},
    execute,
    terminal::{disable_raw_mode, enable_raw_mode, EnterAlternateScreen, LeaveAlternateScreen},
};
use ratatui::{backend::CrosstermBackend, Terminal};
```

Add a terminal cleanup helper:

```rust
fn cleanup_terminal() {
    let _ = disable_raw_mode();
    let _ = execute!(io::stdout(), LeaveAlternateScreen);
}
```

Replace the `run_tui` stub with:

```rust
pub fn run_tui(
    client: &BitbucketClient,
    limit: usize,
    interval: u64,
    branch: Option<String>,
    state: Option<String>,
    result: Option<String>,
) -> Result<(), String> {
    // Install panic hook to restore terminal before printing panic message
    let original_hook = std::panic::take_hook();
    std::panic::set_hook(Box::new(move |info| {
        cleanup_terminal();
        original_hook(info);
    }));

    enable_raw_mode().map_err(|e| format!("Failed to enable raw mode: {e}"))?;
    execute!(io::stdout(), EnterAlternateScreen)
        .map_err(|e| format!("Failed to enter alternate screen: {e}"))?;

    let backend = CrosstermBackend::new(io::stdout());
    let mut terminal = Terminal::new(backend)
        .map_err(|e| format!("Failed to create terminal: {e}"))?;

    let mut app = App::new(limit, interval, branch);
    // TODO: pass state/result filters through App in Task 6

    let run_result = event_loop(&mut terminal, &mut app, client, state, result);

    cleanup_terminal();
    run_result
}

fn event_loop(
    terminal: &mut Terminal<CrosstermBackend<io::Stdout>>,
    app: &mut App,
    _client: &BitbucketClient,
    _state: Option<String>,
    _result: Option<String>,
) -> Result<(), String> {
    loop {
        terminal.draw(|frame| draw(frame, app))
            .map_err(|e| format!("Draw error: {e}"))?;

        if event::poll(Duration::from_millis(250))
            .map_err(|e| format!("Poll error: {e}"))?
        {
            match event::read().map_err(|e| format!("Read error: {e}"))? {
                Event::Key(key) => {
                    if key.code == KeyCode::Char('q')
                        || (key.code == KeyCode::Char('c') && key.modifiers.contains(KeyModifiers::CONTROL))
                    {
                        app.should_quit = true;
                    }
                }
                Event::Resize(_, _) => {}
                _ => {}
            }
        }

        if app.should_quit {
            break;
        }
    }
    Ok(())
}

fn draw(frame: &mut ratatui::Frame, app: &App) {
    use ratatui::widgets::{Block, Paragraph};
    use ratatui::text::Text;
    let text = Text::raw(format!("bbpipe-rs TUI — press q to quit\nview={}", app.view.label()));
    frame.render_widget(Paragraph::new(text).block(Block::bordered()), frame.area());
}
```

- [ ] **Step 2: Build and verify terminal setup compiles**

```bash
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build 2>&1
```

Expected: `Finished` — no errors.

- [ ] **Step 3: Smoke test — launch explore and quit with q**

```bash
~/ashcode/bitbucket-pipelines-cli/rust/target/debug/bbpipe-rs --repo kureapp/kureapp-node explore
```

Expected: enters alternate screen showing placeholder text, `q` exits cleanly, shell is intact (no raw mode residue).

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "feat: terminal setup/teardown with panic hook, stub draw"
```

---

## Task 6: Refresh logic + key handling skeleton

**Files:**
- Modify: `rust/src/tui.rs`

- [ ] **Step 1: Add `state`/`result` filter fields to `App`**

Add to `App` struct:
```rust
pub state_filter: Option<String>,
pub result_filter: Option<String>,
```

Update `App::new`:
```rust
pub fn new(limit: usize, interval: u64, branch: Option<String>) -> Self {
    App {
        // ... existing fields ...
        state_filter: None,
        result_filter: None,
    }
}
```

Update `run_tui` to set them after constructing `app`:
```rust
app.state_filter = state;
app.result_filter = result;
```

- [ ] **Step 2: Add `refresh` function**

```rust
fn refresh(app: &mut App, client: &BitbucketClient) {
    app.loading = true;
    match client.list_pipelines(
        app.limit,
        if app.branch.is_empty() { None } else { Some(&app.branch) },
        app.state_filter.as_deref(),
        app.result_filter.as_deref(),
    ) {
        Ok(pipelines) => {
            if app.selected >= pipelines.len() && !pipelines.is_empty() {
                app.selected = pipelines.len() - 1;
            }
            // Fetch detail for selected pipeline
            let detail = if !pipelines.is_empty() {
                client.get_pipeline(Some(pipelines[app.selected].build_number)).ok()
            } else {
                None
            };
            app.pipelines = pipelines;
            app.detail = detail;
            app.message = format!(
                "Loaded {} pipeline(s) · {}",
                app.pipelines.len(),
                chrono_now_hms()
            );
        }
        Err(e) => {
            app.message = format!("Error: {e}");
        }
    }
    app.last_refresh = Instant::now();
    app.loading = false;
}

fn chrono_now_hms() -> String {
    use std::time::{SystemTime, UNIX_EPOCH};
    let secs = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap_or_default()
        .as_secs();
    let h = (secs % 86400) / 3600;
    let m = (secs % 3600) / 60;
    let s = secs % 60;
    format!("{h:02}:{m:02}:{s:02}")
}
```

- [ ] **Step 3: Add full key handling and auto-refresh tick to `event_loop`**

Replace the minimal `event_loop` from Task 5 with:

```rust
fn event_loop(
    terminal: &mut Terminal<CrosstermBackend<io::Stdout>>,
    app: &mut App,
    client: &BitbucketClient,
    state: Option<String>,
    result: Option<String>,
) -> Result<(), String> {
    app.state_filter = state;
    app.result_filter = result;

    loop {
        // Auto-refresh tick
        if app.watch_mode && app.last_refresh.elapsed() >= app.interval {
            refresh(app, client);
        }

        terminal.draw(|frame| draw(frame, app))
            .map_err(|e| format!("Draw error: {e}"))?;

        if event::poll(Duration::from_millis(250))
            .map_err(|e| format!("Poll error: {e}"))?
        {
            match event::read().map_err(|e| format!("Read error: {e}"))? {
                Event::Key(key) => handle_key(app, client, key),
                Event::Resize(_, _) => {}
                _ => {}
            }
        }

        if app.should_quit {
            break;
        }
    }
    Ok(())
}

fn handle_key(app: &mut App, client: &BitbucketClient, key: event::KeyEvent) {
    use KeyCode::*;

    // Branch input mode intercepts most keys
    if let Some(ref mut input) = app.branch_input {
        match key.code {
            Enter => {
                app.branch = input.trim().to_string();
                app.branch_input = None;
                app.selected = 0;
                refresh(app, client);
            }
            Esc => {
                app.branch_input = None;
            }
            Backspace => { input.pop(); }
            Char(c) => { input.push(c); }
            _ => {}
        }
        return;
    }

    match key.code {
        Char('q') | Esc => {
            if app.overlay_open {
                app.overlay_open = false;
            } else {
                app.should_quit = true;
            }
        }
        Char('c') if key.modifiers.contains(event::KeyModifiers::CONTROL) => {
            app.should_quit = true;
        }
        Down | Char('j') => {
            if !app.pipelines.is_empty() {
                app.selected = (app.selected + 1).min(app.pipelines.len() - 1);
                app.detail = client.get_pipeline(Some(app.pipelines[app.selected].build_number)).ok();
                app.overlay_open = false;
            }
        }
        Up | Char('k') => {
            if app.selected > 0 {
                app.selected -= 1;
                app.detail = client.get_pipeline(Some(app.pipelines[app.selected].build_number)).ok();
                app.overlay_open = false;
            }
        }
        Char('v') => {
            app.view = app.view.next();
        }
        Char('r') => {
            refresh(app, client);
        }
        Char('w') => {
            app.watch_mode = !app.watch_mode;
            app.message = format!("Auto-refresh {}", if app.watch_mode { "on" } else { "off" });
        }
        Char('b') => {
            app.branch_input = Some(app.branch.clone());
        }
        Char('o') => {
            if let Some(ref detail) = app.detail {
                let _ = std::process::Command::new("open")
                    .arg(&detail.summary.url)
                    .status();
                app.message = format!("Opened {}", detail.summary.url);
            }
        }
        Enter | Right => {
            if matches!(app.view, ViewMode::Overlay) && app.detail.is_some() {
                app.overlay_open = true;
            }
        }
        Left => {
            app.overlay_open = false;
        }
        _ => {}
    }
}
```

- [ ] **Step 4: Build cleanly**

```bash
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build 2>&1
```

Expected: `Finished` — no errors.

- [ ] **Step 5: Smoke test — launch explore, verify pipelines load**

```bash
~/ashcode/bitbucket-pipelines-cli/rust/target/debug/bbpipe-rs --repo kureapp/kureapp-node explore
```

Expected: pipelines visible after first auto-refresh, `j`/`k` navigation works, `q` exits.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat: refresh loop, auto-refresh tick, full key handler"
```

---

## Task 7: Draw — Shared helpers + Overlay layout (ViewMode::Overlay)

**Files:**
- Modify: `rust/src/tui.rs`

This is the most visual task. All three draw paths share a title bar, hints bar, and status bar — extract those first, then implement the Overlay draw path.

- [ ] **Step 1: Add ratatui layout/widget imports to `tui.rs`**

```rust
use ratatui::{
    Frame,
    layout::{Constraint, Direction, Layout, Rect},
    style::{Color, Modifier, Style},
    text::{Line, Span, Text},
    widgets::{Block, BorderType, Borders, Clear, Paragraph, Row, Table, TableState},
};
use crate::format::{friendly_duration, friendly_timestamp, status_label, truncate};
```

- [ ] **Step 2: Add color helper**

```rust
fn status_color(label: &str) -> Color {
    match label {
        "SUCCESSFUL" => Color::Green,
        "FAILED" | "ERROR" => Color::Red,
        "IN_PROGRESS" | "PENDING" => Color::Yellow,
        "STOPPED" | "CANCELLED" | "EXPIRED" => Color::Cyan,
        _ => Color::White,
    }
}
```

- [ ] **Step 3: Add shared render helpers**

```rust
fn render_title(app: &App) -> Line<'static> {
    let auto = if app.watch_mode {
        format!("● {}s", app.interval.as_secs())
    } else {
        "○ off".to_string()
    };
    Line::from(vec![
        Span::styled("bbpipe explore  ", Style::default().add_modifier(Modifier::BOLD)),
        Span::raw(format!("repo={}  branch={}  [v] {}  {}",
            "?",  // repo slug passed in — add to App in step 4
            if app.branch.is_empty() { "all" } else { &app.branch },
            app.view.label(),
            auto,
        )),
    ])
}

fn render_hints(view: &ViewMode) -> Line<'static> {
    let base = "j/k move  v layout  r refresh  w auto  b branch  o open  q quit";
    let extra = match view {
        ViewMode::Overlay => "  Enter detail",
        _ => "",
    };
    Line::styled(format!("{base}{extra}"), Style::default().fg(Color::DarkGray))
}

fn render_status(app: &App) -> Line<'static> {
    if let Some(ref input) = app.branch_input {
        Line::from(vec![
            Span::styled("Branch filter: ", Style::default().fg(Color::Yellow)),
            Span::raw(format!("{input}_")),
        ])
    } else {
        Line::styled(app.message.clone(), Style::default().fg(Color::DarkGray))
    }
}

fn pipeline_rows(pipelines: &[PipelineSummary]) -> Vec<Row<'static>> {
    pipelines
        .iter()
        .map(|p| {
            let label = status_label(&p.state, &p.result);
            let color = status_color(&label);
            Row::new(vec![
                p.build_number.to_string(),
                label.clone(),
                truncate(&p.branch, 30),
                p.commit.clone(),
                friendly_duration(p.duration_seconds),
                friendly_timestamp(p.created_on.as_deref()),
            ])
            .style(Style::default().fg(color))
        })
        .collect()
}

fn detail_lines(detail: &PipelineDetail) -> Vec<Line<'static>> {
    let label = status_label(&detail.summary.state, &detail.summary.result);
    let color = status_color(&label);
    let mut lines = vec![
        Line::from(vec![
            Span::raw(format!("Build #{} ", detail.summary.build_number)),
            Span::styled(label, Style::default().fg(color).add_modifier(Modifier::BOLD)),
            Span::raw(format!("  branch={}", detail.summary.branch)),
        ]),
        Line::raw(format!(
            "Commit {}  created {}  duration {}",
            detail.summary.commit,
            friendly_timestamp(detail.summary.created_on.as_deref()),
            friendly_duration(detail.summary.duration_seconds),
        )),
        Line::styled("Steps:", Style::default().add_modifier(Modifier::UNDERLINED)),
    ];
    for step in &detail.steps {
        let slabel = status_label(&step.state, &step.result);
        let scolor = status_color(&slabel);
        lines.push(Line::from(vec![
            Span::styled(format!("  [{slabel}] "), Style::default().fg(scolor)),
            Span::raw(format!("{} — {}", step.name, friendly_duration(step.duration_seconds))),
        ]));
    }
    lines
}
```

- [ ] **Step 4: Add `repo_slug` to App, pass it from `run_tui`**

Add to `App` struct: `pub repo_slug: String,`
Set in `run_tui` after `App::new(...)`: `app.repo_slug = client.repo_slug();`
Add to `BitbucketClient` in `api.rs`: `pub fn repo_slug(&self) -> String { self.repo.slug() }`
Update `render_title` to use `app.repo_slug.as_str()` instead of `"?"`.

- [ ] **Step 5: Implement the three-pane frame for ViewMode::Overlay**

Replace the stub `draw` function:

```rust
fn draw(frame: &mut Frame, app: &App) {
    let outer = Layout::default()
        .direction(Direction::Vertical)
        .constraints([
            Constraint::Length(1), // title
            Constraint::Length(1), // hints
            Constraint::Min(0),    // content
            Constraint::Length(1), // status
        ])
        .split(frame.area());

    frame.render_widget(Paragraph::new(render_title(app)), outer[0]);
    frame.render_widget(Paragraph::new(render_hints(&app.view)), outer[1]);
    frame.render_widget(Paragraph::new(render_status(app)), outer[3]);

    match app.view {
        ViewMode::Overlay => draw_overlay(frame, app, outer[2]),
        ViewMode::HorizontalSplit => draw_horizontal(frame, app, outer[2]),
        ViewMode::VerticalSplit => draw_vertical(frame, app, outer[2]),
    }
}

fn draw_overlay(frame: &mut Frame, app: &App, area: Rect) {
    // Full-width pipeline table
    let rows = pipeline_rows(&app.pipelines);
    let mut table_state = TableState::default().with_selected(Some(app.selected));
    let table = Table::new(rows, [
        Constraint::Length(7),
        Constraint::Length(14),
        Constraint::Min(20),
        Constraint::Length(12),
        Constraint::Length(9),
        Constraint::Length(19),
    ])
    .header(Row::new(["Build", "Status", "Branch", "Commit", "Duration", "Created"])
        .style(Style::default().add_modifier(Modifier::UNDERLINED)))
    .highlight_style(Style::default().add_modifier(Modifier::REVERSED))
    .highlight_symbol("▶ ");

    frame.render_stateful_widget(table, area, &mut table_state);

    // Overlay popup if open
    if app.overlay_open {
        if let Some(ref detail) = app.detail {
            let popup_area = centered_rect(70, 60, area);
            frame.render_widget(Clear, popup_area);
            let label = status_label(&detail.summary.state, &detail.summary.result);
            let block = Block::default()
                .title(format!(" Build #{} — {label} ", detail.summary.build_number))
                .borders(Borders::ALL)
                .border_type(BorderType::Rounded)
                .border_style(Style::default().fg(Color::Blue));
            let inner = block.inner(popup_area);
            frame.render_widget(block, popup_area);

            let mut lines = detail_lines(detail);
            lines.push(Line::styled(
                "Esc/← close  o open in browser",
                Style::default().fg(Color::DarkGray),
            ));
            frame.render_widget(Paragraph::new(Text::from(lines)), inner);
        }
    }
}

/// Returns a centered Rect with given percentage width and height.
fn centered_rect(percent_x: u16, percent_y: u16, area: Rect) -> Rect {
    let layout = Layout::default()
        .direction(Direction::Vertical)
        .constraints([
            Constraint::Percentage((100 - percent_y) / 2),
            Constraint::Percentage(percent_y),
            Constraint::Percentage((100 - percent_y) / 2),
        ])
        .split(area);
    Layout::default()
        .direction(Direction::Horizontal)
        .constraints([
            Constraint::Percentage((100 - percent_x) / 2),
            Constraint::Percentage(percent_x),
            Constraint::Percentage((100 - percent_x) / 2),
        ])
        .split(layout[1])[1]
}
```

- [ ] **Step 6: Build and test Overlay layout manually**

```bash
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build 2>&1
~/ashcode/bitbucket-pipelines-cli/rust/target/debug/bbpipe-rs --repo kureapp/kureapp-node explore
```

Check:
- Pipeline list fills the screen
- `j`/`k` moves the highlighted row
- `Enter` opens a popup with steps
- `Esc` closes the popup
- `q` exits cleanly

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "feat: draw helpers + ViewMode::Overlay layout with popup detail"
```

---

## Task 8: Draw — HorizontalSplit and VerticalSplit layouts

**Files:**
- Modify: `rust/src/tui.rs`

- [ ] **Step 1: Implement `draw_horizontal`**

```rust
fn draw_horizontal(frame: &mut Frame, app: &App, area: Rect) {
    let panes = Layout::default()
        .direction(Direction::Vertical)
        .constraints([Constraint::Percentage(60), Constraint::Percentage(40)])
        .split(area);

    // Top: pipeline table
    let rows = pipeline_rows(&app.pipelines);
    let mut table_state = TableState::default().with_selected(Some(app.selected));
    let table = Table::new(rows, [
        Constraint::Length(7),
        Constraint::Length(14),
        Constraint::Min(20),
        Constraint::Length(12),
        Constraint::Length(9),
        Constraint::Length(19),
    ])
    .header(Row::new(["Build", "Status", "Branch", "Commit", "Duration", "Created"])
        .style(Style::default().add_modifier(Modifier::UNDERLINED)))
    .highlight_style(Style::default().add_modifier(Modifier::REVERSED))
    .highlight_symbol("▶ ")
    .block(Block::default().borders(Borders::BOTTOM));

    frame.render_stateful_widget(table, panes[0], &mut table_state);

    // Bottom: detail
    let detail_block = Block::default()
        .title(" Details ")
        .borders(Borders::ALL)
        .border_type(BorderType::Rounded);
    let detail_inner = detail_block.inner(panes[1]);
    frame.render_widget(detail_block, panes[1]);

    if let Some(ref detail) = app.detail {
        frame.render_widget(Paragraph::new(Text::from(detail_lines(detail))), detail_inner);
    } else {
        frame.render_widget(Paragraph::new("No pipeline selected."), detail_inner);
    }
}
```

- [ ] **Step 2: Implement `draw_vertical`**

```rust
fn draw_vertical(frame: &mut Frame, app: &App, area: Rect) {
    let panes = Layout::default()
        .direction(Direction::Horizontal)
        .constraints([Constraint::Percentage(35), Constraint::Percentage(65)])
        .split(area);

    // Left: compact list (build number + status only, branch truncated)
    let rows: Vec<Row> = app.pipelines.iter().map(|p| {
        let label = status_label(&p.state, &p.result);
        let color = status_color(&label);
        Row::new(vec![p.build_number.to_string(), truncate(&label, 10), truncate(&p.branch, 16)])
            .style(Style::default().fg(color))
    }).collect();

    let mut table_state = TableState::default().with_selected(Some(app.selected));
    let table = Table::new(rows, [
        Constraint::Length(6),
        Constraint::Length(10),
        Constraint::Min(8),
    ])
    .header(Row::new(["#", "Status", "Branch"])
        .style(Style::default().add_modifier(Modifier::UNDERLINED)))
    .highlight_style(Style::default().add_modifier(Modifier::REVERSED))
    .highlight_symbol("▶")
    .block(Block::default().borders(Borders::RIGHT));

    frame.render_stateful_widget(table, panes[0], &mut table_state);

    // Right: detail
    let detail_block = Block::default()
        .title(" Details ")
        .borders(Borders::ALL)
        .border_type(BorderType::Rounded);
    let detail_inner = detail_block.inner(panes[1]);
    frame.render_widget(detail_block, panes[1]);

    if let Some(ref detail) = app.detail {
        frame.render_widget(Paragraph::new(Text::from(detail_lines(detail))), detail_inner);
    } else {
        frame.render_widget(Paragraph::new("No pipeline selected."), detail_inner);
    }
}
```

- [ ] **Step 3: Build and test all three layouts**

```bash
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build 2>&1
~/ashcode/bitbucket-pipelines-cli/rust/target/debug/bbpipe-rs --repo kureapp/kureapp-node explore
```

Check:
- `v` cycles Overlay → HorizontalSplit → VerticalSplit → Overlay
- Title bar shows correct layout name on each cycle
- Detail pane updates when you move with `j`/`k`

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "feat: HorizontalSplit and VerticalSplit draw layouts"
```

---

## Task 9: Release build + README update

**Files:**
- Modify: `rust/README.md`

- [ ] **Step 1: Release build**

```bash
cd ~/ashcode/bitbucket-pipelines-cli/rust
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build --release 2>&1
```

Expected: `Finished release [optimized]`

- [ ] **Step 2: Run all tests**

```bash
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo test 2>&1
```

Expected: all tests pass.

- [ ] **Step 3: Full smoke test of all commands**

```bash
BIN=~/ashcode/bitbucket-pipelines-cli/rust/target/release/bbpipe-rs
$BIN --repo kureapp/kureapp-node list --limit 5
$BIN --repo kureapp/kureapp-node show
$BIN --repo kureapp/kureapp-node explore   # test all three layouts, open overlay, branch filter, quit
```

- [ ] **Step 4: Update `rust/README.md`**

```markdown
# bbpipe-rs

Rust port of `bbpipe` — monitor and explore Bitbucket pipelines from the terminal.

## Build

```bash
~/.rustup/toolchains/stable-aarch64-apple-darwin/bin/cargo build --release
```

Binary lands at `target/release/bbpipe-rs`.

## Usage

```bash
./target/release/bbpipe-rs --repo kureapp/kureapp-node list --limit 10
./target/release/bbpipe-rs --repo kureapp/kureapp-node show 1234
./target/release/bbpipe-rs --repo kureapp/kureapp-node watch 1234 --interval 10
./target/release/bbpipe-rs --repo kureapp/kureapp-node explore
```

## Interactive Explorer Keys

| Key | Action |
|-----|--------|
| `j` / `↓` | Move selection down |
| `k` / `↑` | Move selection up |
| `v` | Cycle layout (overlay → horizontal → vertical) |
| `Enter` / `→` | Open detail popup (overlay mode) |
| `Esc` / `←` | Close popup / quit |
| `r` | Refresh now |
| `w` | Toggle auto-refresh |
| `b` | Set branch filter |
| `o` | Open pipeline in browser |
| `q` | Quit |
```

- [ ] **Step 5: Final commit**

```bash
git add -A
git commit -m "feat: bbpipe-rs ratatui TUI complete — three layouts, cycle with v"
```
