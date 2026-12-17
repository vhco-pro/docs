---
title: "VH & Co product landing theme"
type: guide
description: "Use the approved notebook reveal, palette variants, and official logo for VH & Co and Content Intelligence."
status: active
---

# VH & Co product landing theme

Use this theme for new VH & Co product landing pages when the product has no
established landing design. Use [VH Midnight](vh-midnight.md) for application
interfaces and documentation reading surfaces.

## Static landing page template

For a static starting point, use the [VH & Co landing page template](https://github.com/vhco-pro/landing-page-template).
The repository is private and requires GitHub access. It includes a sample landing page with an animated VH & Co mark and a local preview command in its README.

## Palette and layout

Use a near-black canvas, white serif display headings, and quiet gray supporting
text. Blue carries the stage lighting. Use `#6b9dff` for the blue accent.

- **VH & Co** uses violet wherever the reference design used orange. Apply it
  to the corresponding light, reflections, and accent controls throughout
  the page. Use `#7952b3` for glow and `#a987db` when an accent needs greater
  foreground contrast.
- **Content Intelligence** uses blue for the corresponding accent colors in
  the hero and lower sections.

Use the [official VH & Co logo](https://vhco.pro/landing/vhco-github.png) in the
header and animated footer of both variants. Give the product name, headline,
explanation, and next action consistent positions. Use the same device geometry
and reveal in both variants. Label sample data near the display.

Check contrast over the actual composited surfaces.

## Notebook reveal

Begin with the notebook visible in the hero. Let normal scrolling open it and
bring the screen into view. Leave enough room for the full scene and the next
section on desktop. Use an open, static screen when reduced motion is enabled
or the viewport is too small for a pinned scene. Keep the preview action
keyboard accessible and check that it reaches the screen.

Review the generic and product versions at the same desktop and mobile sizes.
Check the initial, midpoint, open, and reverse states. Include contrast, focus,
overflow, and reduced motion following the [frontend testing standard](../conventions/frontend-testing.md).
