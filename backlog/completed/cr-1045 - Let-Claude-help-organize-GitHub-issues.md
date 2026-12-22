---
id: CR-1045
title: Let Claude help organize GitHub issues
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-22 12:04'
updated_date: '2026-12-22 12:19'
labels:
  - wontdo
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

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Not needed. The container token already reads issues: every ourPLCC repo but pithon.net is public, and a fine-grained token always reads public repos. For posting, Claude drafts the issue and hands over a pre-filled https://github.com/ourPLCC/<repo>/issues/new?title=...&body=... link, which Stoney checks and submits in GitHub, so the token, the agent rules, and the permissions design stay as they are. Comments are drafted for pasting.
<!-- SECTION:FINAL_SUMMARY:END -->
