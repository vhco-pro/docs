---
title: "Swift conventions"
type: guideline
description: "Choose Swift package and Xcode checks for the platform behaviour under change."
status: active
---

# Swift conventions

Record the Swift or Xcode version the project supports. Use the same toolchain
for local and CI checks where possible. When the repository commits
`Package.resolved`, run package checks against that resolution. Update it
deliberately through the dependency workflow.

## Choose the check by target

- Run `swift test` for Swift Package Manager targets. Use the host OS and SDK
  the target requires. When the checked-in resolution is part of the check, use
  `--disable-automatic-resolution` to fail on a stale `Package.resolved`.
- Run `xcodebuild test` on macOS with the project's shared scheme, destination
  and test plan when the change needs an Xcode app target or Simulator test.
  Keep the result and its destination with the test evidence. If the behaviour
  needs a physical device or Apple service, follow the applicable verification
  path in [remote macOS development](codemagic-remote-macos.md).

## Formatting and linting

Use the repository's existing checks. For a project that needs a Swift formatter
or linter, trial `swift-format` or SwiftLint on that project and review the diff
and findings before making the check required. Keep the selected configuration
and version with the project.

## References

- [Swift Package Manager test command](https://docs.swift.org/main/documentation/packagemanagerdocs/swifttest/)
- [Swift format](https://github.com/swiftlang/swift-format)
- [SwiftLint](https://github.com/realm/SwiftLint)
