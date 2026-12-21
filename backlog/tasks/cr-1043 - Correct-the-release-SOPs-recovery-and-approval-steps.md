---
id: CR-1043
title: Correct the release SOP's recovery and approval steps
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-21 22:00'
updated_date: '2026-12-21 22:45'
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
- [x] #1 The recovery for a failed Semantic release stage depends on whether the tag exists: missing, a fresh normal Release run from main (tag empty); present, the republish dispatch; never Re-run failed jobs. It says why, and how to tell whether the release commit reached main and whether the tag exists
- [x] #2 The SOP no longer claims a fresh run finds no releasable commits once the release commit is pushed
- [x] #3 The pypi environment reference and the 'Cutting a release' steps say the publish job waits for the maintainer's approval, and how to give it
- [x] #4 The version-bump section matches pyproject.toml's major_on_zero = true and a post-1.0 project
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-21: AC 1 reworded while drafting. It asked the SOP to tell 'release commit not on main' (re-run failed jobs) from 'release commit on main, no tag' (fresh run). A fresh run from main is right in both cases, and a re-run is also unsafe once main moves past the run's commit for any reason, so the SOP gives one rule: always a fresh run. It still says how to tell the cases apart, since the reader will ask. The fresh-run behavior was checked with python-semantic-release 9.21.2 against c5da3d52 with pushing disabled, and then by the real 2.0.5 recovery run (50908634934).

2026-12-21: Copilot review on PR #347: a semantic-release failure can leave the tag in place, and a fresh normal run then finds nothing new and publishes nothing. AC 1 and the SOP now make the fresh run conditional on the tag being missing and send an existing tag to the republish dispatch.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Corrected dev-docs/release-sop.md: a failed semantic-release stage is recovered by a fresh normal run from main when the tag is missing and by the republish dispatch when it exists, never by Re-run failed jobs, with commands to tell the cases apart; the false claim that a fresh run finds nothing to release is gone; 'Cutting a release' has an approval step and the pypi reference describes the required reviewer; the version table matches a post-1.0 project. AC 1 was reworded twice (see notes). Verified by reading the merged SOP on main (PR #347, merge 2d30eaea); the fresh-run recovery was proven by the 2.0.5 release.
<!-- SECTION:FINAL_SUMMARY:END -->
