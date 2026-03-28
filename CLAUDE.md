# CLAUDE.md - tuicr

This file provides guidance for AI assistants (Claude Code and similar tools) working on the tuicr codebase.

---

## Project Overview

**tuicr** is a Rust TUI (terminal UI) application for reviewing AI-generated diffs like a GitHub pull request, right from your terminal. It supports Git, Mercurial, and Jujutsu repositories.

- **Version:** 0.9.0
- **Edition:** Rust 2024
- **License:** MIT
- **Repository:** https://github.com/agavra/tuicr

---

## Development Commands

```bash
cargo build              # Debug build
cargo build --release    # Optimized release build
cargo run                # Run tuicr against current repo changes
cargo test               # Run all tests
cargo fmt                # Format code (required before CI passes)
cargo fmt --all --check  # Verify formatting (used in CI)
cargo clippy -- -D warnings  # Lint (warnings are errors in CI)
cargo check              # Fast syntax/type check
cargo install --path .   # Install locally from source
```

**The development workflow** (from CONTRIBUTING.md):
1. Make changes with an AI coding agent
2. Run `cargo run` to review the diff with tuicr itself (dogfooding is mandatory)
3. Export comments and feed them back to the agent
4. Repeat until satisfied, then open a PR

---

## Repository Structure

```
src/
├── main.rs              # Entry point, event loop, action dispatch
├── app.rs               # Application state (App struct, InputMode, etc.) - largest module
├── handler.rs           # Event handling and actions
├── error.rs             # Error types (TuicrError enum)
├── text_edit.rs         # Text editing utilities
├── update.rs            # Update checking
├── tuicrignore.rs       # .tuicrignore loader + diff file filtering (gitignore-style patterns)
│
├── config/
│   └── mod.rs           # User config loading (XDG on Unix, %APPDATA% on Windows)
│
├── model/
│   ├── mod.rs
│   ├── comment.rs       # Comment, CommentType (Note/Suggestion/Issue/Praise)
│   ├── diff_types.rs    # DiffFile, DiffHunk, DiffLine, FileStatus, LineOrigin
│   └── review.rs        # ReviewSession, FileReview (the persisted review state)
│
├── input/
│   ├── mod.rs
│   ├── keybindings.rs   # Action enum, map_key_to_action() for each InputMode
│   └── mode.rs          # InputMode enum definition
│
├── vcs/                 # VCS abstraction layer
│   ├── mod.rs           # detect_vcs(): auto-detect VCS (jj first, then git, then hg)
│   ├── traits.rs        # VcsBackend trait, VcsInfo, VcsType, CommitInfo
│   ├── diff_parser.rs   # Unified diff text parser (shared by hg/jj)
│   ├── git/             # Git backend (uses native git2 library, not diff_parser)
│   │   ├── mod.rs       # GitBackend: wraps git2 library
│   │   ├── repository.rs # CommitInfo, get_recent_commits()
│   │   ├── diff.rs      # get_working_tree_diff(), get_commit_range_diff()
│   │   └── context.rs   # fetch_context_lines() for gap expansion
│   ├── hg/
│   │   └── mod.rs       # HgBackend: uses hg CLI, parses with diff_parser::Hg
│   └── jj/
│       └── mod.rs       # JjBackend: uses jj CLI, parses with diff_parser::GitStyle
│
├── persistence/
│   ├── mod.rs
│   └── storage.rs       # save_session, load_session, find_session_for_repo
│
├── output/
│   ├── mod.rs
│   └── markdown.rs      # export_to_clipboard(): generate markdown, copy to clipboard
│
├── syntax/
│   └── mod.rs           # Syntax highlighting (syntect)
│
├── theme/
│   └── mod.rs           # Theme palette definitions + CLI theme parsing/resolution
│
└── ui/
    ├── mod.rs
    ├── app_layout.rs    # Main render function, layout organization
    ├── status_bar.rs    # Header, status bar, command line rendering
    ├── help_popup.rs    # Help overlay (? key)
    ├── comment_panel.rs # Comment input dialog, confirm dialog
    ├── styles.rs        # Color constants and style helper functions
    ├── file_list.rs     # File list panel
    └── diff_view.rs     # Diff view panel

skills/tuicr/            # Agent skill bundle (tmux integration for coding agents)
```

