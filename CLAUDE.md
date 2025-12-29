# CLAUDE.md - AI Assistant Guide for OpenAI Codex CLI

This document provides comprehensive guidance for AI assistants (including Claude, ChatGPT, and other coding agents) working on the OpenAI Codex CLI codebase.

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Development Setup](#development-setup)
- [Code Conventions](#code-conventions)
- [Testing Strategy](#testing-strategy)
- [Git Workflow](#git-workflow)
- [CI/CD Pipeline](#cicd-pipeline)
- [Release Process](#release-process)
- [Key Architectural Patterns](#key-architectural-patterns)
- [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Overview

**OpenAI Codex CLI** is a local coding agent that helps developers with software engineering tasks. It's an experimental CLI tool that combines:

- A **Rust backend** (`codex-rs/`) - Core business logic, TUI, and CLI implementation
- A **TypeScript wrapper** (`codex-cli/`) - npm distribution and legacy components
- Support for multiple LLM providers (OpenAI, ChatGPT, Azure, Ollama, etc.)
- Sandboxing capabilities for safe code execution (macOS Seatbelt, Linux Landlock/seccomp)
- Model Context Protocol (MCP) client and server support

### Key Features

- Interactive TUI built with [Ratatui](https://ratatui.rs/)
- Non-interactive mode (`codex exec`) for automation/CI
- Configurable sandbox policies (`read-only`, `workspace-write`, `danger-full-access`)
- File search with fuzzy matching (`@` trigger)
- Rich configuration via TOML (`~/.codex/config.toml`)
- Project-specific guidance via `AGENTS.md` files

---

## Repository Structure

```
codex/
├── codex-rs/                  # Rust workspace (primary implementation)
│   ├── core/                  # Business logic (main crate)
│   ├── tui/                   # Interactive TUI (Ratatui-based)
│   ├── exec/                  # Non-interactive/headless CLI
│   ├── cli/                   # Main CLI binary that combines TUI/exec
│   ├── protocol/              # Communication protocol definitions
│   ├── mcp-client/            # MCP client implementation
│   ├── mcp-server/            # MCP server implementation
│   ├── mcp-types/             # MCP type definitions
│   ├── file-search/           # File fuzzy search implementation
│   ├── linux-sandbox/         # Linux sandboxing (Landlock/seccomp)
│   ├── execpolicy/            # Execution policy management
│   ├── apply-patch/           # Patch application tool
│   ├── chatgpt/               # ChatGPT authentication
│   ├── login/                 # Login flow implementation
│   ├── ollama/                # Ollama integration
│   ├── common/                # Shared utilities
│   ├── ansi-escape/           # ANSI escape sequence handling
│   ├── arg0/                  # arg0/arg1 dispatch system
│   ├── protocol-ts/           # TypeScript protocol bindings
│   ├── Cargo.toml             # Workspace manifest
│   ├── justfile               # Task runner commands
│   ├── config.md              # Configuration documentation
│   ├── rustfmt.toml           # Formatting configuration
│   └── clippy.toml            # Linting configuration
├── codex-cli/                 # TypeScript/npm wrapper
│   ├── bin/                   # CLI entry points
│   ├── scripts/               # Build/deployment scripts
│   └── package.json           # npm package manifest
├── .github/
│   ├── workflows/             # CI/CD workflows
│   │   ├── rust-ci.yml        # Rust build/test/lint
│   │   ├── rust-release.yml   # Release automation
│   │   └── codex.yml          # Codex-specific workflows
│   └── codex/                 # Codex-specific GitHub config
├── docs/                      # Documentation
│   ├── release_management.md  # Release process
│   └── CLA.md                 # Contributor License Agreement
├── AGENTS.md                  # AI assistant guidance (Rust-specific)
├── README.md                  # User-facing documentation
├── PNPM.md                    # pnpm migration guide
├── package.json               # Root monorepo config
└── pnpm-workspace.yaml        # pnpm workspace config
```

### Key Directories

- **`codex-rs/core/`**: The heart of Codex - contains all business logic
- **`codex-rs/tui/`**: Full-screen terminal interface using Ratatui
- **`codex-rs/exec/`**: Headless mode for CI/automation
- **`codex-rs/cli/`**: Main binary that provides both TUI and exec modes
- **`codex-cli/`**: npm distribution wrapper (being phased out in favor of native Rust)

---

## Development Setup

### Prerequisites

- **Rust**: 1.89 or later (edition 2024)
- **Node.js**: 22+ (for TypeScript components)
- **pnpm**: 10.8.1+ (package manager)
- **just**: Task runner (optional but recommended)
- **cargo-insta**: For snapshot testing (`cargo install cargo-insta`)

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/openai/codex.git
cd codex

# Install Rust toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
rustup component add rustfmt clippy

# Install pnpm (if not using corepack)
npm install -g pnpm@10.8.1

# For Rust development
cd codex-rs

# Install dependencies
just install

# Build and run
just codex "explain this codebase"

# Or use cargo directly
cargo run --bin codex -- "explain this codebase"
```

### Running Tests

```bash
cd codex-rs

# Run tests for a specific package
cargo test -p codex-core
cargo test -p codex-tui

# Run all tests
cargo test --all-features

# Run tests with logging
RUST_LOG=debug cargo test

# Update snapshot tests (after reviewing changes)
cargo insta pending-snapshots -p codex-tui
cargo insta accept -p codex-tui
```

### Formatting and Linting

```bash
cd codex-rs

# Format code (REQUIRED before commit)
just fmt
# Or: cargo fmt -- --config imports_granularity=Item

# Fix linter issues
just fix
# Or: cargo clippy --fix --all-features --tests --allow-dirty

# Check without modifying
cargo fmt -- --config imports_granularity=Item --check
cargo clippy --tests --all-features
```

---

## Code Conventions

### Rust Conventions

#### Naming

- **Crate names**: Prefixed with `codex-` (e.g., `codex-core`, `codex-tui`)
- **Modules**: Snake case (`file_search`, `mcp_client`)
- **Types**: Pascal case (`ModelProvider`, `SandboxMode`)
- **Functions/variables**: Snake case (`run_command`, `config_path`)

#### Formatting

- **Edition**: Rust 2024
- **Import granularity**: `Item` (each import on its own line)
- **Format command**: `cargo fmt -- --config imports_granularity=Item`
- **Line width**: Default (100 characters)

#### Linting

- **`.expect()` and `.unwrap()`**: **DENIED** in production code (allowed in tests)
  - Use `?` operator with proper error propagation
  - Use `.unwrap_or()`, `.unwrap_or_else()`, or match expressions
- **Allowed in tests**: Configure with `#[cfg_attr(test, allow(clippy::unwrap_used))]` if needed

#### String Formatting

- **Prefer inline variables**: When using `format!()`, always inline variables into `{}`
  ```rust
  // Good
  let msg = format!("Processing file: {file_path}");

  // Avoid
  let msg = format!("Processing file: {}", file_path);
  ```

#### Error Handling

- Use `anyhow::Result` for application errors
- Use specific error types for library code
- Always provide context with `.context()` or `.with_context()`
- Never silently ignore errors

### TUI-Specific Conventions

See `codex-rs/tui/styles.md` for full details.

#### Text Styling

- **Headers**: Use `.bold()`
- **Primary text**: Default (no styling)
- **Secondary text**: Use `.dim()`
- **User input/selection**: Use `.cyan()`
- **Success/additions**: Use `.green()`
- **Errors/deletions**: Use `.red()`
- **Codex messages**: Use `.magenta()`

#### Code Style

- Use Ratatui's `Stylize` trait for concise styling
  ```rust
  // Good
  vec!["  └ ".into(), "M".red(), " ".dim(), "tui/src/app.rs".dim()]

  // Avoid
  vec![
      Span::raw("  └ "),
      Span::styled("M", Style::default().fg(Color::Red)),
      Span::styled(" ", Style::default().dim()),
  ]
  ```

#### Color Restrictions

- **AVOID**: `Color::Rgb`, `Color::Indexed` (use ANSI colors)
- **AVOID**: `.white()`, `.black()` as foreground (use default or `.reset()`)
- **AVOID**: `.yellow()`, `.blue()` (not in current style guide)
- These are enforced via `clippy.toml` disallowed-methods

### TypeScript Conventions

- **Node version**: 22+
- **Package manager**: pnpm (NOT npm or yarn)
- **Type**: ES modules (`"type": "module"`)
- **Formatting**: Prettier (run `pnpm format:fix`)

---

## Testing Strategy

### Test Organization

- **Unit tests**: Co-located with source files (`#[cfg(test)] mod tests`)
- **Integration tests**: In `tests/` directories within each crate
- **Snapshot tests**: Using `insta` crate (especially in `codex-tui`)

### Snapshot Testing

```bash
# Run tests to generate snapshots
cargo test -p codex-tui

# Check pending snapshots
cargo insta pending-snapshots -p codex-tui

# Review a specific snapshot
cargo insta show -p codex-tui path/to/file.snap.new

# Accept all new snapshots (ONLY if you've reviewed them!)
cargo insta accept -p codex-tui
```

### Sandbox Awareness

Tests must be aware of sandbox environment variables:

- **`CODEX_SANDBOX_NETWORK_DISABLED=1`**: Set when network is disabled
- **`CODEX_SANDBOX=seatbelt`**: Set when running under macOS Seatbelt

Tests that require network or cannot run under sandbox should early-exit:

```rust
#[test]
fn test_network_operation() {
    if std::env::var("CODEX_SANDBOX_NETWORK_DISABLED").is_ok() {
        eprintln!("Skipping test due to sandbox restrictions");
        return;
    }
    // Test code...
}
```

**NEVER** modify code related to these environment variables without understanding the implications.

### Running Tests

```bash
# Test specific package (recommended after changes)
cargo test -p codex-core

# Test everything (after changes to common/core/protocol)
cargo test --all-features

# Test with verbose output
cargo test -- --nocapture

# Test specific function
cargo test test_function_name
```

---

## Git Workflow

### Branch Naming

- **Feature branches**: `feat/descriptive-name` or `username/descriptive-name`
- **Bug fixes**: `fix/issue-description`
- **AI agent branches**: Must start with `claude/` and end with session ID
  - Example: `claude/add-feature-abc123`

### Commit Messages

- **Format**: Conventional commits style
  ```
  type(scope): concise description

  Longer explanation if needed.
  ```
- **Types**: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`
- **Scope**: Optional, e.g., `core`, `tui`, `cli`, `mcp`
- **Keep atomic**: Each commit should compile and pass tests

### Pull Request Process

1. **Before opening PR**:
   - Read [Contributing section in README](https://github.com/openai/codex#contributing)
   - Ensure your change is aligned with project roadmap
   - Run all checks locally:
     ```bash
     cargo test --all-features
     cargo clippy --tests --all-features
     cargo fmt -- --config imports_granularity=Item --check
     ```

2. **PR Requirements**:
   - Fill in PR template (What? Why? How?)
   - Reference any related issues
   - Ensure branch is up-to-date with `main`
   - Mark as "Ready for review" only when complete

3. **Review process**:
   - One maintainer assigned as primary reviewer
   - Changes may be requested - don't take it personally
   - When approved, maintainer will squash-and-merge

4. **Contributor License Agreement (CLA)**:
   - All contributors must sign CLA
   - Comment on PR: `I have read the CLA Document and I hereby sign the CLA`
   - CLA-Assistant bot will record signature

### Important Git Policies

- **NEVER** update git config programmatically
- **NEVER** run destructive git commands (`push --force`, hard reset) without explicit approval
- **NEVER** skip hooks (`--no-verify`, `--no-gpg-sign`) without explicit approval
- **NEVER** force push to `main` or `master`
- **AVOID** `git commit --amend` unless explicitly requested or fixing pre-commit hook issues

---

## CI/CD Pipeline

### Workflows

#### `rust-ci.yml` (Pull Requests & Push to main)

**Triggers**: PRs, pushes to main, manual dispatch

**Jobs**:
1. **changed**: Detects which parts of codebase changed
2. **general**: Format check (`cargo fmt -- --check`)
3. **lint_build_test**: Matrix build across platforms
   - **Platforms**:
     - macOS: aarch64-apple-darwin, x86_64-apple-darwin
     - Linux: x86_64/aarch64 (musl and gnu)
     - Windows: x86_64-pc-windows-msvc
   - **Checks**: Format, clippy, build, test
   - **Profile**: Debug (for faster feedback)

#### `rust-release.yml` (Release Automation)

**Trigger**: Git tag `rust-v*` (e.g., `rust-v0.21.0`)

**Outputs**:
- Platform-specific binaries for all targets
- npm package artifact (`codex-npm-VERSION.tgz`)
- DotSlash file
- GitHub Release (initially marked as pre-release)

#### `codex.yml` (Codex-Specific)

Project uses its own Codex CLI for certain automation tasks.

#### `cla.yml` (CLA Check)

Ensures all contributors have signed the Contributor License Agreement.

#### `codespell.yml` (Spell Check)

Checks for common spelling mistakes in code and docs.

### Local CI Simulation

```bash
# Run the same checks CI runs
cd codex-rs

# 1. Format check
cargo fmt -- --config imports_granularity=Item --check

# 2. Clippy (linting)
cargo clippy --tests --all-features

# 3. Build
cargo build --all-features

# 4. Test
cargo test --all-features
```

---

## Release Process

See `docs/release_management.md` for full details.

### Version Numbering

- Follow semantic versioning: `MAJOR.MINOR.PATCH`
- During development: `0.0.0` (workspace default)
- Check latest: https://github.com/openai/codex/releases/latest
- Increment minor version for new releases (e.g., `0.20.0` → `0.21.0`)

### Creating a Release

```bash
# 1. Set version
VERSION=0.21.0

# 2. Create GitHub release (kicks off CI)
./codex-rs/scripts/create_github_release.sh "$VERSION"

# 3. Monitor build
# Visit: https://github.com/openai/codex/actions/workflows/rust-release.yml

# 4. When build completes, publish to npm
./scripts/publish_to_npm.py "$VERSION"

# 5. Homebrew (automated)
# Check for auto-generated PR at:
# https://github.com/Homebrew/homebrew-core/pulls?q=pr+codex
```

### Distribution Channels

1. **GitHub Releases**: https://github.com/openai/codex/releases/
2. **npm**: https://www.npmjs.com/package/@openai/codex
3. **Homebrew**: https://formulae.brew.sh/formula/codex

---

## Key Architectural Patterns

### Cargo Workspace

- **Workspace root**: `codex-rs/Cargo.toml`
- **Members**: 21 crates (see `workspace.members`)
- **Shared config**: Version, edition, lints defined at workspace level
- **Release profile**: LTO enabled, symbols stripped, single codegen unit

### arg0 Dispatch Pattern

The `codex-arg0` crate implements a unique dispatch mechanism:

- **arg0 dispatch**: Different behavior based on executable name
  - `codex-linux-sandbox` → runs landlock sandbox
- **arg1 dispatch**: Different behavior based on first argument
  - `--codex-run-as-apply-patch` → runs apply_patch tool

This allows a single binary to provide multiple tools.

### Sandboxing Architecture

#### macOS
- Uses **Apple Seatbelt** via `/usr/bin/sandbox-exec`
- Sets `CODEX_SANDBOX=seatbelt` on child processes

#### Linux
- Uses **Landlock + seccomp** APIs
- May not work in all container environments
- Sets `CODEX_SANDBOX_NETWORK_DISABLED=1` when network is disabled

### Configuration Cascade

Configuration is loaded in order of precedence (highest first):

1. **CLI flags**: `--model o3`, `--sandbox workspace-write`
2. **Generic `--config` flag**: `--config model="o3"`
3. **`$CODEX_HOME/config.toml`**: (defaults to `~/.codex/config.toml`)
4. **Defaults**: Hardcoded in source

### AGENTS.md Files

AI assistants read `AGENTS.md` files in this order:

1. `~/.codex/AGENTS.md` - Personal global guidance
2. `<repo-root>/AGENTS.md` - Project conventions
3. `<cwd>/AGENTS.md` - Directory-specific notes

The root `AGENTS.md` contains Rust-specific conventions that AI assistants should follow.

### Model Context Protocol (MCP)

Codex can act as both MCP client and server:

- **Client**: Connects to MCP servers defined in `config.toml`
- **Server**: Run `codex mcp` to expose Codex as an MCP server
- **Inspector**: `npx @modelcontextprotocol/inspector codex mcp`

---

## AI Assistant Guidelines

### Before Making Changes

1. **Read relevant files first**: NEVER propose changes without reading the code
2. **Check AGENTS.md**: Review project conventions
3. **Understand the scope**: Is this a bug fix, feature, or refactor?
4. **Verify alignment**: Does this match the project roadmap?

### Code Quality Standards

1. **Security first**: Avoid command injection, XSS, SQL injection, etc.
2. **No over-engineering**: Only make requested changes
   - Don't add features beyond what's asked
   - Don't refactor surrounding code unnecessarily
   - Don't add comments where code is self-evident
3. **Error handling**: Validate at system boundaries only (user input, external APIs)
4. **No premature abstraction**: Don't create helpers for one-time operations
5. **Delete unused code**: No backwards-compatibility hacks like `_unused_var`

### Testing Requirements

1. **Write tests for**: New features and bug fixes
2. **Run tests before PR**:
   ```bash
   cargo test -p <changed-crate>
   cargo test --all-features  # if common/core/protocol changed
   ```
3. **Update snapshots**: Review changes carefully before accepting

### Documentation Requirements

1. **Update README**: If behavior changes
2. **Update config.md**: If configuration options change
3. **Update inline help**: If CLI flags/commands change
4. **NO unnecessary docs**: Don't create docs unless explicitly requested

### Git Practices

1. **Atomic commits**: Each commit should compile and pass tests
2. **Clear messages**: Follow conventional commits format
3. **Branch naming**:
   - AI agents: `claude/<description>-<session-id>`
   - Features: `feat/<description>`
   - Fixes: `fix/<description>`

### Common Pitfalls to Avoid

1. **Don't modify sandbox env vars**: `CODEX_SANDBOX_*` variables are carefully designed
2. **Don't skip tests**: Especially sandbox-aware tests
3. **Don't use `.unwrap()` or `.expect()`**: Use proper error handling
4. **Don't hardcode colors**: Use ANSI colors from style guide
5. **Don't use `imports_granularity=Crate`**: Must be `Item`

### When to Ask for Clarification

- Multiple valid implementation approaches exist
- Requirements are unclear or ambiguous
- Change affects architecture significantly
- Trade-offs need to be discussed
- User preferences are needed (e.g., which library to use)

### Useful Commands Reference

```bash
# Development
just codex "prompt"          # Run codex interactively
just exec "prompt"           # Run codex non-interactively
just fmt                     # Format code
just fix                     # Fix linter issues

# Testing
cargo test -p codex-core     # Test specific crate
cargo test --all-features    # Test everything
cargo insta review           # Review snapshot changes

# Building
cargo build                  # Debug build
cargo build --release        # Release build

# Checking
cargo clippy --tests         # Lint
cargo fmt -- --check         # Check formatting
```

### Project-Specific Knowledge

1. **This is a monorepo**: Rust workspace + pnpm workspace
2. **Primary implementation**: Rust (TypeScript is being phased out)
3. **Main binary**: `codex` (provides both TUI and exec modes)
4. **Configuration format**: TOML (not JSON)
5. **Testing framework**: Built-in Rust tests + `insta` for snapshots
6. **UI framework**: Ratatui (terminal UI in Rust)
7. **Target platforms**: macOS, Linux, Windows (via WSL2)

### Emergency Rollback

If you make a mistake:

1. Don't panic
2. Revert changes: `git checkout <file>` or `git reset --hard origin/main`
3. Explain what went wrong
4. Ask for guidance before trying again

### Success Criteria

Your changes are ready when:

- [ ] All tests pass locally
- [ ] Code is formatted (`just fmt`)
- [ ] No clippy warnings (`cargo clippy --tests`)
- [ ] Documentation is updated (if needed)
- [ ] Commit messages are clear
- [ ] You've reviewed your own changes
- [ ] No security vulnerabilities introduced
- [ ] No unnecessary changes included

---

## Additional Resources

- **Main README**: https://github.com/openai/codex/blob/main/README.md
- **Configuration docs**: `codex-rs/config.md`
- **Release process**: `docs/release_management.md`
- **TUI styles**: `codex-rs/tui/styles.md`
- **Contributing**: See README "Contributing" section
- **Issues**: https://github.com/openai/codex/issues
- **Discussions**: https://github.com/openai/codex/discussions

---

## Version History

- **v1.0** (2025-12-29): Initial comprehensive guide for AI assistants

---

**Remember**: This is an experimental project under active development. When in doubt, ask questions, read the code, and prioritize code quality over speed. Happy coding! 🚀
