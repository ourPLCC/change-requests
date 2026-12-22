---
id: CR-191
title: Interpreter resource exhaustion is reported as a specification error
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-08-15'
updated_date: '2026-12-22 11:52'
labels: []
dependencies: []
references:
  - ../../../plcc-ng/dev-docs/specs/2026-12-21-rep-runtime-errors-design.md
type: fix
project: plcc-ng
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
When a program recurses deeply enough to exhaust the target runtime's
call stack, plcc-rep reports it as a `Specification error` and advises
the user to fix their specification:

```
Specification error: RecursionError: maximum recursion depth exceeded
Fix the errors in your specification and re-run.
```

Nothing about the specification is wrong, and nothing about the program
is wrong either in the sense that word usually carries — the program
asked for more stack than the host runtime allows. That is a resource
limit of the interpreter, a third category the protocol has no way to
express. It is currently indistinguishable from a genuine specification
defect, which is what the label and the advice both claim it is.

The ceilings are low enough to reach by accident and they differ sharply
by target, so the same program is fine on two targets and "a
specification error" on the third. Measured downstream on a language with
`letrec`, at direct language-level recursion depth N:

| target | deepest N that worked | first N that failed | reported as |
|---|---|---|---|
| Python | 329 | 330 | `RecursionError: maximum recursion depth exceeded` |
| Java | 2700 | 2800 | `StackOverflowError:` |
| JavaScript | 2800 | 2900 | `RangeError: Maximum call stack size exceeded` |

Python's is roughly an order of magnitude lower than the other two,
because each language-level call costs several interpreter frames (one
for `eval`, one for the closure's `apply`, one or more for primitive
dispatch). CPython's own 1000-frame default therefore buys about 330
levels of the *implemented* language.

Note also the empty message on Java, which renders with a dangling
separator: `Specification error: StackOverflowError: `.

### Steps to Reproduce

Self-contained. Save as `spec.plcc`:

```
token NUM '-?\d+'
skip WS '\s+'
%
<Program> ::= <NUM:num>
%
Python
Program
%%%
def _run(self):
    return str(self._depth(int(self.num.lexeme)))

def _depth(self, n):
    if n == 0:
        return 0
    return 1 + self._depth(n - 1)
%%%
```

```
$ printf '1\n100000\n2\n' | plcc-rep -s spec.plcc
1
Specification error: RecursionError: maximum recursion depth exceeded
Fix the errors in your specification and re-run.
$ echo $?
1
```

The trailing `2` is never evaluated — the session ends. The same input on
the Java and JavaScript targets, with the equivalent `depth` method,
gives `StackOverflowError:` and `RangeError: Maximum call stack size
exceeded` respectively, both also exit 1.

Measured on plcc-ng 2.0.2.

### Notes

**Why this is filed separately from
CR-190.** Both symptoms
arrive through the same branch — the non-`LanguageError` path in each
target's main template, dispatched by `_render_record` in
[`cmd/rep.py`](../../../plcc-ng/src/plcc/cmd/rep.py) — so CR-190's fix would
incidentally change this message too. But the right remedy may differ.
For CR-190, continuing the session is clearly correct. Here it is a real
question: after a stack overflow the Python interpreter is close to its
limit and further evaluation may be unreliable, so ending the session may
be the honest response. What is wrong in every case is calling it a
specification error and telling the user to edit their grammar.

**Suggested direction** (the reporter has no stake in which is chosen):

- A distinct record kind or label for interpreter-resource exhaustion,
  recognizing `RecursionError`, `StackOverflowError`, and `RangeError`
  with a "Maximum call stack" message. The wording should say the program
  recursed too deeply for the target runtime, not that the specification
  is broken.
- Optionally, raise the generated Python interpreter's recursion limit
  (`sys.setrecursionlimit`) so that the three targets' ceilings are closer
  together. That narrows the divergence but does not remove the category,
  so it does not substitute for the above.
- If nothing else, drop the "Fix the errors in your specification and
  re-run" line for this case, and fix the dangling `: ` when the
  exception carries no message.

**Reported from downstream.** Found while porting a course language suite
to plcc-ng; the depth measurements above are that port's, taken across
its three targets on identical source. Its local issue
`ourPLCC/languages-ng 019-python-recursion-ceiling.md` keeps the other
half of the problem — documenting the ceiling so course material stays
inside it — which is downstream's own work. The reproduction above was
rebuilt from scratch against plcc-ng alone.

Migrated from plcc-ng #191.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Stack exhaustion on Python, Java, and JavaScript is reported as a runtime_error with the target's native exception type and message, and the session continues; the reproduction in this CR prints 1, the runtime error, then 2, and exits 0
- [x] #2 A runtime_error or specification_error whose message is empty prints without a dangling separator (e.g. 'Runtime error: StackOverflowError')
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Stack exhaustion is now a runtime_error with the target's native type and message, and the plcc-rep session continues: on merged main (6858842), this CR's reproduction prints 1, "Runtime error: RecursionError: maximum recursion depth exceeded", 2, and exits 0. Java (StackOverflowError) and JavaScript (RangeError) are covered by java-emit.bats and javascript/emit_test.py; Haskell is not tested for stack exhaustion, since GHC's default stack is large. Labels drop the separator when the message is empty (records_test.py: "Runtime error: StackOverflowError"). Delivered with CR-190 in PR #348 under dev-docs/specs/2026-12-21-rep-runtime-errors-design.md; no special label for stack exhaustion, by decision recorded there.
<!-- SECTION:FINAL_SUMMARY:END -->
