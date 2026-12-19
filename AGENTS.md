# Agent entry point

This file is the harness-neutral entry point. Keep harness-specific files as
pointers here, not copies of these instructions.

1. Read [README.md](README.md) and follow its task route.
2. Read [coding](conventions/coding.md) before implementation and
   [documentation](conventions/documentation.md) before writing documents. Edit all prose a reader
   will see, including commit messages and PR and issue bodies, with the
   [humanize prose guide](guides/humanize-prose.md).
   Write skills, agent entry points, reviewer prompts and references an agent
   loads with the [write for agents guide](guides/write-for-agents.md).
   Read [testing](conventions/testing.md) before diagnosing a failure, writing or
   changing a test, or claiming that a run proves a change.
   Read [test strategy](conventions/test-strategy.md) before writing, moving, removing or reviewing
   a test, or when a suite is slow or flaky.
   For user-facing interface work in any stack, read and apply the
   [frontend design skill guide](guides/use-frontend-design-skills.md), including its rendered
   mobile/desktop verification and interface-review procedure. Use the
   [VH & Co product landing theme](guides/vh-product-landing.md) for new product landing pages
   and [VH Midnight](guides/vh-midnight.md) for other new or restyled interfaces.
   Follow the product's established identity and the owner's brief.
   Before designing or building a browser extension, also read the
   [browser extension design guide](guides/browser-extension-design.md).
   Read [TypeScript](conventions/typescript.md) for TypeScript and
   [React](conventions/react.md) for React work, including specification and review.
   Read [HTTP API](conventions/http-api.md) when designing or changing an HTTP API.
   Read [PHP](conventions/php.md) for PHP work, including specification and review.
   Read [Rust](conventions/rust.md) before specifying, writing, testing or reviewing Rust code.
   Read [Swift](conventions/swift.md) before building, testing or reviewing Swift code.
   Read [Bash and shell scripts](conventions/bash.md) before writing or checking shell scripts.
   Read [repository security](conventions/repository-security.md) before changing a secret scan or its coverage.
   Read [Terraform and OpenTofu](conventions/terraform-opentofu.md)
   before specifying, writing, reviewing or checking Terraform or OpenTofu code.
   Read [Ansible](conventions/ansible.md) before specifying, writing, reviewing or checking
   Ansible content.
   Read [Kustomize](conventions/kustomize.md) before designing, changing or reviewing
   Kustomize layouts and Argo CD overlays.
   Read [GitHub Actions](conventions/github-actions.md) before writing or changing an action or a
   workflow, including specification and review.
   For every browser frontend, including plain JavaScript and VitePress, read the
   required [frontend testing standard](conventions/frontend-testing.md) and the
   [interface colour guideline](conventions/interface-colour.md).
   For command-line output or terminal interaction, read
   the required [terminal output standard](conventions/terminal-output.md).
3. For a new Go application, follow the
   [bootstrap guide](guides/bootstrap-go-project.md). Start from the actual
   `michielvha/template-go-app`, not an invented scaffold. For a new Rust application,
   follow the [Rust bootstrap guide](guides/bootstrap-rust-project.md) and use
   `vhco-pro/template-rust-app`.
4. For a consumer repo, follow the [onboarding guide](guides/onboard-a-repository.md).
5. To specify, plan, implement or ship a feature, follow the
   [feature-document standard](conventions/feature-documents.md) and
   [feature delivery](conventions/delivery.md#feature-delivery).

Read only the documents relevant to the task. There is no pack manifest, mapper,
or required agent framework. If a required source cannot be read, report that
and stop instead of inventing its rules.

Existing local repository instructions apply. Report conflicts with central
conventions; do not silently choose one. Do not expand scope, create remote
repositories, publish changes, merge PRs, or release software without the user's
authorization. A correction is not permission to publish.

Check component behavior against code at the selected ref, not a README alone.
Never invent tags, SHAs, checksums, secrets, project names, or accepted decisions.
Keep private credentials and unrelated organization details out of this repo.
