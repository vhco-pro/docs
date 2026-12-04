---
title: "Windows 11 desktop styling"
type: guideline
description: "Build and verify Windows desktop interfaces that follow Windows 11 Fluent Design."
status: active
---

# Windows 11 desktop styling

Read this guide when designing, building or reviewing a Windows desktop
interface. Use Windows 11 Fluent Design as the platform baseline. Apply the
product's identity to its icon and other brand details, and follow the owner's
brief. [Microsoft Windows app design](https://learn.microsoft.com/en-us/windows/apps/design/)

## Set up the theme

- Use the framework's Fluent controls and semantic theme resources where
  available. Follow Windows light and dark mode, accent colour and contrast
  settings. Use theme brushes for text, surfaces, borders and focus states.
- For WPF on .NET 9 or later, set `ThemeMode="System"` on the root
  `Application` in `App.xaml` to enable the built-in Fluent theme. Check
  custom templates and explicit colours for overrides that bypass those
  resources. [Microsoft WPF Fluent theme](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/whats-new/net90#fluent-theme)
- Keep standard Windows title-bar, resizing and keyboard behaviour. Use the
  system UI typeface and framework controls for buttons, inputs and menus.

## Lay out the work

- Put the main task first. Group related settings under short headings and
  use spacing and surfaces to show which controls belong together.
- Use a labelled accent button for the main action. Keep secondary actions
  nearby and give icons accessible names when they carry an action by themselves.
  Pair status colour with words or a meaningful icon.
- Let groups stack and actions wrap at narrow widths. Scroll long forms while
  keeping their Save and Cancel actions visible. Exercise long labels with
  representative content.
- Give each input a label and keep tab order, visible focus, and disabled and
  error states usable across themes.
  [Microsoft Windows accessibility overview](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessibility-overview)

## Verify on Windows

1. Run the affected interface on Windows 11 with representative fixtures.
   Inspect the normal and minimum supported window sizes, light and dark mode,
   a contrast theme, and display scaling above 100%.
2. Use the keyboard to complete the affected task. Check accessible names,
   focus order, clipping, and access to the primary and secondary actions.
3. Keep screenshots of the changed views for review. Record the Windows
   version, tested sizes, themes and scaling, along with any gaps. Report
   compile and automated checks separately from the rendered review.
