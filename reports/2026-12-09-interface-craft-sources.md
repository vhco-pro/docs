# Interface craft sources review, 2026-12-09

A LinkedIn post titled "7 skills that kill AI slop" recommended seven design sources for coding
agents. Its closing advice was to give an agent one reference source and one review skill,
because installing all seven makes the rules fight each other. This report checks each source
against what the [frontend design skill guide](../guides/use-frontend-design-skills.md) already
pins and against the related conventions. It ends with the conflicts between them and how the
guide now resolves each one.

Impeccable and the Vercel review procedure were already pinned and stay the critique vocabulary
and the one review procedure. Taste Skill is newly pinned as a second opinion on art direction,
consulted after the default design pass and never beside it. Concrete rules from Emil Kowalski's
skills, Make Interfaces Feel Better and Taste Skill are rewritten as this repository's own text in
the guide's new [Interaction and motion details](../guides/use-frontend-design-skills.md#interaction-and-motion-details)
section. ThinkUI and Uizze are skipped.

## Review scope

The post's four `lnkd.in` links resolved through LinkedIn's interstitial page to:

| Short link | Destination |
| --- | --- |
| `https://lnkd.in/dH8-iBKB` | `https://github.com/Leonxlnx/taste-skill` |
| `https://lnkd.in/dwCFfJYN` | `https://github.com/emilkowalski/skills` (repository root) |
| `https://lnkd.in/dV_8NdUE` | `https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines` |
| `https://lnkd.in/dstKdHEk` | `https://github.com/jakubkrehel/make-interfaces-feel-better` |

The GitHub sources were cloned and read at these commits:

| Repository | Commit | Commit date | Licence |
| --- | --- | --- | --- |
| `Leonxlnx/taste-skill` | `952435f63acece7d2fcb4b4d3c1786c1c43603e0` | 2026-11-27 | MIT |
| `emilkowalski/skills` | `fba220cc17cf5699e925e6b7eac006c36eed0d00` | 2026-12-08 | MIT |
| `jakubkrehel/make-interfaces-feel-better` | `7e2fab591128e6d41fa03e04f4a4926136c0b3cf` | 2026-12-01 | MIT |
| `vercel-labs/agent-skills` | `5a37a6329fbad3666c3207392a6a7c0110e92efb` | 2026-11-20 | already pinned |
| `vercel-labs/web-interface-guidelines` | `434b7f91364665f2f733b310ec54809bf8f37937` | 2026-10-05 | MIT, already pinned |
| `pbakaus/impeccable` | `0d1c6c67c282c72d9ce8934fa413ccd943304136` | the guide's pin | Apache-2.0 |

ThinkUI and Uizze were read through their public pages: home, pricing, terms, documentation, and
ThinkUI's sources and skills pages. Neither publishes the source of its server. ThinkUI's skills
page names two public skill repositories; those were not read.

## Verdicts

| Source | What it is | Licence and access | Overlap with current pins | Verdict |
| --- | --- | --- | --- | --- |
| ThinkUI | Hosted MCP server returning screenshots, flows, components, animated icons and fonts, plus two small skills | Proprietary service; 12 free calls, then $7.99 a month or $152 once. Components and many icons are MIT, most screenshots are study-only | Reference material only; no review overlap | Skip; harvest one principle |
| Uizze | Hosted MCP server and web library of captured app screens, fonts, icons and design packs | Proprietary service; $36 a quarter, $85 a year or $199 once, no voluntary refunds. Reference content is "for research and comparison" only | Reference material only | Skip; harvest one principle |
| Taste Skill | Opinionated generator for marketing and company websites, with scripts, an asset kit and a Stop hook that runs its own gate | MIT | Overlaps Anthropic frontend-design, Impeccable and the product landing theme | Second opinion and future exploration: pinned, consulted after the default pass; two rules harvested |
| Emil Kowalski's skills | 22 skills; `emil-design-eng` holds the design-engineering rules, `review-animations` is a strict motion review | MIT | `review-animations` and the main skill's required review format overlap the Vercel review procedure | Harvest rules; do not pin |
| Vercel web-design-guidelines | Review skill over a rule snapshot covering accessibility, forms, motion, content and theming | MIT rules, already pinned at the commits above | It is the current review procedure | Keep as the one review procedure |
| Impeccable | Design vocabulary and critique workflow with modes, playbooks and a craft floor | Apache-2.0, already pinned | It is the current critique source | Keep; harvest two craft-floor lines into the new section |
| Make Interfaces Feel Better | One skill on polish details: radii, alignment, shadows, motion, icons, hit areas, with a review output format | MIT | Its review mode overlaps the Vercel procedure | Harvest rules; do not pin |

