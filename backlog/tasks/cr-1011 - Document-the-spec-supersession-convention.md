---
id: CR-1011
title: Document the spec supersession convention
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-10-10 16:18'
updated_date: '2026-12-23 19:01'
labels: []
dependencies:
  - CR-1012
references:
  - ../../../dev/dev-docs/specs/2026-10-10-org-developer-docs-design.md
type: docs
project: dev
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Design decisions live in specs and are found by searching them, but nothing written down says how a later spec overrides an earlier one. In practice we have both edited merged specs and added ad hoc "superseded" banners, so a reader cannot tell whether a spec is still current or which parts of it were replaced.

The agreed convention: a merged spec is frozen (it may change only on its own branch, during implementation); a newer spec declares what it overrides in a `## Supersedes` section that links each older spec and states the scope (entirely, or which parts); there are no forward "superseded by" links, and readers find superseding specs by searching for the older spec's filename.

The convention applies across all ourPLCC repos, so it belongs in the org developer guide.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The documentation contributors read for spec guidance states that a spec is frozen once its implementation is done (every CR implementing it is Done), and that until then a problem found in its design is fixed in the spec itself, from whichever repo's work finds it
- [x] #2 It states that a newer spec lists each spec it overrides in a `## Supersedes` section, linking the spec and stating the scope (entirely, or which parts)
- [x] #3 It states that specs do not carry forward "superseded by" links, and tells readers to search both the repo's and the org's dev-docs/specs/ for a spec's filename to find anything that supersedes it
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Done in dev PR #22 (merge dccad3fc). The org guide's Specs section (dev/CONTRIBUTING.md) now states the convention. Evidence: AC #1, a spec is frozen once every CR implementing it is Done, and until then a design problem found by any repo's work is fixed in the spec itself; AC #2, a newer spec lists what it overrides in a `## Supersedes` section, linking each spec and stating the scope; AC #3, specs carry no forward "superseded by" links, and readers search both the repo's and dev's dev-docs/specs/ for the filename. AC #1 was reworded on 2026-12-23: Stoney chose freezing when implementation is done over freezing at merge, since a multi-repo spec is implemented after it merges by CRs in other repos. The org-docs spec, still being implemented, was fixed in place to match. plcc-ng's CONTRIBUTING still says "Merged specs are frozen" of its old, fully implemented specs; still true, so left as is. CI passed.
<!-- SECTION:FINAL_SUMMARY:END -->
