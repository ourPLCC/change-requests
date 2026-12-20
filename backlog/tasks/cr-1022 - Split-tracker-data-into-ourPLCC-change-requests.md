---
id: CR-1022
title: Split tracker data into ourPLCC/change-requests
status: Done
assignee:
  - '@stoney'
created_date: '2026-10-13 13:53'
updated_date: '2026-12-20 22:20'
labels: []
dependencies: []
references:
  - ../../../dev/dev-docs/specs/2026-10-13-devcontainer-permissions-design.md
  - ../../../dev/dev-docs/specs/2026-10-13-change-requests-split-design.md
type: chore
project: dev
ordinal: 14000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Containers are getting push access, and tracker changes are pushed straight to dev's main. But dev's main also holds what every container loads or runs: ORG-AGENTS.md, the git hooks, bin/check.py, and .backlog-version. So one direct push — from a prompt-injected agent, say — could rewrite every agent's instructions and run code in every container. GitHub can only restrict direct pushes by path with push rulesets, which ourPLCC's plan lacks. So the tracker data has to live in a repo of its own that takes direct pushes and holds nothing that runs or instructs, while dev takes changes only through pull requests.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A spec in dev-docs/specs/ defines the split: what moves, how backlog/ history moves, how CR references whose relative depth changes are rewritten, and which old links break when the change-requests name stops redirecting to dev
- [x] #2 ourPLCC/change-requests holds backlog/ with its history, a README, and a .gitattributes, and no hooks, scripts, workflows, or agent instructions; every relative reference that pointed into dev resolves
- [x] #3 dev no longer holds backlog/; bin/check.py requires --root, the hooks check the repo that runs them, and dev's CI checks change-requests on every push and pull request
- [x] #4 Rulesets: dev's main requires a pull request and blocks force-push and deletion; change-requests' main blocks force-push and deletion; all tags are blocked in both
- [x] #5 change-requests' README says it holds work we committed to, while GitHub Issues hold conversations
- [x] #6 The cutover follows the spec's sequence, and the tracker is unavailable only between the freeze and the first rebuilt devcontainer listing CRs from change-requests
- [x] #7 Every workflow in dev declares an explicit, minimal permissions block
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Discovered during implementation (final review): (1) migrate/verify.py:65 runs tracker_root/bin/check.py, which change-requests lacks; a future migration needs it to call dev's check.py with --root. (2) PR 2's CI can pass before ourPLCC/change-requests exists, because the name still redirects to dev; a green run before cutover step 2 proves nothing about the real data. (3) Cutover step 3 must run split_links with --dev pointing at a dev main that has pulled PR 1, or CR-1022's own spec reference is skipped; expect 24 changed, 2 skipped, 4 unmatched (prose in code spans) plus any CRs filed since 2026-10-13.

Cutover step 6 merges dev PR #15 (CR-1021: bin/push.bash and the docs). It is based on cr-1022-check-change-requests, so once the split's PR merges, its diff against main shrinks to CR-1021's own commits; merge it only after that.

Folded in from CR-1023's triage (2026-10-13): dev's .github/workflows/check.yml has no permissions block, though the devcontainer permissions spec requires one in every ourPLCC workflow. This CR already reworks dev's CI.

2026-10-27: cutover prerequisite 3 (link search) run. GitHub search of the org (code, issues, PRs) and a local search of dev and plcc-ng found no URL under the old name into dev's own content. Gap in the split spec's 'Old links': it covers URLs, not short references like ourPLCC/change-requests#N, which after the split point at change-requests' issue or PR N instead of dev's. One found and fixed: CR-1007's final summary now says ourPLCC/dev#1. Before the freeze, rerun the search including short references (grep -rn 'change-requests#' backlog/ in dev, and GitHub search), and consider amending the spec's 'Old links' to name them.

Correction: CR-1007 is not fixed yet. It is in backlog/completed/, and the backlog CLI cannot edit completed CRs (task edit says 'Task not found'). Options: the maintainer edits that one line by hand, or split_links rewrites ourPLCC/change-requests#N to ourPLCC/dev#N during cutover step 3.

CR-1007 fixed by the maintainer by hand (dev commit e4084d4); its final summary now references ourPLCC/dev#1. No other short reference to the old name remains in backlog/.

2026-10-27: split spec amendment for short references committed on dev branch cr-1022-old-short-references (93fe173, from origin/main), unpushed; needs a PR against main before the cutover.

2026-12-19: reran the short-reference search before the freeze. No change-requests#N, change-requests/issues/N, or change-requests/pull/N in dev (all files outside .git and worktrees, except the split spec) or plcc-ng. GitHub issue/PR search for 'change-requests' in the org found 17 PRs; scanning their bodies and issue comments found one reference, dev PR #3's list of what it left as written, inside a code span, so it never links: leave it. Not covered: GitHub code search (needs sign-in) over the repos not cloned here (languages-ng, plcc-ng-demo, plcc-ng-devcontainer, course-materials-ng), and PR review comments.

2026-12-19: closed the gap above. The maintainer ran GitHub code search signed in: org:ourPLCC /change-requests#[0-9]+/ and org:ourPLCC /change-requests\/(issues|pull)\/[0-9]+/ both matched no code anywhere in the org. The short-reference check before the freeze is done: nothing to rewrite.

