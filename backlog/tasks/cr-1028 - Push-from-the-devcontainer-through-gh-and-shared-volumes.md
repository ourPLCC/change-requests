---
id: CR-1028
title: Push from the devcontainer through gh and shared volumes
status: Done
assignee:
  - '@stoney'
created_date: '2026-10-13 13:54'
updated_date: '2026-12-20 23:17'
labels: []
dependencies:
  - CR-1024
  - CR-1027
references:
  - ../../../dev/dev-docs/specs/2026-10-13-devcontainer-permissions-design.md
type: chore
project: languages-ng
ordinal: 20000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nobody can push from inside languages-ng's devcontainer, so every push happens on the host, and agents can't push a branch or open a PR. The devcontainer's initializeCommand also runs POSIX shell on the host and bind-mounts a host folder, which rules out Windows hosts and Codespaces.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The devcontainer applies the spec's 'How the credential reaches the container' and 'Where the shared clones live', as plcc-ng's does
- [x] #2 bin/install/shared-clones.bash clones dev and change-requests idempotently under flock
- [x] #3 .claude/settings.json denies the commands the spec lists
- [x] #4 .gitattributes starts with * text=auto eol=lf
- [x] #5 CONTRIBUTING.md describes the volumes in place of the ../dev clone
- [x] #6 In a rebuilt local container, a smoke test passes: push a branch and open a PR with gh, list CRs with backlog task list, push a tracker change with bin/push.bash, and see a direct push to main rejected. The full Verification checklist runs only for plcc-ng, in CR-1027, since this repo's devcontainer changes copy plcc-ng's.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-10-13: AC 6 narrowed from the full Verification checklist on three hosts to a smoke test, by the maintainer's decision; CR-1027 runs the full checklist.

2026-10-29: brainstormed; straight port of plcc-ng branch cr-1027-push-from-devcontainer (PR #338). Also ports bin/install/backlog.bash (spec's version check needs it). Tests go in bin/tests/ in this repo's style. Re-check against #338 before the cutover; smoke test (AC 6) runs after it.

2026-10-29: implemented on languages-ng branch cr-1028-push-from-devcontainer, 5 commits (a0bfe56..2acc00b), unpushed; bin/test.bash 214/214; new tests also pass as root. Scripts byte-identical to plcc-ng FETCH_HEAD. Whole-branch review: no Critical/Important. Deferred minors: commit bodies lack 'Part of CR-1028.'; CONTRIBUTING's bin/push.bash should say dev's; org-guide #working-in-a-devcontainer anchor lands with dev's step-3 PR; lock test's wait loop is unbounded (copied from plcc-ng). Next: re-diff against PR #338 before the cutover; merge in the cutover after dev's step 3; smoke test (AC 6) after.

2026-10-30: fixed two of the deferred minors. Every commit now ends with 'Part of CR-1028.', and CONTRIBUTING says dev's bin/push.bash; both were rewritten before any push. Branch is now ba2f24c..39a04e1, bin/test.bash 214/214. Noted the wording on CR-1027. Still deferred: the org-guide anchor, which lands with dev's step 3, and the unbounded lock-test loop, which should be fixed in plcc-ng first.

Copilot review on the PR found two defects in the devcontainer setup copied from plcc-ng (CR-1027): GitHub SSH remotes could not fetch or push with no SSH agent (gh's helper answers only HTTPS), and a failed shared clone failed postCreateCommand, which also skips postStart and postAttach. Both fixed on languages-ng branch cr-1028-push-from-devcontainer in d2fa76b (url.https://github.com/.insteadOf for git@github.com: and ssh://git@github.com/; clone failure now warns and skips backlog). plcc-ng likely has both; check under CR-1027 or a new CR.

2026-12-18, from CR-1029's review: bats.bash leads postCreateCommand's && chain, so an offline first build fails postCreateCommand and skips postStart/postAttach (including the SSH socket removal). plcc-ng-demo fixed it in 6473bee1 (warn and continue); port that here.

2026-12-18: ported plcc-ng-demo's 6473bee1 as 9acec65 on cr-1028-push-from-devcontainer: a failed bats install now warns and postCreateCommand goes on.

2026-12-19, from CR-1030's review: postCreateCommand runs bin/install/backlog.bash inside the 'if shared-clones.bash; then ...' branch with no fallback. Offline with the volumes already filled, shared-clones succeeds but npm cannot install backlog, so postCreateCommand fails and skips postStart and postAttach (the SSH socket removal). Present on languages-ng's pushed cr-1028 (d2fa76b2). plcc-ng-devcontainer fixed it in 06f99741 (CR-1030): wrap the step as { backlog.bash || echo '...' >&2; }; port it here.

2026-12-19: ported plcc-ng-devcontainer's 06f99741 as eb8ef0a on cr-1028-push-from-devcontainer: a failed backlog install now warns and postCreateCommand goes on; CONTRIBUTING says to rerun backlog.bash alone. bin/test.bash 217/217. 9acec65 and eb8ef0a are unpushed.

2026-12-19: pushed 9acec65 and eb8ef0a (from the host); origin/cr-1028-push-from-devcontainer is at eb8ef0a.

2026-12-19: re-diffed against plcc-ng PR #338 (still open, head 7ba33555). backlog.bash and shared-clones.bash byte-identical; tests differ only in this repo's harness (bats-tmpdir, BATS_TEST_DIRNAME); settings.json, lock-file and .gitattributes changes match; devcontainer.json and CONTRIBUTING differ only in repo-specific values (image, features, paths, claude volume, plcc-ng's ghcup/pdm, this repo's bats step). Nothing to port. Re-check if #338 changes again before the cutover.

2026-12-20: smoke test (AC 6) in the rebuilt languages-ng container. backlog task list listed CRs from /workspaces/change-requests (cutover step 7). gh: pushed branch cr-1028-smoke-test and opened draft PR #28, then closed it unmerged and deleted the branch. Direct push to main (fast-forward, --no-verify) rejected with GH013: pull request required and status check Test Languages expected; main unchanged at ac67ebf. This note was pushed from this container with dev's bin/push.bash.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Changed languages-ng's devcontainer to push through gh and the shared volumes, copying plcc-ng's CR-1027 setup (PR #27, ac67ebf). It sets gh as the only GitHub credential helper, rewrites SSH remotes to HTTPS, hides and removes the forwarded SSH socket, mounts ourplcc-dev, ourplcc-change-requests and ourplcc-gh, and grants Codespaces write access to dev and change-requests. bin/install/shared-clones.bash and backlog.bash are byte-identical to plcc-ng's; the deny rules match the spec; .gitattributes starts with * text=auto eol=lf; and CONTRIBUTING describes the volumes. A failed bats, clone or backlog install now warns, and the container still starts.

Verified 2026-12-20: criteria #1-#5 against main ac67ebf, with CI green. Smoke test in the rebuilt container: it listed CRs, opened draft PR #28 with gh (closed unmerged), saw a direct push to main rejected (pull request and Test Languages required), and pushed its own note with bin/push.bash.

Triage: the lock-test loop became CR-1037, porting CR-1036. A clone killed mid-checkout was dropped: it's rare, it shows a warning, and git reset --hard fixes it. The org-guide anchor was settled by dev PR #15. CI already runs bin/tests here.
<!-- SECTION:FINAL_SUMMARY:END -->