---

## Key Types

**`App`** (`src/app.rs`):
- Central application state
- Fields: `vcs` (Box<dyn VcsBackend>), `vcs_info`, `session`, `diff_files`, `input_mode`, scroll/cursor state
- Key methods: `scroll_down/up`, `next/prev_file`, `next/prev_hunk`, `go_to_source_line`, `toggle_reviewed`, `save_comment`

**`VcsBackend`** (`src/vcs/traits.rs`):
- Trait abstracting all VCS operations
- Methods: `info()`, `get_working_tree_diff()`, `fetch_context_lines()`, `get_recent_commits()`, `get_commit_range_diff()`
- Implementations: `GitBackend`, `HgBackend`, `JjBackend` (all always compiled)
- VCS auto-detection order: Jujutsu → Git → Mercurial

**`InputMode`** (`src/app.rs`):
- `Normal` - default navigation mode
- `Command` - after pressing `:`, vim-style commands
- `Comment` - typing a comment (Ctrl-S saves, Ctrl-C cancels)
- `Search` - after pressing `/`, search pattern entry
- `Help` - showing help popup
- `Confirm` - Y/N confirmation dialog
- `CommitSelect` - selecting commits to review
- `VisualSelect` - visual mode for range comments

**`ReviewSession`** (`src/model/review.rs`):
- Persisted review state with `files: HashMap<PathBuf, FileReview>`
- Each `FileReview` has: `reviewed: bool`, `file_comments: Vec<Comment>`, `line_comments: HashMap<u32, Vec<Comment>>`

**`Action`** (`src/input/keybindings.rs`):
- All possible user actions (ScrollDown, NextFile, ToggleReviewed, AddLineComment, etc.)
- `map_key_to_action(key, mode)` dispatches to the appropriate Action per mode

---

## Data Flow

1. **Startup**: Parse CLI args → load config from `~/.config/tuicr/config.toml` (or `%APPDATA%\tuicr\config.toml`) → resolve theme (`--theme` flag > config > system appearance > dark) → `App::new()` → `detect_vcs()` → filter diff files via `.tuicrignore` → enter commit selection mode
2. **Render**: `ui::render()` draws the TUI based on `App` state
3. **Input**: `crossterm` events → `map_key_to_action(key, mode)` → match on `Action` in main event loop
4. **Persistence**: `:w` calls `save_session()`, writes JSON to `~/.local/share/tuicr/reviews/`
5. **Reload diff**: `:e` re-runs VCS diff loading and reapplies `.tuicrignore` filtering
6. **Export**: `:clip` (alias `:export`) calls `export_to_clipboard()`, generating markdown and copying to clipboard; `--stdout` flag sends to stdout instead

---

## Architecture Patterns

**VCS abstraction**: All VCS backends implement `VcsBackend`. Git uses the `git2` library directly; Mercurial and Jujutsu spawn CLI subprocesses and share a unified diff text parser (`vcs/diff_parser.rs`).

**Modal input**: `InputMode` enum drives a state machine. Key mappings are mode-specific and live in `src/input/keybindings.rs`. Adding a new action requires updating both the `Action` enum and the key mapping.

**Infinite scroll rendering**: All diff lines for all files are rendered into one `Vec<Line>`, then sliced by `scroll_offset`. `AnnotatedLine` pre-computes metadata for O(1) cursor queries.

**Session persistence**: Reviews are saved as JSON files named by repo fingerprint + timestamp under `~/.local/share/tuicr/reviews/`. Sessions auto-expire after 7 days. `App::new()` calls `find_session_for_repo()` to restore previous state.

