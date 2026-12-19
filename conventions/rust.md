---
title: "Rust conventions"
type: guideline
description: "Structure, verify and release Rust projects with Cargo and the shared Rust delivery components."
status: active
---

# Rust conventions

For a new Rust application, use the public
[Rust template](https://github.com/vhco-pro/template-rust-app) and follow the
[bootstrap guide](../guides/bootstrap-rust-project.md). For an existing project, adapt its Cargo
workspace to the [shared Rust delivery pattern](../knowledge/tag-driven-rust-releases.md).

## Layout and toolchain

- Keep executable wiring in `src/main.rs` or the appropriate `src/bin/` entry point. Keep testable
  application logic in modules or `src/lib.rs`.
- Use Cargo workspaces when several crates share a project. Keep unit tests beside their
  implementation and integration tests under `tests/`.
- Commit `Cargo.toml` and the Cargo-generated `Cargo.lock` at the workspace root. The shared CI and
  release components require the lockfile and use `--locked`. Generate it with Cargo.
  [Cargo lockfile guidance](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html).
- Pin an exact supported stable Rust release in `rust-toolchain.toml`, including `rustfmt`,
  `clippy` and `llvm-tools-preview` for the shared checks. Keep the toolchain compatible with the
  project's edition and minimum supported `rust-version`.
- Ignore generated Cargo `target/` and local check-tool caches. Keep configuration and lockfiles in
  Git.

Use [setup-rust-action](https://github.com/vhco-pro/setup-rust-action) to install the pinned
toolchain in hosted jobs. The action verifies the Rustup installer checksum and returns the resolved
Rust version. The language CI action calls it internally.

## Standard verification

Use [rust-ci-action](https://github.com/vhco-pro/rust-ci-action) as the common CI action. Its
released checks currently run on Linux x86_64. The caller checks out full history with credentials
disabled and grants `contents: read`. The action installs its open-source checks from version and
SHA-256 pins.

| Check | Tool and policy |
| --- | --- |
| Formatting | `cargo fmt --all -- --check` |
| Compiler and lint | Cargo Clippy over all workspace targets with default and all features, warnings as errors |
| Dependency resolution and features | Locked Cargo metadata and builds, cargo-hack individual feature builds |
| Dependency policy | cargo-deny for RustSec advisories, licenses, banned or wildcard dependencies, and allowed sources |
| Unused dependencies | cargo-machete |
| Tests and coverage | Cargo tests with default features, Nextest with LLVM coverage across all features, separate doctests |
| Documentation | Rustdoc build with warnings as errors |
| Repository checks | Actionlint, offline Zizmor, ShellCheck for applicable tracked files, and Gitleaks |
| Dependency inventory | Syft CycloneDX SBOM generated from `Cargo.lock` |

Keep Clippy settings in `Cargo.toml`. The template enables `all` and `pedantic` lint groups and
forbids first-party `unsafe` code. Record a narrowly scoped exception for a legitimate need such as
an FFI boundary. The action promotes configured Clippy warnings to errors. Review individual lint
exceptions against
[Clippy's lint configuration guidance](https://doc.rust-lang.org/clippy/usage.html).

The supported feature checks assume that all features can be enabled together. A project with
incompatible feature combinations needs an explicit feature test matrix and an agreed adjustment to
the shared check contract. Keep tests focused on observable behaviour and use the smallest layer
that proves it, following [test strategy](test-strategy.md). The default line coverage gate is 80%.
Choose a different minimum explicitly for the project if its test strategy warrants it.

Keep the cargo-deny policy in the workspace's `deny.toml` when it needs project-specific choices.
Otherwise the CI action supplies its default policy. The starter denies unknown registries and Git
sources, wildcard dependency versions, yanked crates and known vulnerabilities, checks unmaintained
direct dependencies and permitted licenses, and reports duplicate crate versions as warnings. Review
and record the reason for exceptions. Use the existing updater and
[pinning rules](delivery.md#pinning-and-updates) for Cargo dependencies and check tools.

## Repository security

Follow the [repository security convention](repository-security.md). The Rust template's public
profile uses CodeQL for Rust and Actions and the shared OpenSSF Scorecard workflow. The Rust CodeQL
reusable workflow is currently supplied by the template and uses the supported no-build Rust
analyzer.
[CodeQL compiled-language scanning](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-for-compiled-languages).

The private profile adds a pinned Semgrep Community Edition scan with a narrow Rust rule set checked
in to the CI action. Findings are report-only while scanner errors and unexpectedly empty coverage
fail. Assess the rule coverage for the actual application and verify clean and positive fixtures
before promoting rules to blocking checks. Gitleaks scans reachable HEAD history and staged changes
with redacted output. Fetch full history for this check.

Use `bash scripts/local-verify.sh` in template-derived repositories to run the same released
components locally on Linux x86_64. The private profile uses
`bash scripts/local-verify.sh --private` and the committed pre-commit hook. See the
[bootstrap guide](../guides/bootstrap-rust-project.md) for visibility and onboarding choices.

## Binaries and containers

Use the [tag-driven Rust release workflow](../knowledge/tag-driven-rust-releases.md) for native CLI
binaries. Choose targets that the application actually supports and test each on its native runner.
The starter builds GNU libc Linux targets, macOS targets and Windows MSVC binaries. Select a musl
target and compatible runtime explicitly if the application needs a static Linux executable.

For container delivery, follow [containers](containers.md) and the
[shared container release profile](../knowledge/container-release.md). Package publication, such as
a crate on crates.io, needs its own approved release profile. The native CLI workflow owns the
GitHub Release and its binary assets.
