---
name: merge
description: >-
  Merge the current change in the null-hype/worlds repository into main via a
  GitHub pull request with a merge commit, after local tests and the CI proof
  check pass on the exact head being merged. Invoke only when the user has
  explicitly asked to merge or land the change, not merely to review, prepare,
  push, open a PR, or check CI, and not while installing this skill.
disable-model-invocation: true
metadata:
  delta-action: land
---

# Merge a change into worlds

This skill applies only to the `null-hype/worlds` repository. If the current
repository is something else, stop and say this skill does not apply.

Invoking this skill (including via `/merge` or the Merge Change action) is the
merge request. Do not ask again for permission to merge and do not reply that
you are waiting for an explicit merge request. Stop only for genuine blockers
listed below.

The job is finished only when the change is on `origin/main`. Pushing a
branch, opening a PR, or starting CI is not finished. If something blocks the
merge, say plainly that **the change has not been merged** and why.

## Facts about this repo

- GitHub: `null-hype/worlds`, default branch `main`. Use `gh` (it
  authenticates git over HTTPS via `gh auth git-credential`).
- The worktree has two remotes. `origin` is GitHub; `local` is a Delta-managed
  bare mirror. Push and fetch with **`origin`**.
- `main` has no branch protection or rulesets and repo auto-merge is disabled,
  so GitHub enforces nothing. This skill enforces the checks itself.
- Every past PR merged with a merge commit ("Merge pull request #N from …").
  The repo does not delete branches on merge.
- CI: `.github/workflows/proof.yml` ("Exact-world proof") runs on
  `pull_request` with one job, `proof`. It runs
  `dagger call proof export --path runs/proof`, `dagger check -l` (must list
  `registered-delivery` and `jev-agreed`), and
  `bash delivery/pass-session.test.sh`. The skill treats `proof` as a
  required check.

## 1. Preflight

```sh
git remote get-url origin          # must be https://github.com/null-hype/worlds
git status --short
git branch --show-current
git fetch origin
gh auth status
```

- Work out what belongs to the requested change: the current branch's commits
  ahead of `origin/main` plus any related uncommitted edits. If the scope is
  unclear (for example, unrelated edits are mixed in and you can't tell which
  belong to the change), stop and ask. Never stage, stash away, revert, or
  discard unrelated work.
- If there is nothing ahead of `origin/main` and nothing uncommitted, report
  that there is nothing to merge.

## 2. Commit and branch

- If you're on `main`, create a descriptive branch first
  (`git switch -c <topic>` or `fix/<topic>`), carrying the uncommitted work
  along.
- Stage only the change's files by path (`git add <paths>`), never `git add -A`
  blindly. Do not commit `.env`, `runs/`, or other ignored or secret files.
- Commit style, from the repo history: an imperative subject line, a blank
  line, then a prose body explaining why the change was made and what changed,
  wrapped at about 72 columns. End with the session's `Co-Authored-By`
  trailer. Use `git commit -F <file>` or a heredoc, never an editor.

## 3. Local verification

Size the local checks to the change. A failure stops the merge: report it, and
fix it only if the fix is clearly within the change's scope.

- Always, unless the change is docs-only: `npm test`
  (`package.json` `scripts.test`: `bash world/world.test.sh && bash
  delivery/judge.test.sh && pkl test delivery/Reconcile.test.pkl`). It needs
  bash, pkl, restic, and jq on PATH.
- If `examples/`, `world/`, `delivery/` or `dagger/` changed, also run
  `bash examples/proof.sh runs/merge-proof-$(date +%s)` (README, "Run directly
  or judge it again"). Always use a new output directory. `runs/` is ignored
  by git.
- Dagger checks (`dagger check -l`, `bash delivery/pass-session.test.sh`) need
  a running Docker engine (`docker info`). Run them if it's available.
  Otherwise leave them to CI and say so in the PR.

## 4. Publish and open or reuse the PR

```sh
git push -u origin HEAD
gh pr list -R null-hype/worlds --head <branch> --state open --json number,url
```

If no PR exists, create one against `main`:

```sh
gh pr create -R null-hype/worlds --base main --head <branch> \
  --title "<commit-style subject>" --body-file <file>
```

Write the PR body the way PRs #1–#4 are written: the problem, the change, and a
**Verification** section that lists exactly what was run locally and states
plainly what was **not** run (for example, "No Docker engine here, so the
Dagger checks rely on CI"). Reference a Linear or companion PR only when it's
actually known. Never invent one. End with the session's PR attribution line.

If a PR already exists, push to it and update its body if verification changed
(`gh pr edit <n> --body-file <file>`).

## 5. Sync with main and resolve conflicts

```sh
git fetch origin
git merge-base --is-ancestor origin/main HEAD || git merge --no-edit origin/main
```

Conflict policy: **resolve automatically when the intended result is clear.**
Keep both sides' intent and preserve unrelated work. Pause and report the
conflicting files and the open question to the user when:

- the right resolution is ambiguous,
- a resolution would drop someone else's work, or
- it would mean editing verdict rules, credentials or grants beyond the
  change's scope.

After a merge from main, rerun step 3's applicable local checks, commit the
merge, and push. CI must then pass again on the new head.

## 6. Wait for the required check on the exact head

```sh
SHA=$(gh pr view <n> -R null-hype/worlds --json headRefOid -q .headRefOid)
test "$SHA" = "$(git rev-parse HEAD)"
gh pr checks <n> -R null-hype/worlds --watch --fail-fast
gh pr view <n> -R null-hype/worlds --json headRefOid,mergeable,statusCheckRollup
```

Proceed only if all of the following hold:

- `statusCheckRollup` contains the `proof` check with conclusion `SUCCESS`,
  and every other reported check has passed too.
- That result is for `headRefOid == $SHA`, not an earlier push.
- `mergeable` is `MERGEABLE`.

A pending, failed, cancelled, missing or stale `proof` check is **not**
success.

- If `proof` fails, read the log with `gh run view <run-id> --log-failed`.
  Fix it only if the cause is in the change and the fix is clear, then push
  and wait again. Otherwise stop and report.
- Never weaken a check, skip a test, or change the judge's rules to get a
  green result.

## 7. Merge

```sh
gh pr merge <n> -R null-hype/worlds --merge --match-head-commit "$SHA"
```

Use a merge commit, which matches the repo's history. Don't change repo
settings or use admin bypasses. If `main` moved and the merge is refused, go
back to step 5.

## 8. Confirm and clean up

```sh
gh pr view <n> -R null-hype/worlds --json state,mergedAt,mergeCommit
git fetch origin
git merge-base --is-ancestor "$SHA" origin/main
git push origin --delete <branch>
```

- `state` must be `MERGED` and `origin/main` must contain the head.
- Delete the remote branch, because the repo doesn't do that automatically.
- If the worktree is clean, switch to `main` and fast-forward it:
  `git switch main && git merge --ff-only origin/main`. Leave things as they
  are if that isn't safe.

Report the PR URL, the merge commit SHA, which checks passed (local and CI),
and anything that wasn't verified locally.