**Clipboard handling**: Priority order: tmux OSC52 → SSH OSC52 → system clipboard via `arboard`. This works in SSH sessions and tmux without native clipboard access.

**Theme system**: 10+ built-in themes. Resolution priority: `--theme` CLI flag → config file → system appearance mode → dark fallback.

---

## Configuration

Config file location:
- Unix: `~/.config/tuicr/config.toml` (or `$XDG_CONFIG_HOME/tuicr/config.toml`)
- Windows: `%APPDATA%\tuicr\config.toml`

Notable config keys (unknown keys emit startup warnings but don't fail):
- `show_file_list = false` — hide the file list panel on startup (toggle with `;e`)
- `diff_view = "side-by-side"` — default diff layout (toggle with `:diff`)
- `wrap = true` — enable line wrapping (toggle with `:set wrap!`)

---

## Testing

Tests use Rust's built-in `#[test]` and are in `#[cfg(test)]` modules within each source file.

CI installs Mercurial and Jujutsu before running `cargo test` to cover all VCS backends.

```bash
cargo test              # Run all tests
cargo test <module>     # Run tests in a specific module
```

Key test locations:
- `src/app.rs` — App logic, includes `TreeTestHarness`
- `src/vcs/diff_parser.rs` — Diff parsing
- `src/persistence/storage.rs` — Session save/load
- `src/model/comment.rs` — Comment handling
- `src/input/keybindings.rs` — Key mapping

---

## CI/CD

**`.github/workflows/ci.yml`** runs on every push/PR:
1. `cargo check`
2. `cargo fmt --all --check`
3. `cargo clippy -- -D warnings`
4. `cargo test` (with Mercurial and Jujutsu installed)

All four stages must pass. Clippy warnings are errors.

**Release process** (`.github/workflows/release.yml`):
- Triggered via workflow dispatch with `bump-patch`, `bump-minor`, or `bump-major`
- Creates a release PR with auto-generated CHANGELOG (via `git-cliff`)
- On merge: creates a git tag, publishes to crates.io, builds binaries for 5 targets

---

## Documentation Maintenance

When adding or changing user-facing features, update all relevant documentation:

| Document | Update when... |
|----------|---------------|
| `README.md` | Adding keybindings, `:*` commands, CLI flags, features, agent integration |
| `src/ui/help_popup.rs` | Adding or changing keybindings/commands (update `help_text` vector) |
| `AGENTS.md` | Changing module structure, key types, data flow, dependencies |
| `CLAUDE.md` | Changing development workflows, architecture, or conventions |

---

## Code Conventions

- `CamelCase` for types, traits, structs, enums
- `snake_case` for functions, variables, modules
- `UPPER_CASE` for constants
- Use `thiserror` for custom error types, `anyhow` for propagation
- Use `?` for error propagation throughout
- Derive `Debug`, `Clone`, `Serialize`, `Deserialize` where appropriate
- Tests live in `#[cfg(test)]` modules within the same file as the code they test
- Platform-specific code uses `#[cfg(target_os = ...)]` / `#[cfg(windows)]` conditionals

**Keep it simple**: tuicr is a focused tool, not a platform. Avoid adding configurability or abstraction beyond what the task requires.

---

## Handling tuicr Review Feedback

If a user provides tuicr review output, it will be a numbered Markdown list:

```markdown
Comment types: ISSUE (problems to fix), SUGGESTION (improvements), NOTE (observations), PRAISE (positive feedback)

1. **[ISSUE]** `src/auth.rs:42` - Magic number should be a named constant
2. **[SUGGESTION]** `src/api.rs` - Consider adding unit tests
3. **[NOTE]** `src/utils.rs:15` - Why was this approach chosen?
```

- **[ISSUE]**: Must fix before proceeding
- **[SUGGESTION]**: Consider implementing; explain if declining
- **[NOTE]**: Answer the question or acknowledge
- **[PRAISE]**: No action needed

Respond with a structured summary referencing comments by number (e.g., "Addressed #1 by...").
