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

Use [Anthropic's frontend-design guidance](https://github.com/anthropics/skills/blob/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design/SKILL.md) <!-- renovate: source-ref=main -->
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

Show exact addresses and expressions as selectable monospace snippets. Use the same
highlighter, language grammar and light and dark themes as the product's other code views.
Preserve the full value, including quotes and escapes. Wrap long values in narrow panes so
readers can see and select the whole address.

Show providers and integrations as identity rows. Lead with the display name and its known
icon, with the source or alias below when it helps identify the instance. Use a neutral icon
for an unknown provider and keep its name or source visible. Check both themes and use real
long identifiers when verifying the layout.

## Check web platform support

When choosing or changing an HTML, CSS or browser JavaScript feature, read the
[pinned Modern Web Guidance skill](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/skills/modern-web-guidance/SKILL.md) <!-- renovate: source-ref=main -->
and find the relevant pattern in the [published guide catalog](https://developer.chrome.com/docs/modern-web-guidance/guides).
This lookup works in a browser with no agent plugin or CLI setup. For example, when adding a
copy button, use the guide to check how to report a denied clipboard write.

Use [Baseline](https://web.dev/baseline) to check the features the pattern uses against the
project's browser support requirements. Keep the affected task usable where a newer feature
needs a fallback. Verify the behavior and any fallback in the relevant browsers using the
[frontend testing standard](../conventions/frontend-testing.md).

## Critique and adapt

Use [Impeccable](https://github.com/pbakaus/impeccable/blob/dfc1d237aa85aace4f0a0b5d3dfd14a41626803a/.agents/skills/impeccable/SKILL.md) <!-- renovate: source-ref=main -->
for an explicit design critique, simplification, typography pass or responsive adaptation.
Read the relevant playbook and craft guidance at that same commit. Its Read and Operate modes
fit documentation and application screens; expression on a marketing page does not establish
the right hierarchy for an API reference.

Impeccable's full workflow uses a launcher and can download an executable, create design files
or enable hooks. Referencing it grants none of those actions. Use the host's supported setup
only within the task's authority. If the launcher is unavailable or declined, follow the
skill's documented fallback, report that context loading did not run, and inspect existing
project context directly. Distinguish applying inspected guidance from executing the full skill.

## Second opinion on art direction

[Taste Skill](https://github.com/Leonxlnx/taste-skill/blob/bada7b70eb0c0f0d59ebfeac5c3022d54646b0eb/skills/taste-skill/SKILL.md) <!-- renovate: source-ref=main -->
is the second-opinion source for art direction. The house defaults, VH Midnight and the product
landing theme, are work in progress, and the owner wants to learn from this skill before
reworking them. Consult it when the default design pass is not producing a good result, or when
the owner asks to explore a new direction.

Use it after the default pass, never beside it as a second set of rules. Treat each of its
suggestions as a proposal: weigh it against the owner's brief, the product's identity and the
conventions on this page, then adopt, adapt or drop it, and say which. Its own house rules claim
to win over everything else; here they do not. Its violet ban does not apply, and colour follows
the [interface colour guideline](../conventions/interface-colour.md) and the product. Its Stop
hook and its scripts run only when the owner asks for the skill to be installed, within the
task's authority, as described under [Access, updates and adoption](#access-updates-and-adoption).

When one of its opinions improves a result, record it in the change's notes as a candidate for
the house theme. The owner decides later whether it moves into the defaults. The
[2026-12-09 research report](../reports/2026-12-09-interface-craft-sources.md#ideas-to-explore-for-the-house-theme)
lists the first candidates.

## Interaction and motion details

Apply these rules when building or reviewing controls, overlays, transitions and surfaces. They
are this repository's rules, collected from the sources in the
[2026-12-09 research report](../reports/2026-12-09-interface-craft-sources.md). The product's
design system supplies the actual tokens, curves and radii. Where a pinned skill on this page
gives a different value, this section wins. The accessibility floors below apply even when a
product's design system is looser.

### States

- Give every interactive element a rest, hover, `:focus-visible`, pressed and disabled state, and
  a loading state when its action is asynchronous. Hover, pressed and focus are more prominent
  than rest. Never remove the focus outline without a visible replacement.
- Put hover effects inside `@media (hover: hover) and (pointer: fine)`, because touch devices fire
  hover on tap. Nothing may be reachable only by hovering.
- Pressable controls may scale to between `0.96` and `0.98` on `:active`, over 100 to 160 ms.
  Never go below `0.95`. Leave press scaling off inline links and dense list rows.
- Draw each icon once with `currentColor` and give it its states through colour and opacity, not
  separate assets. Use the outline variant by default and the filled variant for the active or
  selected state when the set has both. Match the icon stroke to the weight of the text beside it,
  and use one icon set on a surface.

### Hit areas

- Every pointer target is at least 24 by 24 CSS pixels, as WCAG 2.2 success criterion 2.5.8
  requires. A smaller target passes only when a 24 pixel circle centred on it intersects no other
  target and no other small target's circle. Inline links in running text are exempt.
- Phone and touch-first layouts use 44 by 44 pixel targets. Dense desktop toolbars aim for 40 by
  40.
- Grow a small control's target with padding or a pseudo-element instead of enlarging what it
  draws. Two targets never overlap. A checkbox or radio and its label form one target.

### Motion

- Decide whether to animate by how often a person sees the motion. Keyboard-initiated actions and
  anything used many times a day, such as a command palette, shortcuts and list navigation, get no
  animation. Hover and other routine feedback gets at most a 150 ms colour or opacity change.
  Occasional overlays get standard motion. Rare moments, such as onboarding, may get more.
- Durations: press feedback 100 to 160 ms; tooltips and small popovers 125 to 200 ms; menus and
  selects 150 to 250 ms; modals, drawers and sheets 200 to 500 ms. Other interface motion stays
  under 300 ms. Exits are no slower than entrances and move less.
- Easing: a strong ease-out for anything entering or leaving, ease-in-out for an element moving
  on screen, linear only for constant progress. Never use ease-in for a response to the user.
  Springs for interface motion use no bounce; keep bounce for drags and gestures that need it.
- Animate `transform` and `opacity` by default. `filter` and `clip-path` are allowed when the
  transition stays smooth on the target devices; never animate width, height, margin, padding or
  position offsets. Name the transitioned properties and never write `transition: all`. Add
  `will-change` only to fix observed first-frame stutter, and only for compositor properties.
- Use CSS transitions for interactive state so the motion can be interrupted and retargeted.
  Keep keyframes for sequences that run once.
- Popovers, menus and tooltips scale from their trigger, through `transform-origin`. Modals stay
  centred. Never animate from `scale(0)`; start at `0.9` to `0.95` together with opacity.
- Delay the first tooltip in a group. Once one is open, its neighbours open at once without
  animation.
- Do not animate content on first render or on page load, except one deliberate entrance. Never
  fade in every section or card on scroll. Stagger only an infrequent group entrance, at 30 to 80
  ms between items, and never block interaction while it plays.
- Content is visible by default and the animation starts from that state. With reduced motion or
  without JavaScript, nothing stays hidden.
- Under `prefers-reduced-motion: reduce`, remove movement: translation, scaling, parallax and
  automatic scrolling. Keep short opacity and colour changes that carry state. Motion that plays
  automatically for more than five seconds next to other content needs a pause or stop control.
- Motion is never the only feedback. Every animated change of state also shows a static cue, such
  as a colour, an icon or a label.

### Surfaces, alignment and type

- Make nested corners concentric: the outer radius is the inner radius plus the padding between
  them. When that padding exceeds about 24 pixels, choose each radius independently from the
  product's scale.
- Replace a border that exists only to suggest depth with a layered, transparent shadow. Keep
  borders that identify a control, divide a structure or show a state, and keep those at a
  contrast of at least 3:1 against adjacent colours.
- Align optically where geometric centring looks wrong. A button with text and a trailing icon
  takes about 2 pixels less padding on the icon side. Shift a play triangle slightly right, or
  better, correct the icon's SVG.
- Use `font-variant-numeric: tabular-nums` for numbers that update or line up in columns. Use
  `text-wrap: balance` on headings and `text-wrap: pretty` on body text where the project's
  Baseline target allows.

### References from other products

A screenshot, flow or component from another product is evidence for a decision, not a template.
Never copy another product's code, copy, imagery or signature effect into the work.

For an interactive dependency graph, topology map or knowledge graph, use the
[graph explorer guide](interactive-graph-explorers.md) for reference screens, layout choices and
the exploration and inspection journey.

## Review the result

Use [Vercel's web-design-guidelines review procedure](https://github.com/vercel-labs/agent-skills/blob/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/web-design-guidelines/SKILL.md) <!-- renovate: source-ref=main -->
and the [selected interface rules](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md) <!-- renovate: source-ref=main -->
to review the affected UI before handoff. At the pinned commit the skill bundles that same rule
snapshot and tells the agent not to fetch rules from the network. If an installed copy uses
other rules, record the exact revision used and report material differences from the shared
baseline.

This is the one review procedure. Do not run a second review skill beside it, such as Emil
Kowalski's `review-animations` or the review mode of `make-interfaces-feel-better`; the rules
this repository takes from them are in [Interaction and motion details](#interaction-and-motion-details),
which wins where they differ from the review rules. The rule snapshot lists Title Case for
headings and buttons; that line is not a shared rule, so follow the product's own copy style.
Its "animate `transform`/`opacity` only" line is read as the default that the motion rules above
describe.

Check keyboard access, focus, semantic controls, labels, contrast, touch targets, overflow,
long content, empty states and reduced-motion behavior where applicable. Walk each changed
control through its states on a fine pointer and on touch. Replay changed motion slowly, for
example at 10 percent speed in the browser's animation tools, to see easing and origin. On phones, inspect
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

## Sources

The rules under [Interaction and motion details](#interaction-and-motion-details) were taken from
these sources at the commits read. They are attribution, not pins to follow; the
[research report](../reports/2026-12-09-interface-craft-sources.md) gives each verdict.

- [Emil Kowalski, `emil-design-eng`](https://github.com/emilkowalski/skills/blob/fba220cc17cf5699e925e6b7eac006c36eed0d00/skills/emil-design-eng/SKILL.md)
  and [`review-animations` standards](https://github.com/emilkowalski/skills/blob/fba220cc17cf5699e925e6b7eac006c36eed0d00/skills/review-animations/STANDARDS.md),
  MIT: animate-or-not by frequency, duration ranges, easing, trigger origin, tooltip delay, press
  scale, stagger spacing, hover media query and reduced motion.
- [Jakub Krehel, `make-interfaces-feel-better`](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/7e2fab591128e6d41fa03e04f4a4926136c0b3cf/skills/make-interfaces-feel-better/SKILL.md)
  and its [surfaces reference](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/7e2fab591128e6d41fa03e04f4a4926136c0b3cf/skills/make-interfaces-feel-better/surfaces.md),
  MIT: concentric radii, optical alignment, shadows for depth, hit areas, icon states and stroke,
  tabular numbers, text wrapping, slow-motion review and motion as never the only feedback.
- [Impeccable craft floor](https://github.com/pbakaus/impeccable/blob/0d1c6c67c282c72d9ce8934fa413ccd943304136/.agents/skills/impeccable/reference/craft-floor.md),
  Apache-2.0: motion from an already-visible default and no identical entrance on every section.
- [Taste Skill](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/SKILL.md),
  MIT, also pinned above as the second opinion: nothing stays hidden under reduced motion, and no
  scroll fade-in on every card.
- [ThinkUI skills](https://thinkui.xyz/skills) and [Uizze documentation](https://uizze.com/docs):
  references are evidence for a decision, not a template.
- [W3C, Understanding SC 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html):
  the 24 pixel floor, its spacing exception and the inline-link exemption.
