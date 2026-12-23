---
id: CR-1017
title: >-
  Devcontainer marks a hard-coded path safe for git instead of the workspace
  folder
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-10-11 18:31'
updated_date: '2026-12-23 18:52'
labels: []
dependencies: []
type: chore
project: plcc-ng
ordinal: 9000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The devcontainer's containerEnv sets safe.directory for this repo to the literal /workspaces/plcc-ng, while postCreateCommand runs git status in ${containerWorkspaceFolder}. If the checkout is renamed or the workspace folder is customized, git does not trust the real repo and the post-create git status assertion fails. Found by review of the same setup in plcc-ng-demo (CR-1001).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 containerEnv's safe.directory entry for this repo uses ${containerWorkspaceFolder}, not a literal path
- [x] #2 A rebuilt container starts and its post-create git status assertion passes
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Fixed in plcc-ng PR #351 (merge 1804d4c5). containerEnv's safe.directory entry for the repo now uses ${containerWorkspaceFolder} instead of the literal /workspaces/plcc-ng, matching plcc-ng-demo. Evidence: AC #1 is the one-line diff in .devcontainer/devcontainer.json. AC #2: Stoney rebuilt the container from the PR branch on 2026-12-23; postCreateCommand finished without error, and git config --get-all safe.directory listed /workspaces/plcc-ng. All CI checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
