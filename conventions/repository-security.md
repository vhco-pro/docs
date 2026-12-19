---
title: "Repository security features"
type: guideline
description: "Turn on the GitHub security features a repository's visibility allows, and record those a private repository cannot have."
status: active
---

# Repository security features

Which GitHub security features a repository can use depends on its visibility. `michielvha` is a
personal account and `vhco-pro` is an organization on the Free plan. Neither has a GitHub Secret
Protection or GitHub Code Security licence, so the private-repository rules below apply to both.
Revisit this page if either account's plan changes.

The [onboarding guide](../guides/onboard-a-repository.md#turn-on-the-security-features) has the
commands that check and change these settings.

## Public repositories

Turn on the dependency graph, Dependabot alerts, secret scanning and push protection.

Enable GitHub private vulnerability reporting on active public repositories
where GitHub offers it at no charge. Verify the setting on each repository.
Keep the security policy's alternate contact available. Use the organization's
default issue forms unless the project needs different fields, redaction
instructions, or support links. A local chooser supplies its own forms and
`config.yml`.

Run CodeQL code scanning with the reusable CodeQL workflow in
[`vhco-pro/.github`](https://github.com/vhco-pro/.github) for each supported language in the repository.
Verify current language support before configuring the workflow. Use an appropriate source-security
analyzer for other languages and record each language's actual coverage. PHP projects follow the
language-specific security checks. [CodeQL language support](https://codeql.github.com/docs/codeql-overview/supported-languages-and-frameworks/), [PHP security checks](php.md#security-checks).
GitHub Actions workflows count as a language. Run OpenSSF Scorecard with the reusable Scorecard
workflow from the same repository and set `publish_results: true`.

Scorecard is only for public open-source projects. It rates a project's supply-chain practices for
outside users, and the workflow can publish results only for a public repository.

Pin both workflows to a full commit SHA as [delivery](delivery.md#pinning-and-updates) requires.
Read the selected workflow for its inputs and the permissions its caller must grant.
The [Rust template](rust.md#repository-security) currently supplies a local reusable
Rust CodeQL workflow while reusing the organization Actions CodeQL and Scorecard workflows.

## Private repositories

Turn on the dependency graph and Dependabot alerts. Both are free on private repositories.

Code scanning, secret scanning and push protection need a paid licence on a private repository.
Do not add CodeQL or Scorecard workflows to one. A maintenance or audit report lists these features
as unavailable for the plan, not as findings to fix.

When a private repository becomes public, turn on the public features in the same change of
visibility.

Standalone dependency, source-security and secret scanners run on private repositories as part of the
local CI command ([CI by repository visibility](delivery.md#ci-by-repository-visibility)). Use these checks for the repository's languages and package formats, including
the [PHP checks](php.md#security-checks) where applicable. Record the chosen tools, rules, coverage and
findings. Their command-line results remain usable when GitHub-hosted alert ingestion is unavailable.

## Source security scanning (SAST)

Choose a source-security analyzer for each application language. Use the public and private repository
rules above to decide where it runs. [Semgrep Community Edition](https://docs.semgrep.dev/getting-started/quickstart-ce)
is an option for local scans, languages outside CodeQL coverage, and project-specific rules. Check its
[language support and analysis limits](https://docs.semgrep.dev/semgrep-ce-languages) for the code you
scan. Record any gaps the selected analyzer leaves.

Record the scanner version, rule set and revision, scanned paths, exclusions, and which findings fail
CI. Pin the scanner and use checked-in rules or rules from an immutable revision. Start supplemental
scans in report-only mode and compare the results with existing checks before making rules blocking.
Verify a positive and a clean fixture before relying on a blocking rule. Treat scanner errors and
unexpectedly empty coverage as incomplete. Record the scope and reason for each suppression.

## Secret scan coverage

Record what each check scanned. A local hook can inspect staged changes. A pull
request check can inspect the outgoing commits, including a secret introduced
and removed before the final commit. Use a separate history scan when reviewing
the repository's reachable history. Name the refs or file set in the result.

Use the repository's existing scanner, such as Gitleaks, for the chosen scope.
Verify that its pinned version detects a synthetic secret in that scope and
reports a clean fixture as clean. A missing base ref, incomplete checkout or
scanner error leaves coverage incomplete. Redact secret values from logs and
reports. Scope allowlists to verified false positives with a recorded reason.

## Updaters and alerts

One updater owns each ecosystem in a repository: the managed Renovate App or Dependabot, as
[delivery](delivery.md#pinning-and-updates) describes. Dependabot alerts stay on with either
updater.

Renovate reads Dependabot alerts through its `vulnerabilityAlerts` setting. It opens a fix PR for
an alert immediately, ignoring its schedule and PR limits. The Renovate App needs read access to
Dependabot alerts for this. Where Renovate owns an ecosystem, leave Dependabot version updates and
Dependabot security updates off so both tools do not open PRs for the same fix.

Turn on Dependabot security updates only where Dependabot is the configured updater: the
repository has a `.github/dependabot.yml` or `.github/dependabot.yaml` and shows no sign of
Renovate. Signs of Renovate are a Renovate config file, a PR from the Renovate App, or its open
Dependency Dashboard issue. Each alert with an available patch then gets a fix PR. A repository
with neither updater configured keeps them off, because the Renovate App can start covering it
before its first PR and both tools would then open PRs for the same fix.

## Container images

Every published image uses the [container security profile](../knowledge/container-release.md):
a blocking Trivy scan, Cosign keyless signing, an SBOM, and provenance and SBOM attestations.
Visibility does not change the scan, the signature or the SBOM. GitHub artifact attestations are
not available to a private repository on these plans; the profile's
[known gaps](../knowledge/container-release.md#boundaries-and-known-gaps) describe what a private
repository does instead.
