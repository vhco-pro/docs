---
title: "Use frontend design skills"
type: guide
description: "Apply design, critique and interface-review guidance to user-facing work in any frontend stack."
status: active
---

# Use frontend design skills

Use this guide when creating or changing a user-facing interface, including static HTML,
generated documentation, web applications and mobile layouts. Apply the repository's existing
design system and the owner's brief first. React work also follows the [React](../conventions/react.md)
and [TypeScript](../conventions/typescript.md) conventions.

Read the relevant pinned upstream skill before using it. These references make the procedure
available to any agent host; they do not install a plugin or run its tooling.

Use the [VH & Co product landing theme](vh-product-landing.md) for new product
landing pages. Other new or restyled interfaces use [VH Midnight](vh-midnight.md)
by default. Follow the product's established identity and the owner's brief.

Browser extension work also follows the [browser extension design guide](browser-extension-design.md):
its platform sources, pinned extension skills and measured popup conventions.

## Design the interface

Use [Anthropic's frontend-design guidance](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/SKILL.md) <!-- renovate: source-ref=main -->
before implementing a new interface or changing a layout. Identify the audience, the task and
the content readers need first. Inspect the existing interface, its real data, typography and
interaction patterns. Decide which parts of the existing identity the task preserves.

Choose hierarchy, type, spacing and layout for that task. Put reference content near its
examples, keep operational controls close to the work, and let marketing pages support their
actual decision. Summary cards, oversized headings and repeated boxes need a useful reading
or interaction purpose. Keeping content inside the viewport is only one check; people must
also be able to read and use it.

Use representative content during design, including long identifiers, nested data, sparse
states and errors. Documentation examples must remain readable. Show multiline programs as
code with actual line breaks, and structured settings in a suitable readable representation.
Preserve intentional escapes and scalar types. Do not globally replace backslash sequences
or present a serialized object as the finished interface.

### Style detail inspectors

Put secondary actions for the selected item in the inspector header, near its title.
An icon works for a familiar action such as focusing a graph on the selected item.
Use a tooltip, an accessible name, a visible keyboard focus ring and an adequate touch target.
Expose the active state of a toggle and keep a visible label when the icon is ambiguous.
Reserve a full-width button for the pane's main action.

Show exact addresses and expressions as selectable monospace snippets. Give them a quiet
background and use syntax colour to distinguish meaningful parts such as prefixes, names
or instance keys. Preserve the full value, including quotes and escapes. Wrap long values
in narrow panes so readers can see and select the whole address.

Show providers and integrations as identity rows. Lead with the display name and its known
icon, with the source or alias below when it helps identify the instance. Use a neutral icon
for an unknown provider and keep its name or source visible. Check both themes and use real
long identifiers when verifying the layout.

## Check web platform support

When choosing or changing an HTML, CSS or browser JavaScript feature, read the
[pinned Modern Web Guidance skill](https://github.com/GoogleChrome/modern-web-guidance/blob/9eb7c2884b645e85d6da1731fcaa96f5146f01a6/skills/modern-web-guidance/SKILL.md) <!-- renovate: source-ref=main -->
and find the relevant pattern in the [published guide catalog](https://developer.chrome.com/docs/modern-web-guidance/guides).
This lookup works in a browser with no agent plugin or CLI setup. For example, when adding a
copy button, use the guide to check how to report a denied clipboard write.

Use [Baseline](https://web.dev/baseline) to check the features the pattern uses against the
project's browser support requirements. Keep the affected task usable where a newer feature
needs a fallback. Verify the behavior and any fallback in the relevant browsers using the
[frontend testing standard](../conventions/frontend-testing.md).

## Critique and adapt

Use [Impeccable](https://github.com/pbakaus/impeccable/blob/6c9c26fa99a6ab37e1547fa6fb393f51ceee853b/.agents/skills/impeccable/SKILL.md) <!-- renovate: source-ref=main -->
for an explicit design critique, simplification, typography pass or responsive adaptation.
Read the relevant playbook and craft guidance at that same commit. Its Read and Operate modes
fit documentation and application screens; expression on a marketing page does not establish
the right hierarchy for an API reference.

Impeccable's full workflow uses a launcher and can download an executable, create design files
or enable hooks. Referencing it grants none of those actions. Use the host's supported setup
only within the task's authority. If the launcher is unavailable or declined, follow the
skill's documented fallback, report that context loading did not run, and inspect existing
project context directly. Distinguish applying inspected guidance from executing the full skill.

## Review the result

Use [Vercel's web-design-guidelines review procedure](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/web-design-guidelines/SKILL.md) <!-- renovate: source-ref=main -->
and the [selected interface rules](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md) <!-- renovate: source-ref=main -->
to review the affected UI before handoff. This shared baseline selects the linked rule snapshot
instead of the skill's floating `main` URL. A full upstream invocation also fetches the live
rules as that skill requests; record the exact revision used and report material differences
from the shared baseline.

Check keyboard access, focus, semantic controls, labels, contrast, touch targets, overflow,
long content, empty states and reduced-motion behavior where applicable. On phones, inspect
the actual reading and interaction flow. A wide table may need stacked definitions, field
inspection or a separate example view. Do not hide content to make an overflow assertion pass.

Open the rendered result at mobile and desktop sizes, exercise its real controls, and inspect
screenshots. Verify any offline contract without network access. Test the relevant output
from its real generator or application, not only a hand-edited mockup. For a remote session,
give the owner a verified reachable private preview URL through the available host workflow.
Preserve unrelated routes and distinguish a design prototype from integrated product output.

## Access, updates and adoption

Retrieve the selected source files and their relative references at the full commits above.
If a required source cannot be read, report the gap. An upstream repository's popularity is
not a quality rating or evidence that an implementation passed review.

Installation, executable downloads, hook changes and persistent agent configuration remain
separate from consulting these sources. If installation is requested, use the host's supported
mechanism and verify the installed revision. Keep upstream license terms with redistributed
material; this guide links to the maintained sources rather than vendoring them.

Update source pins through a reviewed documentation change. Consumer repositories adopt this
guide when their shared-docs pin includes it. Adding the guide on a local branch does not
change an older pinned consumer or establish that every agent complied.
