---
id: CR-1047
title: Rebuilding fails on Windows when plcc-ng/ already exists
status: To Do
assignee: []
created_date: '2026-12-24 17:06'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/328'
type: fix
project: plcc-ng
ordinal: 38000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A student on Windows gets a traceback and a failed build after some changes to their spec, whenever a `plcc-ng` directory is already there. Their only way out is to delete `plcc-ng` by hand each time.

The traceback ends in `PermissionError: [WinError 5] Access is denied` on `plcc-ng\Python\runtime\__pycache__`, raised by the `shutil.rmtree` in `_copy_runtime` in [python/emit.py](../../../plcc-ng/src/plcc/lang/ext/python/emit.py). The student's project is inside a OneDrive folder. A likely cause, not confirmed, is that OneDrive or another process briefly holds the directory open. Not reproduced: it needs a Windows host.

The Java and JavaScript emitters delete and recopy their runtime the same way, and [make.py](../../../plcc-ng/src/plcc/cmd/make.py) deletes the whole build directory when the spec path changes, so they may fail the same way.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Rebuilding with an existing plcc-ng directory succeeds when removing the old runtime directory, or its __pycache__, is refused with a PermissionError, shown by a test that simulates the refusal
- [ ] #2 The same holds for the Python, Java, and JavaScript emitters
- [ ] #3 When plcc-make cannot delete the build directory after a change of spec path, it recovers or reports which path is blocked and what to do, without a traceback
- [ ] #4 After a rebuild, the runtime directory holds the current runtime files, with no stale ones left over
- [ ] #5 A rebuild after a spec change works on a Windows host
<!-- AC:END -->
