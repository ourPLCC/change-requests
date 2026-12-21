---
id: DRAFT-6
title: 'Low-level commands report errors as data, so used alone they look broken'
status: Draft
assignee: []
created_date: '2026-12-21 23:22'
labels: []
dependencies: []
project: plcc-ng
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The low-level (Level 0) commands, such as plcc-tokens, plcc-trees, and plcc-lang-run, put errors on stdout as JSON records alongside their data and exit 0. That is deliberate: a higher-level command such as plcc-rep, plcc-scan, or plcc-parse reads the records and decides what each error means for the session as a whole. But it is only right when a higher-level command is the reader. Run on its own, in a shell or a script, a low-level command that hit an error reports success, and its error goes wherever its data goes. A person or a script has to parse JSON to find out that something failed.

The idea: by default a low-level command prints errors as text on stderr and exits nonzero, as a standalone Unix command would. A command-line option (name to be decided) keeps today's behavior, errors as records on stdout with exit 0, and the higher-level commands pass it whenever they start a low-level one.

Open questions:

- Which commands are low-level for this purpose: every Level 0 command, or only those that emit error records?
- In the default mode, does a command stop at its first error or keep going and exit nonzero at the end? plcc-lang-run is an interactive, line-at-a-time session, unlike the batch filters, and may need a different answer.
- Where does the text for each record kind come from? Today plcc-rep, plcc-scan, and plcc-parse each turn records into text themselves. A shared renderer would let a low-level command's default mode print exactly what a higher-level command prints for the same record.
- Do the higher-level commands keep the rule that errors about the user's language or input go to stdout, so that students who redirect stdout still see them (dev-docs/specs/2026-05-28-039-level-2-errors-to-stdout-design.md)? This idea is about the low-level commands only, and need not reverse that rule; extending it to the higher-level commands would.
- Should a non-interactive plcc-rep run (SOURCE files, not a terminal) exit nonzero when any input produced an error?
- What does the change break? The record protocol is documented, and scripts or downstream tools may run low-level commands directly.
<!-- SECTION:DESCRIPTION:END -->
