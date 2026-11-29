---
title: "Kustomize conventions"
type: guideline
description: "Compose Argo CD deployments from shared Kubernetes bases and explicit target overlays."
status: active
---

# Kustomize conventions

This is how I lay out Kustomize once a GitOps repo has several components and
targets. I start at the directory Argo CD renders and follow its `resources`
list to see what the target gets. The public example is
[michielvha/template-argocd](https://github.com/michielvha/template-argocd).

## My Kustomize defaults

- **Use folders for targets and one delivery branch.** Keep changes in pull
  requests against `main`. Put environment differences under `overlays/`, such
  as `overlays/dev` and `overlays/prd`. Add a cluster group or provider level
  when it changes the configuration the overlay needs to assemble.
- **Let the target overlay choose what runs.** List shared pieces and the
  applicable component overlays under `resources`. Put unconditional,
  target-independent resources in the shared base. Include a provider-specific
  controller or an optional add-on where the target needs it.
- **Give each component a directory.** A component that renders the same way
  everywhere can have a single `kustomization.yaml`. Give a component its own
  `base/` and `overlays/` when it varies by environment or provider. The outer
  overlay selects the appropriate component directory. Use a common base for
  configuration shared by sibling overlays.
- **Split GitOps by responsibility.** On a larger platform I use one repository
  for platform bootstrap and Argo CD self-management, a second for Argo CD
  Application definitions, and a third for the workload manifests or charts
  those Applications render. Add cluster-wide services that can wait for
  Argo CD as a separate post-deploy application. Set the self-management
  Application's repository, revision and path to the intended target overlay.

## Where I put a change

| Change | Put it here |
| --- | --- |
| A manifest or default shared by every target that uses a component | The component's shared entry point or `base/`. |
| Chart values, identity or configuration for one environment or provider | That component's overlay. Keep short chart settings in `valuesInline` and move longer settings to a local `valuesFile`. |
| An extra component or namespace needed by one target | The target overlay's `resources` list. Keep each component's own namespace manifest with that component. |
| A few fields on a resource already in the render | A small entry under `patches`, with a specific target for an inline JSON patch. Put a longer patch in a named file beside the overlay. |
| Controller ConfigMap settings | The component overlay. Use `configMapGenerator` to merge checked-in files and env inputs into chart- or manifest-provided ConfigMaps. Keep secret values outside Git and declare the references that retrieve them. |

Pin upstream manifests and Helm chart versions where they enter the build. Use
`resources` for published YAML and `helmCharts` for chart rendering. Set values
through the chart when it exposes the setting. Patch the rendered object for
fields the chart leaves to the caller. Key files and patches by component or
purpose so the change is easy to find from `kustomization.yaml`.

## Follow the public template

- The production entry point composes the shared platform base with selected
  component overlays. Reloader has one shared entry point.
  [Production entry point](https://github.com/michielvha/template-argocd/blob/8ce2c3a50bffab869018b423a4d4d912691e2716/manifests/overlays/prd/kustomization.yaml),
  [shared platform base](https://github.com/michielvha/template-argocd/blob/8ce2c3a50bffab869018b423a4d4d912691e2716/manifests/base/kustomization.yaml).
- The production Argo CD overlay imports its component base and a versioned
  upstream install manifest. It adds projects, merges OIDC and RBAC config from
  files, and applies patches to the rendered objects.
  [Argo CD production overlay](https://github.com/michielvha/template-argocd/blob/8ce2c3a50bffab869018b423a4d4d912691e2716/manifests/base/argocd/overlays/prd/kustomization.yaml).
- External Secrets Operator has separate provider overlays. The AWS overlay
  pins its Helm chart and keeps the provider's `ClusterSecretStore` next to it.
  [AWS overlay](https://github.com/michielvha/template-argocd/blob/8ce2c3a50bffab869018b423a4d4d912691e2716/manifests/base/external-secrets-operator/overlays/aws/kustomization.yaml),
  [Azure overlay](https://github.com/michielvha/template-argocd/blob/8ce2c3a50bffab869018b423a4d4d912691e2716/manifests/base/external-secrets-operator/overlays/azure/kustomization.yaml).

At this revision, the production entry point needs an explicit External Secrets
provider overlay before it renders. A deployment also needs a self-management
Application that points to the chosen repository and overlay path, with the
target's configuration filled in.

## Check the overlays Argo CD will render

1. List the Argo CD source paths that consume the changed files. A base change can
   affect several targets, including targets whose own files did not change.
2. Run `kustomize build <overlay>` on each affected path. Use Argo CD's Kustomize
   version and build options. For `helmCharts`, the renderer needs Helm and
   `--enable-helm`. Configure the same option in Argo CD where it renders the
   overlay.
3. Review the rendered diff for the intended objects, namespaces and settings.
   Check for unexpected removals before a change reaches an Application with
   pruning enabled. A render verifies composition. Sync and cluster health need
   evidence from the destination.
