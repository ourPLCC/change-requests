---
id: CR-1043
title: Correct the release SOP's recovery and approval steps
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-21 22:00'
updated_date: '2026-12-21 22:05'
labels: []
dependencies: []
type: docs
project: plcc-ng
ordinal: 35000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
dev-docs/release-sop.md misled the 2.0.5 release. Its recovery table says that when the semantic-release stage fails you should fix the cause and 'Re-run failed jobs', because 'a fresh run would find no releasable commits if the release commit was already pushed'. Both are wrong when the stage fails after pushing the release commit but before pushing the tag, as 2.0.5 did on 2026-12-21: a re-run starts from the merge commit, makes a second release commit, and main rejects it as non-fast-forward, while a fresh run from main finds the unreleased fix: commits by tag, makes no new commit, and tags the existing release commit. The SOP also says the pypi environment has no required reviewer and the pipeline runs to PyPI unattended; it now waits for the maintainer's approval. And it describes versioning as pre-1.0 with major_on_zero = false, while pyproject.toml sets major_on_zero = true and the project is at 2.x.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The recovery for a failed Semantic release stage distinguishes 'release commit not on main' (re-run failed jobs) from 'release commit on main, no tag' (start a fresh Release run from main with tag empty, never re-run), and says how to tell them apart
- [ ] #2 The SOP no longer claims a fresh run finds no releasable commits once the release commit is pushed
- [ ] #3 The pypi environment reference and the 'Cutting a release' steps say the publish job waits for the maintainer's approval, and how to give it
- [ ] #4 The version-bump section matches pyproject.toml's major_on_zero = true and a post-1.0 project
<!-- AC:END -->