2026-12-20: cutover done, following the split spec's sequence. (1) Freeze: dev main 1d30f49, HEAD:backlog 91965b0f; host clone clean, nothing unpushed or stashed. (2) ourPLCC/change-requests created public and empty (SHA-1); rulesets 30051913 'default branch' (deletion, non_fast_forward) and 30051957 'tags' (all tags: creation, update, deletion, non_fast_forward), no bypass. (3) Filled from a fresh clone: filter-repo --path backlog/ kept 325 commits, HEAD:backlog 91965b0f (byte for byte); split_links changed 25 (expected 24; all 25 are rewrites to targets that exist in dev, from references added since the count), skipped 2 (../../TEMPLATE.md), 4 unmatched (prose in code spans), committed as 1467a61; README.md and .gitattributes in 421f4c8; check.py --pre-push --root and backlog doctor passed; main pushed at 421f4c8, tree is exactly backlog/, README.md, .gitattributes. filter-repo, split_links, check.py and doctor ran in a scratch clone under plcc-ng's .plans/ (host had no backlog CLI); only filter-repo and the push ran on the host. (4) dev PR #13 lacked the backlog/ deletion and its October CI predated change-requests: merged main (92fcc1b), removed backlog/ (8b67734), and fixed migrate/test_verify, which built its fixture from dev's backlog/ and bin/, and verify.py, which ran the tracker's own bin/check.py (4cecc0a: fixture tracker under migrate/tests/fixtures/, verify runs dev's check.py with --root; settles discovered item 1). CI passed against the real change-requests; merged as 9e62cb2, and main's CI passed. (5) dev rulesets 30053606 'default branch' (pull_request with 0 approvals, deletion, non_fast_forward) and 30053635 'tags' (all tags), no bypass. (6) dev PR #15 brought up to date (65bc87d), CI green, merged as 2443d3d; main's CI passed. Devcontainer PRs merged and containers rebuilt: plcc-ng-demo #9, languages-ng #27, plcc-ng-devcontainer #22 (Release ran, no new version), plcc-ng #338. (7) Thaw: the rebuilt plcc-ng-demo container listed CRs from /workspaces/change-requests; languages-ng's, plcc-ng-devcontainer's and plcc-ng's did too. Also: unset core.hooksPath on the maintainer's host dev clone, since after the split dev's hooks need --root to name a tracker and would reject every dev commit.

Discovered, for triage at close: dev clones made before the split may still set core.hooksPath=.githooks (the old tracker setup); after the split it rejects every commit and push in dev. Contributors moving from the host clone need it unset, or dev CONTRIBUTING's migration should say so.

2026-12-20: split spec's Verification list done. Criteria 2-7 checked against the live state: change-requests' tree is exactly backlog/, README.md, .gitattributes; split_links --check finds 0 references left to rewrite, and all 8 distinct ../../../dev/ targets exist on dev main 2443d3d; check.py without --root exits 2; hooks pass --root $(git rev-parse --show-toplevel); check.yml runs on push and pull_request against change-requests with permissions contents: read; rulesets active with no bypass actors. Rejected-push tests, run by the maintainer from plcc-ng's container with their fine-grained token and --no-verify so GitHub, not a hook, decided: (a) fast-forward push to dev main rejected, GH013 'Changes must be made through a pull request'; (b) force-push of change-requests main back one commit rejected, GH013 'Cannot force-push to this branch'; (c, d) pushing tag ruleset-test to each repo rejected (change-requests: GH013 'Cannot create ref due to creations being restricted'; dev's message scrolled off, but ls-remote shows no tag in either repo). Afterwards dev main still 2443d3d, change-requests main still bd459cc. bin/push.bash pushing a tracker change from a rebuilt container was verified earlier (af0523b and since).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Moved the tracker data out of dev into ourPLCC/change-requests. dev holds what every container loads or runs, so it now takes changes only through pull requests, while tracker changes still push directly. change-requests was filled by git filter-repo --path backlog/, which kept 325 commits with the backlog tree unchanged byte for byte (91965b0f). On top came a link rewrite (1467a61) and a README and .gitattributes (421f4c8), and the repo holds nothing else. In dev (PR #13, 9e62cb2): backlog/ is gone, bin/check.py requires --root, the hooks check the repo that runs them, and CI checks change-requests on every push and pull request, with contents: read. Rulesets, none with bypass actors: dev 30053606 (main needs a pull request; no force-push or deletion) and 30053635 (tags); change-requests 30051913 (main: no force-push or deletion) and 30051957 (tags). The cutover on 2026-12-20 followed the spec's sequence, and the tracker was unavailable only from the freeze until the rebuilt plcc-ng-demo container listed CRs.

Verified by the split spec's verification list on 2026-12-20: the tree holds only the expected files, and check.py and backlog doctor pass; every reference into dev resolves (split_links --check finds 0 left to rewrite; all 8 targets exist); dev's CI passed on main, and check.py without --root exits 2; from a container with the maintainer's token, GitHub rejected a direct push to dev's main, a force-push to change-requests' main, and a tag push to each repo; bin/push.bash pushed tracker changes from a rebuilt container.

Triage: the core.hooksPath item was dropped. Only the maintainer had a pre-split dev clone, and it has been deleted. The org guide's migration says not to commit in such a clone, and the hook's error names the fix. Items found during the work were settled in it: verify.py uses dev's check.py (4cecc0a); PR #13's CI re-ran against the real change-requests; split_links ran against a dev main that had PR 1; a search for short references found none left.
<!-- SECTION:FINAL_SUMMARY:END -->
