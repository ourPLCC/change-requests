---
id: CR-1046
title: Keep the ourPLCC Decisions project complete automatically
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-23 14:54'
updated_date: '2026-12-24 16:45'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/349'
  - >-
    ../../../dev/dev-docs/specs/2026-12-23-decisions-project-automation-design.md
type: chore
project: dev
ordinal: 37000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The leads adopted the ourPLCC Decisions project (plcc-ng#349) to record their decisions on issues across the org; its Needs approval view is their meeting agenda. GitHub's one built-in auto-add rule covers only plcc-ng, so issues in every other repo reach the agenda only if someone adds them by hand, and anything nobody adds is never decided. We want every open issue in the org's active repos on the project within the hour, a way to exempt issues that need no decision, and to hear about it when that automation fails or stops.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 bin/decisions.py adds to project 2 every open issue in a non-archived ourPLCC repo with issues turned on that is not already on it, using only the standard library, with unittest tests run by check.yml
- [x] #2 It fails the run, with a readable summary, when a covered repo lacks approved or no-approval-needed, or when an open issue from an archived repo is on the project
- [x] #3 Each run that gets past the adds rewrites the project short description to the fixed sentence, the README pointer, and "Last checked by ourPLCC Decisions bot: … UTC"
- [x] #4 A dry-run mode prints what it would add and report, and writes nothing
- [x] #5 .github/workflows/decisions.yml runs it hourly at minute 17 and on manual trigger, with a token from the ourPLCC Decisions bot App
- [x] #6 The App exists with org Projects read/write and repo Issues read-only, installed on all repos; its ID and key are org secrets available only to dev
- [x] #7 approved and no-approval-needed exist in every covered repo and are org default labels
- [x] #8 dev has issues turned on; change-requests has them turned off
- [x] #9 The Needs approval view excludes no-approval-needed
- [x] #10 The project README holds the rules: do not remove items, what no-approval-needed means, adding an outside pull request by hand, the archiving rule, and what a stale "last checked" line means
- [x] #11 The org guide Tracking work section says issues about how the org works go to dev
- [x] #12 A real scheduled run on main adds the outstanding issues and updates the "last checked" line
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
dev's README still says to report problems and ideas on the relevant code repository. AC #11 updates only the org guide's Tracking work section, so the README also needs to say that issues about how the org works go to dev.

Interaction with dev#21, the proposal to archive plcc, languages, course-materials, plcc-in-gitpod, plcc-intellij, CCSCNE-2025, CCSCNE-2026, and Course-Template-2024: until those repos are archived, the automation adds their open issues (24 in all) to the Needs approval view, and AC #7 puts both labels in them. AC #2 fits #21's rule that each repo's issues are triaged before it is archived. Decide whether those repos are covered meanwhile, or whether their issues get no-approval-needed.

Evidence (2026-12-24). AC 1-4: bin/decisions.py and tests/test_decisions.py on dev's main; the check run 51413489753 passed. AC 5 and 12: scheduled runs 51447555159, 51493402166 and 51565137140 succeeded on main and updated the last-checked line. They had nothing left to add: the manual runs 51390259576 and 51418739393, using the same code and token, had added the outstanding issues, and a search now finds no open issue missing from the project. AC 8-11: checked on GitHub and in dev's main. AC 6 and 7, not fully checked: the App's token works for all repos and both labels exist in all 14 covered repos, but the org secrets' limit to dev and the org default labels are settings the container's token cannot read. Notes triage: dev's README now says where org issues go; the old repos in dev#21 are covered until archived, with both labels and their issues on the project.

AC 6 and 7 (2026-12-24): the maintainer confirmed in the org settings that the App's ID and key are org secrets available only to dev, and that both labels are org default labels. The project README now says the bot has stopped only if the last check is more than a day old.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Every open issue in the org's active repos is now added to the ourPLCC Decisions project by a scheduled workflow in dev. Verified by three successful scheduled runs, a search that finds no missing issue, and the maintainer's check of the org settings. Known shortfall: the hourly schedule ran only three times between 2026-12-23 17:07 and 2026-12-24 10:25 UTC, so issues can take hours to appear. Accepted by the maintainer; file a new CR if it causes trouble.
<!-- SECTION:FINAL_SUMMARY:END -->
