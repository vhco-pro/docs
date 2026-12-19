---
title: "Tag-driven Rust releases"
type: architecture
description: "Compose shared Rust CI, GitVersion and signed native binary publication from exact tags."
status: active
---

# Tag-driven Rust releases

Rust applications use the same check-first versioning contract as [Go](tag-driven-go-releases.md).
Start with [template-rust-app](https://github.com/vhco-pro/template-rust-app) and follow the
[Rust bootstrap guide](../guides/bootstrap-rust-project.md).

## Components

| Intent | Component |
| --- | --- |
| Install the pinned Rust toolchain | [vhco-pro/setup-rust-action](https://github.com/vhco-pro/setup-rust-action) |
| Run the common Rust checks | [vhco-pro/rust-ci-action](https://github.com/vhco-pro/rust-ci-action) |
| Decide when to calculate or tag a version | [vhco-pro/version-workflow](https://github.com/vhco-pro/version-workflow) |
| Recheck, build, assemble and optionally publish native binaries | [vhco-pro/rust-release-workflow](https://github.com/vhco-pro/rust-release-workflow) |
| Render notes and publish the GitHub Release with assembled assets | [vhco-pro/gh-release-action](https://github.com/vhco-pro/gh-release-action) |

The application owns its Cargo workspace, release target configuration and thin caller workflows.
The CI action calls the setup action and owns the common
[Rust verification checks](../conventions/rust.md#standard-verification). The release workflow
composes the same CI action with the native build and publication jobs. GitVersion is called by the
existing version workflow. Use one GitHub Release publisher for a tag.

## Consumer workflows

Use the complete caller files in the
[Rust template workflow directory](https://github.com/vhco-pro/template-rust-app/tree/main/.github/workflows), pinned and reviewed at the selected template revision. Check the actual refs at adoption.

| File | Responsibility |
| --- | --- |
| `rust-ci.yml` | Verify branch or PR source. On a branch, call the shared version workflow after verification. |
| `rust-checks.yml` | Check out the source, verify the release implementation pin, run the shared CI action and retain coverage and SBOM evidence. |
| `rust-cd.yml` | Invoke the shared release workflow for an exact version tag or a manual dispatch selecting that tag. |
| `rust-preview.yml` | Dispatch branch CI after an authorized writer adds the preview label to a same-repository PR. |

The public CI workflow accepts branch pushes, PRs and manual runs. PR events run verification only.
The version workflow receives a branch ref and controls tagging according to the existing
[preview policy](tag-driven-go-releases.md#pr-preview-policy). Fresh template repositories
calculate a version in dry-run mode until publication is explicitly enabled and the release App
client ID is configured. A label alone does not grant release credentials or release authority.

The private profile keeps local verification and manual CI as its routine checks. It adds
`rust-version.yml` on pushes to `main` for the separately configured publication path. See the
[repository profiles in the bootstrap guide](../guides/bootstrap-rust-project.md#adapt-the-project).

```mermaid
flowchart TD
  A[Branch push or PR] --> B[Shared Rust CI]
  B --> C{Eligible configured branch?}
  C -->|No| D[Checks or version dry run]
  C -->|Yes| E[GitVersion exact tag]
  E --> F[Tag-triggered Rust CD]
  F --> G[Verify the tagged source]
  G --> H[Native tests and package builds]
  H --> I[Assemble SBOM and checksums]
  I --> J{Publication enabled?}
  J -->|No| K[Unsigned rehearsal artifacts]
  J -->|Yes| L[Sign and publish GitHub Release]
```

## Release inputs and permissions

The shared release workflow validates that the existing `vMAJOR.MINOR.PATCH[-PRERELEASE]` tag,
triggering commit and checkout resolve to the same source. `release.toml` names the Cargo binary and
native runner/target matrix. The workflow tests and builds on each selected runner with locked
dependencies. It sets `RELEASE_VERSION` to the tag without the `v` prefix and checks that the
produced binary reports that version using `--version`.

The starter supports Linux AMD64/ARM64 (GNU libc), macOS AMD64/ARM64 and Windows AMD64 (MSVC). Each
target produces an archive. The assembled release includes the CycloneDX dependency SBOM, SHA-256
checksum manifest and, when publishing, a detached PGP signature. The SBOM describes the resolved
Cargo dependency graph in `Cargo.lock`. Target-specific linked components require their own
inventory. Preserve the runner and target contract of the selected application. The initial workflow
names archives with the full `v` tag while the embedded executable version omits it. The archive
naming is a current exception to the [delivery filename convention](../conventions/delivery.md#git-and-versioning).

The shared workflow normally keeps publication disabled. For applications that need automatic tags
and signed publication, configure the following consumer repository values after approval.

| Configuration | Used by |
| --- | --- |
| `RUST_RELEASE_ENABLED` (variable, `true`) | Template checks and release publication decision |
| `RELEASE_APP_CLIENT_ID` (variable) | Shared version workflow |
| `RELEASE_APP_PRIVATE_KEY` (secret) | Shared version workflow |
| `RELEASE_SIGNING_FINGERPRINT` (variable) | Release signing key identity |
| `PGP_PRIVATE_KEY` (secret) | Signing job only |

The GitHub App supplies the tag-push identity so GitHub starts the separate tag workflow. Scope the
App to the caller repository as defined by the
[shared versioning contract](tag-driven-go-releases.md#identity-and-source). The signing key must
be able to sign without interactive input and match the configured fingerprint. Publish its matching
public key for consumer verification. Check and build jobs receive read-only repository permissions
and do not receive the signing key. The publish job grants `contents: write` to the caller's
repository and passes the signing secret by name.

With publication disabled, CD still validates the tag, repeats CI, builds the native targets,
assembles unsigned artifacts and renders release notes. The artifact `rust-release-unsigned`
contains the rehearsal outputs. Signed publication uses the existing shared GitHub release action
and preserves published files. Its retry contract checks the asset-name set on an existing release.
Byte-for-byte rebuild equivalence remains unverified.

## Immutable helper reference

The four-repository Rust pattern retains the release helper scripts inside `rust-release-workflow`.
This is a deliberate exception to the usual
[shared component structure](../conventions/github-actions.md#shared-components), which puts
substantial release logic in a separate composite action. The workflow retrieves its helpers through
a secondary checkout. The caller must pass `implementation-ref` as the same full released commit SHA
used in its `uses:` reference. The template runs `scripts/check-release-pin.py` before CI to reject
mismatches. Update both references together. The application source remains bound to its exact
release tag.

## Failure and retry

The shared workflow serializes publication by repository and exact tag. A failed check or platform
build blocks assembly and publication. Re-run failed jobs for a transient failure at the original
tag. After the GitHub re-run window, dispatch `rust-cd.yml` for that exact existing tag. If a source
fix is required, create a new version through the normal versioning flow. Preserve published assets
and protect source tags from moves, following [delivery](../conventions/delivery.md) and
[GitHub Actions recovery](../conventions/github-actions.md#release-triggers-and-recovery).

## Verification on 2026-12-19

The component releases and the consumer path were exercised on GitHub Actions. This is the initial
tested baseline. Resolve the release refs again when updating a consumer.

| Component | Released commit | Hosted evidence |
| --- | --- | --- |
| Setup v0.1.0 | [769912ec](https://github.com/vhco-pro/setup-rust-action/commit/769912ec49bd9d0d43b7046df2baef6a8b282572) | [Unit checks and all five native runners](https://github.com/vhco-pro/setup-rust-action/actions/runs/50424867191) |
| CI v0.1.0 | [8080db47](https://github.com/vhco-pro/rust-ci-action/commit/8080db47472ada7361426e27ff5b4822682f3b51) | [Clean and failing Rust fixtures, coverage and security checks](https://github.com/vhco-pro/rust-ci-action/actions/runs/50425105129) |
| Release v0.1.0 | [a7c945ba](https://github.com/vhco-pro/rust-release-workflow/commit/a7c945baccc2ba209854051f618424c4678ca33e) | [Native package matrix, assembly and signing](https://github.com/vhco-pro/rust-release-workflow/actions/runs/50425339153) |

The public template's
[initial no-secret CI run](https://github.com/vhco-pro/template-rust-app/actions/runs/50425589548)
passed at
[770a72fa](https://github.com/vhco-pro/template-rust-app/commit/770a72fa511a29016973960207eda0cff5aa39ae), exercised version dry-run, and produced 9/9 covered fixture lines and a CycloneDX SBOM. The same
source passed [CodeQL](https://github.com/vhco-pro/template-rust-app/actions/runs/50425589553) and
[Scorecard](https://github.com/vhco-pro/template-rust-app/actions/runs/50425589437).

A manually pushed exact prerelease tag started a
[real Rust CD run](https://github.com/vhco-pro/template-rust-app/actions/runs/50425847123). Its
second attempt recovered an Intel macOS artifact-upload timeout and published the
[signed smoke prerelease](https://github.com/vhco-pro/template-rust-app/releases/tag/v0.1.0-template-smoke.1). All five native archives and the dependency SBOM were downloaded and their checksums verified. The
detached PGP signature verified with a disposable test key. The downloaded Linux binary reported the
exact prerelease version. The temporary credentials were removed. The test exercised the real tagged
publication path and version calculation with no App credentials. Automatic App-driven tagging and
labelled previews still need verification by a configured consumer. The GitHub template flag was
verified. The consumer run took place in the template repository itself.