### ThinkUI

ThinkUI is a hosted MCP server at `thinkui.xyz/mcp` with tools for finding UI references, flows,
components, animated icons and design materials. The site reports 1,565 screenshots from 277
products, 3,802 components and 1,698 animated icons. It authenticates with a bearer key or OAuth.
Only 428 of the screenshots are cleared for redistribution; the rest, including App Store,
GitHub and Vercel captures, are study-only.

A paid, closed service cannot be a shared pin: an agent without a key gets nothing, results
cannot be reviewed at a commit, and most of the corpus may not be copied. Its two skills add an
evidence habit and a six-question gate that the existing design and review steps already cover.
The one rule kept is its framing that a reference is evidence for a decision, not a template.

### Uizze

Uizze is a library of more than 800,000 captured designs with a remote MCP server that returns up
to three screens per query and hosted materials. Its terms state that viewing a reference "does
not grant you permission to copy a product, brand, interface, or protected asset," and forbid bulk
extraction and dataset building. There is no free MCP tier on its pricing page and its source is
not public. It is skipped for the same reasons as ThinkUI. Its documentation states the same
evidence-not-template rule, and the guide now carries it.

### Taste Skill

Taste Skill 2.5 builds company websites to a fixed recipe. Its nine house rules "win over
everything else" and include a hover layer that must never be stripped, a hero entrance on every
page, one or two dealt creative moments per page, and a ban on violet anywhere in a design. It
ships a Stop hook that runs `gate.mjs` and expects Node, Chrome and its own asset kit.

As a default it would fight the existing rules. Its house rules override the owner's brief, VH
Midnight and the product landing theme, and VH Midnight says the style "does not require cards,
summary metrics, blur, animation or a particular page layout", which the mandatory motion layer
contradicts. Its hook also acts beyond consulting a source.

