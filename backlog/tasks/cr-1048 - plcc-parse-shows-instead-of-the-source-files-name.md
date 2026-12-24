---
id: CR-1048
title: plcc-parse shows - instead of the source file's name
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:06'
updated_date: '2026-12-24 17:12'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/323'
type: fix
project: plcc-ng
ordinal: 39000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
`plcc-parse input` prints `NUM '9' [-:1:1]` where it should print `[input:1:1]`, so with several files the reader cannot tell which one a token came from. `plcc-scan input` gets it right. Reproduced on 2.0.7.

`TreePipeline` in [pipeline.py](../../../plcc-ng/src/plcc/cmd/pipeline.py) runs `plcc-tokens` on stdin without the `--source-name` option, which [scan.py](../../../plcc-ng/src/plcc/cmd/scan.py) passes. `plcc-rep` uses the same pipeline, so its parse errors for a file are affected too.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 plcc-parse with file arguments shows each file name in the tree locations, including when given several files
- [ ] #2 Parse errors from plcc-parse and plcc-rep name the source file they came from
- [ ] #3 Input from stdin is still reported as it is today
- [ ] #4 Examples in docs/ that show these locations match the new output
<!-- AC:END -->
