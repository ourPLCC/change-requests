---
id: CR-1041
title: Document what a host needs to run ourPLCC devcontainers
status: To Do
assignee: []
created_date: '2026-12-21 16:22'
updated_date: '2026-12-21 16:27'
labels: []
dependencies: []
type: docs
project: dev
ordinal: 33000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The org guide's 'Working in a devcontainer' says nothing about preparing the host. Setting up a Windows laptop for the first time took several failed builds, each with a cause the guide could have named. Contributors on any host can also meet surprises that look like faults in the repo.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The guide lists what a Windows host needs before the first build: Git, Docker Desktop with a current WSL, sleep turned off during the build, and more than 8 GB of RAM recommended
- [ ] #2 It names the two VS Code Dev Containers settings to turn off, and when: 'Execute In WSL' (if WSL has its own Docker) and 'Mount Wayland Socket' (if the container fails to start)
- [ ] #3 It says which hosts have been tested (Intel macOS, x86-64 Windows, Codespaces) and that Apple Silicon has not
- [ ] #4 It warns that VS Code's Python extension can send Ctrl+C to a new terminal and interrupt a running command
- [ ] #5 It explains that files hidden by the host's global gitignore can show as untracked in a container
- [ ] #6 The token steps say GitHub adds Metadata read automatically, and the tracker guide's Setup says it is the devcontainer that sets BACKLOG_CWD
<!-- AC:END -->
