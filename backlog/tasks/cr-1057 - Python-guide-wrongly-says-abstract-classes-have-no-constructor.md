---
id: CR-1057
title: Python guide wrongly says abstract classes have no constructor
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-25 16:39'
updated_date: '2026-12-26 19:51'
labels: []
dependencies: []
type: docs
project: plcc-ng
ordinal: 48000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A tip in the [Python guide](../../../plcc-ng/docs/language-guide/languages/python.md) says "Abstract classes have no constructor." That is true of the Java and JavaScript targets, but not of Python: [class_file.py.jinja](../../../plcc-ng/src/plcc/lang/ext/python/templates/class_file.py.jinja) generates an `__init__` for every class, abstract ones included, and renders `:init` blocks in it. An author who believes the tip will not use a hook that works, and since v2.0.13 the Java and JavaScript guides say that `:init` on an abstract class is an error, so a reader could assume the same of Python.

Found while working on CR-1055.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The Python guide no longer says that abstract classes have no constructor
- [ ] #2 The Python guide says that ':init' works on an abstract class
<!-- AC:END -->
