---
id: CR-1051
title: Stop singling out -v in the usage line of every command
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:06'
updated_date: '2026-12-24 18:36'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/319'
  - ../../../plcc-ng/dev-docs/specs/2026-12-24-command-help-text-design.md
  - 'https://github.com/ourPLCC/plcc-ng/pull/355'
type: fix
project: plcc-ng
ordinal: 42000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The usage line reads `plcc-scan [-v ...] [options] [SOURCE ...]`. It puts `-v` first, though a beginner needs `-h` most. Every command that takes `-v` does the same.

The usage line is not only text: docopt parses the options from it, and `[-v ...]` may be what lets `-v` be repeated. The issue suggests `[options]` alone or `[-h] [options]`; which to use is open.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 No plcc-* command singles out -v in its usage line, and all of them use the same form
- [x] #2 Repeating the flag (-v, -vv, -vvv, and -v -v) still sets the same verbosity levels, shown by a test
- [x] #3 Usage lines in docs/ match the commands
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Usage lines use one form: required options, [options], then positionals. docopt counts a repeated flag only if the usage pattern repeats it, so parse_args adds [-v ...] to the copy docopt parses; help and errors show the plain form. Tests in src/plcc/cli_test.py cover -v, -vv, -vvv, and -v -v; tests/docs/usage_line_test.py compares docs pages with the commands. Merged in https://github.com/ourPLCC/plcc-ng/pull/355, released in v2.0.9. Verified by running those tests on main.
<!-- SECTION:FINAL_SUMMARY:END -->
