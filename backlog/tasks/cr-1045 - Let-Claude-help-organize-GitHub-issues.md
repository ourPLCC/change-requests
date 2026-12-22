---
id: CR-1045
title: Let Claude help organize GitHub issues
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-22 12:04'
updated_date: '2026-12-22 12:06'
labels: []
dependencies: []
type: chore
project: dev
ordinal: 37000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Why this exists: project leads triage and decide in GitHub issues, and people may file one issue as a review of several things. Splitting reviews, finding duplicates, and drafting closing comments are useful work for Claude, but the container token grants only Contents and Pull requests. So Claude cannot do that work without Stoney pasting everything by hand.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A spec in dev/dev-docs/specs/ decides what Claude may do with issues and amends the permissions design
- [ ] #2 CONTRIBUTING.md's token instructions include Issues read and write
- [ ] #3 ORG-AGENTS.md says Claude asks before every issue change, never applies approved, and marks what it drafts
<!-- AC:END -->
