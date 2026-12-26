---
id: CR-1047
title: Rebuilding fails on Windows when plcc-ng/ already exists
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:06'
updated_date: '2026-12-26 19:46'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/328'
  - ../../../plcc-ng/dev-docs/specs/2026-12-26-remove-read-only-output-design.md
type: fix
project: plcc-ng
ordinal: 38000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A student on Windows gets a traceback and a failed build after some changes to their spec, whenever a `plcc-ng` directory is already there. Their only way out is to delete `plcc-ng` by hand each time.

The traceback ends in `PermissionError: [WinError 5] Access is denied` on `plcc-ng\Python\runtime\__pycache__`, raised by the `shutil.rmtree` in `_copy_runtime` in [python/emit.py](../../../plcc-ng/src/plcc/lang/ext/python/emit.py). The project is inside a OneDrive folder.

Cause, reproduced on Windows 11 with plcc-ng 2.0.14: while syncing, OneDrive marks the generated directories read-only, and Windows refuses to remove a read-only directory. Waiting does not help; clearing the attribute and trying again does. A rebuild after syncing finished failed 5 times out of 5. With syncing paused, or outside OneDrive, it never failed. The attributes of the student's own directory were not seen, but the error, call, and path match.

Many students are in OneDrive without having chosen it, so we handle this rather than only documenting it.

The Java and JavaScript emitters delete and recopy their runtime the same way, and [make.py](../../../plcc-ng/src/plcc/cmd/make.py) deletes the whole build directory when the spec path changes, so they are probably affected too; not tested on Windows.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Rebuilding with an existing plcc-ng directory succeeds when the system refuses to remove a read-only directory in it, shown by a test whose simulated refusal lasts until the attribute is cleared
- [x] #2 The same holds for the Python, Java, and JavaScript emitters, and for plcc-make when the spec path changes
- [x] #3 When the old output still cannot be removed, plcc-make and the emitters report which path is blocked and what to do, without a traceback, and the next build does not treat the partly deleted output as current
- [x] #4 After a rebuild, the runtime directory holds the current runtime files, with no stale ones left over
- [x] #5 On a Windows host, in a OneDrive folder after syncing finishes, a rebuild after a spec change works for Python, Java, and JavaScript
- [x] #6 The installation page recommends keeping projects outside OneDrive
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Rebuilds now succeed over output that OneDrive marked read-only. A shared helper, remove_tree in src/plcc/build/remove.py, makes a refused item writable and retries; the Python, Java, and JavaScript emitters and plcc-make use it. If something still cannot be removed, the command names the blocked path and what to do. plcc-make deletes the build sentinel before the build directory. The installation page recommends keeping projects outside OneDrive.

Merged in https://github.com/ourPLCC/plcc-ng/pull/361 and released in v2.0.15.

Verified by unit tests that simulate a refusal lasting until the item is writable (AC 1 to 4), and by hand on Windows 11 in a OneDrive folder after syncing finished (AC 2 to 5): with every output directory read-only, 2.0.14 failed with WinError 5 for Python, Java, JavaScript, and a change of spec path, and the branch rebuilt all four with no stale files. With another process using the runtime directory, the build stopped with the new message and recovered once that process ended. bin/release/verify.bash passed for v2.0.15.
<!-- SECTION:FINAL_SUMMARY:END -->
