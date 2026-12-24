---
id: CR-1052
title: Make the docs navigation agree with page titles
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:06'
updated_date: '2026-12-24 17:49'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/320'
type: docs
project: plcc-ng
ordinal: 43000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The navigation on the left of the docs site and the titles on the pages disagree. The navigation says "Lexical Section" and "Syntactic Section"; the pages say "Lexical specification" and "Syntactic specification", while the third page says "Semantic section". Capitalization differs too: the navigation uses title case ("Quick Start", "Language Guide") and the pages use sentence case, which is this repo's convention.

Which word to use is open. The reporter is undecided: "section" fits how the file is organized, and "specification" is simpler in the textbook.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The lexical, syntactic, and semantic pages use one term, section or specification, in their titles, the navigation, and links to them
- [ ] #2 Navigation labels in mkdocs.yml match their page titles in wording and use sentence case, except where a shorter label is deliberate, such as Home and Overview
- [ ] #3 bin/docs/build.bash passes
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Decided with Stoney 2026-12-24: use "section"; "specification" means the entire file. Done in one PR with CR-185.
<!-- SECTION:NOTES:END -->
