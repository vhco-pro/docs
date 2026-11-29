---
title: "Bash and shell scripts"
type: guideline
description: "Check maintained shell scripts and test their command-line behaviour."
status: active
---

# Bash and shell scripts

Follow the shell runtime, quoting and error-handling rules in [coding](coding.md).
Run a pinned ShellCheck on maintained scripts through the repository's existing
check command. Check each script using its declared shell. Keep any suppression
as narrow as the case requires and explain it beside the affected code.

Run the real command in tests. For a command people call, check its exit status
and output on success and on invalid input. For a setup script, also check the
resulting state and what happens on a rerun. Use temporary fixtures and the
repository's existing test runner. Bats is an option for a shell-heavy project
that needs a harness for command tests.

When a repo adopts `shfmt`, commit its formatting settings and use the read-only
check in CI. Keep formatting changes scoped to the files under review.

## References

- [ShellCheck](https://github.com/koalaman/shellcheck)
- [shfmt](https://github.com/mvdan/sh)
- [Bats](https://bats-core.readthedocs.io/en/stable/)
