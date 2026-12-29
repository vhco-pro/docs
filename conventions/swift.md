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

## Command-line tools

Build a Swift command-line tool with Apple's
[swift-argument-parser](https://github.com/apple/swift-argument-parser), not a
hand-written parser. It provides subcommands, typed options, validation, help
and shell completions on macOS, Linux and Windows. Pin it with `exact:` or the
project's existing dependency rule.

- Keep the executable target thin: one `ParsableCommand` or
  `AsyncParsableCommand` per subcommand, shared options in an `@OptionGroup`,
  and input checks in `validate()`. Put behaviour in library targets that tests
  and other entry points can use.
- Follow the [terminal output standard](terminal-output.md) for status,
  colour, plain and machine-readable output. Keep data on stdout and
  diagnostics on stderr, and document the exit codes scripts rely on.
- Give every operation a noninteractive form for automation.
- Test parsing and validation with the parser's own entry points, and test
  the built executable for exit codes and streams. A cross-compiled build is
  not evidence that the tool works on another operating system; verify each
  supported platform natively.

## References

- [Swift Argument Parser](https://github.com/apple/swift-argument-parser)
- [Swift Package Manager test command](https://docs.swift.org/main/documentation/packagemanagerdocs/swifttest/)
- [Swift format](https://github.com/swiftlang/swift-format)
- [SwiftLint](https://github.com/realm/SwiftLint)
