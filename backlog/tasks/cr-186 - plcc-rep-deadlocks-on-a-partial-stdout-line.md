---
id: CR-186
title: plcc-rep deadlocks on a partial stdout line
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-08-11'
updated_date: '2026-12-25 18:37'
labels: []
dependencies: []
references:
  - ../../../plcc-ng/dev-docs/specs/2026-12-25-rep-partial-stdout-line-design.md
type: fix
project: plcc-ng
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A semantic action that writes a partial line (no trailing newline) to
stdout deadlocks `plcc-rep` with no diagnostic: no stdout, no stderr, no
exit.

`plcc-rep` runs the generated program as a subprocess and treats its stdout
as a private, line-oriented JSON channel.
[`_read_response`](../../../plcc-ng/src/plcc/cmd/rep.py) reads one line at a time; a
line that fails to parse as JSON (or parses to something without a `kind`)
is printed verbatim and the loop continues, waiting for the next line:

```python
line = raw.decode('utf-8', errors='replace').rstrip('\n')
try:
    record = json.loads(line)
except json.JSONDecodeError:
    print(line)
    continue
```

That works when the stray text ends in a newline — the result record
arrives intact on the next `readline()`. It does not work for a partial
line: the unterminated text merges with the following JSON result line into
one unparseable line, which is printed (destroying the result record), and
`readline()` then blocks forever waiting for a result that will never come.

Measured in both the Python and JavaScript targets, via stdin and via a
`SOURCE` file: `timeout` reports exit 124, with no stdout and no stderr —
the worst available failure mode, since nothing tells the caller what
happened. A student who puts a `print` (or the target-language equivalent)
in a semantic action and forgets the trailing newline gets a hang with no
message, indistinguishable from an infinite loop in their own program.

Note that the newline-terminated case survives only through the
unparseable-line fallback above, which is an accident of the implementation
rather than a supported output channel. It happens to print the raw line
before the real result, which fakes the interleaving a language's `display`
would want.

### Steps to Reproduce

1. A spec whose semantic action for some expression writes a partial line,
   e.g. `sys.stdout.write("7")` with no trailing `\n`.
2. `echo '<partial-write expression>' | timeout 5 plcc-rep`
3. Actual: exit 124, no output at all. Expected: either the partial write is
   surfaced, or `plcc-rep` reports the malformed channel — anything other
   than hanging silently.

### Notes

The narrow fix is for `_read_response` to stop treating an unbounded
`readline()` as acceptable: read incrementally, or bound the wait, or at
minimum detect that the subprocess has gone idle with unterminated data
buffered and report it. Whatever the mechanism, the requirement is that a
partial-line write produce a message rather than a hang.

The wider fix is issue CR-187:
give semantic actions a supported `output` record kind, so nothing they emit
travels as raw stdout in the first place. That would close this off at the
source, but the defensive handling here is still worth having on its own —
user code can always write to stdout directly.

Found while migrating a course language whose `display`, `display#`, `putc`,
`puts`, and `newline` primitives are partial-line writers by design (a
trailing newline is exactly what its separate `newline` expression is for).
That port works around this by buffering all output and returning it as part
of `_run()`'s result rather than writing it directly — a workaround with its
own cost, described in CR-187.

Migrated from plcc-ng #186.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 When a semantic action writes text without a trailing newline and then returns, plcc-rep prints the text on its own line, then the result, and continues the session
- [x] #2 The same holds when the action ends in a LanguageError or a runtime error; a specification error is shown and ends the session
- [x] #3 Under --verbose-format=json the stray text and the record are on separate lines
- [x] #4 Command tests cover the Python and JavaScript targets under a timeout
- [x] #5 The language guide describes how plcc-rep shows stray stdout text
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Changed plcc-rep to split a line that joins stray stdout text to a record: it prints the text on its own line, handles the record as usual, and the session continues. Stray text that Python's json refuses to parse (very long numbers, very deep nesting) no longer ends the session with a traceback. The language guide and the extension guide describe the behavior. Verified by unit tests for each record kind and the JSON format, by command tests on real Python and JavaScript specs under a timeout (both timed out before the fix), and by CI on plcc-ng PR #360, merged 2026-12-25. Known limitation: stray text that itself ends in a complete record of a known kind is taken for the response; a supported way to print is CR-187.
<!-- SECTION:FINAL_SUMMARY:END -->
