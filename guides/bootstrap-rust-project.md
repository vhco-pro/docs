---
title: "Bootstrap a Rust project"
type: guide
description: "Start a Rust application from the shared template and configure its verification and release profile."
status: active
---

# Bootstrap a Rust project

Use this guide when bootstrapping a new Rust application. Read [Rust](../conventions/rust.md),
[coding](../conventions/coding.md), and [shared delivery](../knowledge/shared-delivery.md).

## Establish scope

Confirm the application name, purpose, repository owner and visibility before creating a repository.
Decide whether it needs a CLI, service, library, native binaries or container delivery. Agree the
supported platforms and release destination. The starter is a working native CLI. Adapt its release
configuration to the approved application type.

## Inspect the template

The published GitHub template is
[vhco-pro/template-rust-app](https://github.com/vhco-pro/template-rust-app). Inspect its current
source commit and its actual `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `deny.toml`,
`release.toml`, local verification scripts and `.github/workflows/` before using it. It includes a
minimal tested CLI and pins the published Rust CI and release components. The
[release pattern](../knowledge/tag-driven-rust-releases.md) records the verified implementation and
its publication boundary.

After repository creation is authorized, use GitHub's **Use this template** option or the following
GitHub CLI command.

```bash
gh repo create OWNER/NAME --template vhco-pro/template-rust-app --public --clone
```

Replace `OWNER/NAME` with the agreed identity and use `--private` for a private repository. For an
existing project, integrate the relevant template files into its own history.

## Adapt the project

1. Rename the Cargo package and binary to the actual application name. Update the imports in
   `src/main.rs` and `tests/cli.rs`, the binary name in `release.toml`, and the README and product
   profile in `AGENTS.md`. Generate the lockfile with Cargo and commit it.
2. Select an exact supported stable Rust release in `rust-toolchain.toml`. Review the project's
   `rust-version`, edition, required toolchain components, feature flags, Clippy settings and
   dependency policy. Keep the starter's full verification path and add meaningful application
   tests. For a public project, offer the
   [README banner option](../conventions/documentation.md#public-project-readme-banners).
3. Choose CI based on visibility. For a public repository keep the template's automatic branch and
   PR checks, Rust and Actions CodeQL and Scorecard workflows. For a private repository copy the
   files from the template's `profiles/private/.github/workflows/` and `profiles/private/.vh-adlc/`
   into their corresponding root directories. Remove the public-only CodeQL and Scorecard workflows.
   Use the private local verification command and manual check workflow, with the separate `main`
   publication trigger when the project publishes releases, as described in
   [delivery](../conventions/delivery.md#ci-by-repository-visibility).
4. Review the [shared component references](../knowledge/shared-delivery.md). Keep full released
   SHA pins and version comments. In `rust-cd.yml`, the called workflow SHA and
   `implementation-ref` must be the same released commit. Retain the template's automated pin check.
5. Set the intended platform list and binary contract in `release.toml`. If binaries will be
   released, the binary's `--version` output must report the version embedded through
   `RELEASE_VERSION`. Keep release publication disabled until the owner has selected and configured
   the required identity. For container publication follow the
   [container release profile](../knowledge/container-release.md).
6. Follow [repository onboarding](onboard-a-repository.md). Set the new repository's own identity
   in `.vh-adlc/maintenance.yaml` and choose `security_settings: check` until the owner explicitly
   approves apply mode. Update the central convention pin to the selected reviewed revision. Enable
   automatic merged-branch deletion and the available security settings with the owner's approval,
   since GitHub does not copy repository settings from a template.

## Verify and hand over

From the Linux x86_64 checkout, run the common local checks and enable the hook:

```bash
bash scripts/local-verify.sh
git config core.hooksPath .githooks
```

For the private profile, run `bash scripts/local-verify.sh --private` instead. It uses the same
released Rust checks and adds the pinned Semgrep source scan through Docker. Use the template's
pinned command and check that all necessary tools are available. Confirm that
`cargo run --locked -- --version` works and replace or extend the fixture tests with
application-specific cases.

Verify the first public CI run before enabling releases. It must pass without release credentials.
For binary delivery, rehearse the exact tag release workflow for the chosen platforms while
publication is disabled. Configure the approved repository-scoped GitHub App and signing identity
only for an authorized release profile. The
[release pattern](../knowledge/tag-driven-rust-releases.md) describes the named credentials,
rehearsal behavior, and exact-tag retry path.

Document the observed workflow results and any unavailable checks in the consumer repository. A
successful rehearsal proves packaging, while actual publication and subsequent asset verification
establish delivery.