The verdict is second opinion and future exploration. The owner considers the house theme work
in progress and wants to learn from this skill before reworking it. It is the most developed art
direction source of the seven: it has opinions on layout, photography, copy and motion, and
checks them in a real browser. The guide pins it at `952435f` and gives it its own step:
[Second opinion on art direction](../guides/use-frontend-design-skills.md#second-opinion-on-art-direction).
It is consulted when the default pass does not produce a good result or when the owner asks to
explore a direction. It is never run beside the default pass as a second rule set. Each
suggestion is weighed against the brief and the conventions before it is used. Its Stop hook,
its violet ban and its claim to override the brief are not adopted. Opinions that improve a
result are recorded as candidates for the house theme, for the owner to fold in later.

Two rules hold up on their own and went straight into the guide: under reduced motion nothing
stays hidden, and no card or section fades in on scroll by default. The repository's star count
is not evidence of quality.

### Emil Kowalski's skills

The post linked the repository root. The rules it describes, press and hover states, popover
origin, tooltip timing and transitions, are in `emil-design-eng`, with a stricter copy in
`review-animations/STANDARDS.md`. The repository also holds Swift, Expo and library-specific
skills that do not apply here.

The main skill opens with a fixed greeting and requires its own Before/After review table. Pinning
it, or `review-animations`, would add a second review procedure next to Vercel's. Its concrete
rules are well argued and fill a gap the guide had: the guide said to check reduced-motion
behaviour but gave no rule for when or how to animate. The guide now carries the frequency test,
duration ranges, easing directions, trigger origin, the tooltip delay pattern, press scale, the
stagger range and the hover media query, written as our own rules.

### Vercel web-design-guidelines

This is already the guide's review procedure, pinned to its skill commit and to the rule snapshot
at `434b7f9`. The skill at the pinned commit bundles that snapshot rather than fetching the rules
from the network, so the guide's older sentence saying a full invocation fetches the live rules
was corrected. It stays the one review procedure. Two of its lines conflict with other rules
and are resolved below.

### Impeccable

Already pinned for critique, simplification, typography and responsive adaptation. Its craft
floor asks for motion that starts from an already-visible default and rejects one identical
entrance on every section; both lines are now in the new section. Its motion reviewer's duration
bands (100 to 150 ms feedback, 150 to 300 ms routine changes, 300 to 500 ms overlays) agree with
the ranges adopted from Emil Kowalski. The pin at `0d1c6c6` lags upstream `main`; Renovate
handles that separately.

### Make Interfaces Feel Better

A single skill by Jakub Krehel covering concentric radii, optical alignment, shadows instead of
depth borders, interruptible motion, icon animation, tabular numbers, text wrapping, press
scaling, `will-change`, hit areas, icon stroke and states, and motion restraint. It has quick and
full review modes with a verdict, which would compete with the Vercel procedure. Its surface,
alignment, icon and hit-area rules were harvested. Its fixed icon-swap values and the macOS font
smoothing rule were left out as preferences rather than shared rules.

## Conflict check

| Conflict | Sources | Resolution in the guide |
| --- | --- | --- |
| Press scale | Emil Kowalski: `0.97`, range `0.95` to `0.98`. Make Interfaces Feel Better: "Always use `0.96`" | A range of `0.96` to `0.98`, never below `0.95`, off for inline links and dense rows |
| Stagger spacing | Emil Kowalski: 30 to 80 ms. Make Interfaces Feel Better: about 100 ms | 30 to 80 ms, for infrequent group entrances only, never blocking interaction. Impeccable's bounded total stagger supports the shorter value |
| Animated properties | Vercel: animate `transform` and `opacity` only. Impeccable: reach past them to blur, clip-path, mask and shadow | `transform` and `opacity` by default; `filter` and `clip-path` when measured smooth; never layout properties. The guide says how to read the Vercel line |
| Hit area size | Make Interfaces Feel Better: 44 pixels for touch, 40 for dense desktop. Taste Skill: 44 pixels with an 8 pixel gap. WCAG 2.2: 24 pixel minimum. Browser extension guide: at least 24 pixels | 24 pixels is the floor everywhere, with the WCAG spacing exception; 44 for phone and touch-first layouts; aim for 40 in dense desktop toolbars. The extension guide's 24 pixel popup rule stays valid |
| Borders and shadows | Make Interfaces Feel Better and Emil Kowalski: prefer shadows to borders. VH Midnight: use a stronger border for interactive controls, 3:1 boundaries | Replace only borders that suggest depth. Borders that identify a control, divide a structure or show a state stay, at 3:1 |
| Mandatory motion | Taste Skill: a hover layer and hero entrance on every page, never stripped. VH Midnight: animation not required. Emil Kowalski: no animation on high-frequency actions | Taste Skill is a second opinion only, so its motion layer is a proposal. Motion follows the frequency test; the owner's brief and the product's identity decide expression |
| Violet ban | Taste Skill bans violet and lavender in any design | Not adopted; the guide says so in the second-opinion step. The [interface colour guideline](../conventions/interface-colour.md) and the product's identity decide colour |
| Heading and button case | Vercel rule snapshot: Title Case. The [humanize prose guide](../guides/humanize-prose.md) treats title case applied by rule as a tell | The guide marks the Title Case line as not a shared rule; the product's copy style wins |
| Two review procedures | Emil Kowalski's `review-animations` and Make Interfaces Feel Better's review modes beside Vercel's | One review procedure, Vercel's. The guide names the other two and says not to run them beside it; their rules live in the new section |
| Two design references | Taste Skill, ThinkUI and Uizze each want to be the reference source beside Anthropic's guidance and Impeccable | Anthropic's guidance shapes the design and Impeccable critiques it. Taste Skill comes in only after that pass, as a second opinion whose suggestions are weighed, not applied wholesale. Outside screens are evidence only |
| Reduced motion | Vercel: provide a reduced variant or disable. Emil Kowalski: fewer and gentler, not zero | Remove movement, keep short opacity and colour changes that carry state. Both sources accept this |

No harvested rule contradicts the [frontend testing standard](../conventions/frontend-testing.md),
which already requires reduced-motion and touch-path checks; the guide's review step now adds a
slow replay of changed motion. The [React convention](../conventions/react.md) is unaffected.
Emil Kowalski's legacy `useEffect` mount pattern is not adopted; React work follows that
convention.

## Ideas to explore for the house theme

These Taste Skill opinions are candidates for when the owner reworks VH Midnight and the product
landing theme. None is a rule yet; each needs trying against a real product first.

- One system per product: one button pair, one card style, one radius scale and one link look,
  with at most two boxes nested.
- Equal left and right content edges, with every block on the container or grid lines.
- On landing pages, one section per screen at 1440 by 900, with the hero alone on the first
  screen and its main action inside it.
- Show the real product: its own interface as live HTML or real photographs, never a generic
  dashboard or mood stock.
- Real full-colour icons for named tools and products, never drawn look-alikes.
- No caption under an image; licence credits go in one footer line.
- Copy rules: headings name things, buttons pair a verb with an object, at most two hero actions,
  and about 60 to 80 words a screen on software pages.
- One deliberate hero entrance and at most one or two authored moments per page, instead of
  scattered effects.
- Every visual renders at 1440, 1024, 768 and 390 pixels wide, with a still fallback when an
  effect is refused.

## What changed

- The guide pins Taste Skill in a new [Second opinion on art direction](../guides/use-frontend-design-skills.md#second-opinion-on-art-direction)
  step, with a Renovate comment like the other pins.
- The guide gained [Interaction and motion details](../guides/use-frontend-design-skills.md#interaction-and-motion-details)
  with rules for states, hit areas, motion, surfaces and outside references.
- Its review step names the single review procedure, sets aside the Title Case line and adds a
  slow-motion replay.
- Its review step no longer says the Vercel skill fetches live rules; at the pinned commit it
  bundles the same snapshot.
- Its new Sources section attributes the harvested rules. Those links are commit snapshots of
  what was read, so they carry no Renovate comment; the Taste Skill pin in its own step does.

## Sources

- LinkedIn interstitials for `https://lnkd.in/dH8-iBKB`, `https://lnkd.in/dwCFfJYN`,
  `https://lnkd.in/dV_8NdUE` and `https://lnkd.in/dstKdHEk`: the destinations in the table above.
- [ThinkUI home](https://thinkui.xyz/), [pricing](https://thinkui.xyz/pricing),
  [sources](https://thinkui.xyz/sources), [terms](https://thinkui.xyz/terms),
  [docs](https://thinkui.xyz/docs) and [skills](https://thinkui.xyz/skills): service model,
  tools, prices, content licences and the evidence-not-template rule.
- [Uizze home](https://uizze.com/), [pricing](https://uizze.com/pricing),
  [terms](https://uizze.com/terms) and [docs](https://uizze.com/docs): service model, prices,
  refund and copying terms, and the same rule.
- [Taste Skill README](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/README.md)
  and [`SKILL.md`](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/SKILL.md):
  house rules, Stop hook, checklist and never list.
- [Emil Kowalski's skills README](https://github.com/emilkowalski/skills/blob/fba220cc17cf5699e925e6b7eac006c36eed0d00/README.md),
  [`emil-design-eng`](https://github.com/emilkowalski/skills/blob/fba220cc17cf5699e925e6b7eac006c36eed0d00/skills/emil-design-eng/SKILL.md),
  [`review-animations` standards](https://github.com/emilkowalski/skills/blob/fba220cc17cf5699e925e6b7eac006c36eed0d00/skills/review-animations/STANDARDS.md)
  and [UI cheatsheet](https://github.com/emilkowalski/skills/blob/fba220cc17cf5699e925e6b7eac006c36eed0d00/ui-cheatsheet.md):
  the motion and component rules; the cheatsheet added nothing used.
- [Vercel `web-design-guidelines` skill](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/web-design-guidelines/SKILL.md)
  and [rule snapshot](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md):
  the review procedure, its bundled rules, and the Title Case and animated-property lines.
- [Impeccable `SKILL.md`](https://github.com/pbakaus/impeccable/blob/0d1c6c67c282c72d9ce8934fa413ccd943304136/.agents/skills/impeccable/SKILL.md),
  [craft floor](https://github.com/pbakaus/impeccable/blob/0d1c6c67c282c72d9ce8934fa413ccd943304136/.agents/skills/impeccable/reference/craft-floor.md),
  [adapt reference](https://github.com/pbakaus/impeccable/blob/0d1c6c67c282c72d9ce8934fa413ccd943304136/.agents/skills/impeccable/reference/adapt.md)
  and [motion reviewer](https://github.com/pbakaus/impeccable/blob/0d1c6c67c282c72d9ce8934fa413ccd943304136/.agents/skills/impeccable/agents/impeccable_motion_reviewer.toml):
  motion from a visible default, no repeated entrances, 44 pixel touch targets and duration bands.
- [Make Interfaces Feel Better `SKILL.md`](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/7e2fab591128e6d41fa03e04f4a4926136c0b3cf/skills/make-interfaces-feel-better/SKILL.md)
  and [surfaces reference](https://github.com/jakubkrehel/make-interfaces-feel-better/blob/7e2fab591128e6d41fa03e04f4a4926136c0b3cf/skills/make-interfaces-feel-better/surfaces.md):
  the polish, surface, icon and hit-area rules and the review modes.
- [W3C, Understanding SC 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html):
  the 24 pixel floor and its spacing exception, as already cited by the browser extension guide.
