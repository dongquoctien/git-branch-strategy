---
description: "Remove finished git worktrees and their branches safely: merged branches, plus -develop/-staging copies and feature branches whose ticket is already on master. Deletes a remote branch only if you created it (OMH Git Strategy §12)."
argument-hint: "[worktree-path-or-branch] [--by-ticket]"
---
# Clean Up Worktrees (OMH Git Strategy §12)

**Usage**: `/omh-clean-worktree [worktree-path-or-branch] [--by-ticket]`

Examples:
- `/omh-clean-worktree` — merged pass (branches merged to master), then offer the by-ticket pass
- `/omh-clean-worktree --by-ticket` — only the by-ticket pass (`-develop` / `-staging` copies and leftover feature branches whose ticket is on master)
- `/omh-clean-worktree ELS-123-add-oauth` — clean a specific worktree (after verification)

Parse arguments from: $ARGUMENTS
- Optional: a worktree path or the branch name it holds (else show candidates)
- Optional: `--by-ticket` — skip the merged pass

This is the cleanup counterpart to `/omh-new-worktree`. Worktrees created for a ticket are throwaway workspaces; like the branch itself they must be removed after merge (§12). The skill runs two passes:

1. **Merged pass** — worktrees whose branch is already merged to `origin/master` (including squash-merges).
2. **By-ticket pass** — worktrees whose branch will never merge into master by design (`*-develop*`, `*-staging*` cherry-pick copies) or whose ticket landed through another branch (prototype / fix-round branches), once the ticket's work is verifiably on master.

---

## Rules (from README §12 Branch Lifecycle + §22 Branch Protection)

- **Work branches must be deleted within 3 days of merging to master** (§12) — the same window applies to their worktree directories
- Verify the branch is actually merged to master (merge-commit OR squash) before removing (mirrors `/omh-delete-branch`)
- **Never** remove the **main** worktree — only linked worktrees
- Never remove a worktree with **uncommitted or unpushed** changes without explicit confirmation
- `develop` / `staging` / `master` worktrees (if any exist) are off-limits (§22)
- Removing a worktree and deleting its branch are **two separate decisions** — let the user keep the branch if they want
- **Remote branches: only your own.** Delete `origin/<branch>` only when the **latest** `branch_creation` event for that ref was made by the logged-in `gh` user. A branch someone else created — including one made by Jira's "Create branch" button (`atlassian[bot]`) — keeps its remote; you still remove your worktree and local branch. No creation record → keep the remote.
- **Local branches and worktree folders carry no ownership check** — they live on your machine. The uncommitted/unpushed confirmation still applies: that is about unsaved work, not ownership.
- **Judge by content, not by badges.** A GitHub `MERGED` badge proves nothing after a force-push (develop is force-reset to master from time to time and the badge keeps saying MERGED). Decide with git against a freshly fetched `origin/master`.

---

## Interaction convention — ALWAYS use AskUserQuestion

`header` ≤12 chars, 2–4 options, first = recommended. Bundle independent questions (max 4). Destructive options last with `IRREVERSIBLE:` prefix.

With more than 4 candidates, do not page through them 4 at a time: show the counts and the exceptions in text, then ask **one bulk question** (e.g. "All N (Recommended)" / "All but the ones merged in the last 3 days" / "Cancel"). Name the exceptions (dirty, recent, odd remote state) in the option descriptions.

---

## Workflow

### Step 0 — Preflight

```bash
ME=$(gh api user --jq .login)                                   # who "your own" means
REPO=$(gh repo view --json nameWithOwner --jq .nameWithOwner)
git fetch origin --prune
# master must never have been force-pushed — if it was, ancestry checks prove nothing: STOP and report
gh api "repos/$REPO/activity?ref=refs/heads/master&activity_type=force_push&per_page=5" --jq length
```

- **Other sessions:** if a `ListAgents` tool is available, list the other Claude sessions; never remove the worktree of a ticket another live session is working on.
- **Never `cd` into a worktree** in a command — use `git -C <path>`. A `cd` moves the session's working directory into the tree you are about to remove.
- **Git Bash on Windows:** `grep -P` fails with "supports only unibyte and UTF-8 locales", and a filter built on it silently passes nothing (the run "succeeds" having done nothing). Use `awk` or `grep -E`.
- Long runs (100+ worktrees): write each step's result to a temp TSV and read it back, rather than re-running git per question.

### Step 1 — Enumerate worktrees

```bash
git worktree list --porcelain
```

Parse each entry into `{path, branch, head, is_bare, is_main}`. The **first** entry / the one whose path equals `git rev-parse --path-format=absolute --git-common-dir` parent is the **main** worktree — exclude it from all removal candidates.

Also detect:
- **stale administrative entries** (registered, directory gone) — handled by prune in Step 5, regardless of branch status
- **detached HEAD** worktrees and worktrees **outside the repo's worktree folders** (e.g. another Claude session's scratchpad) — report only, never a default target

If `$ARGUMENTS` names a path or branch → match it against the list and skip to Step 2 for just that one. If no match → report and stop.

### Step 2 — Merged pass: classify each candidate worktree

For each non-main worktree, determine merge status of its branch against `origin/master` (same logic as `/omh-delete-branch` — `git cherry` catches squash-merges):

```bash
# merged via merge-commit?
git merge-base --is-ancestor <branch> origin/master && echo "merged (merge-commit)"
# else merged via squash? (content on master under a different SHA)
git cherry origin/master <branch> | grep -q '^+' || echo "merged (squash)"
# else
echo "unmerged"
```

And whether the worktree is **clean**:
```bash
git -C <wt_path> status --porcelain          # empty = clean
git -C <wt_path> log --branches --not --remotes -1   # any unpushed commits?
```

For every **merged** candidate, also check — a local branch can be "merged" while its remote is not:
```bash
# the remote copy may hold commits the local branch never pulled
git show-ref -q --verify refs/remotes/origin/<branch> && git cherry origin/master origin/<branch> | grep '^+'   # must print nothing
# deleting the remote would close an open PR (e.g. a feature branch PR'd straight into staging)
gh pr list --head <branch> --state open --json number,baseRefName                                              # must be []
gh pr list --head <branch> --state all  --json number,state,baseRefName                                        # show the MERGED master PR in the report
```

Classify each as:
- **merged + clean** → safe to remove (default target)
- **merged + dirty/unpushed** → merged but has local-only changes; warn before removing. Before offering it, check whether those changes exist anywhere else (`git grep` a symbol from the diff on `origin/master` and the ticket's remote branches) and say so — "exists nowhere else" is the fact the user needs
- **merged, but remote has commits not on master, or an open PR from the head** → keep the remote; worktree + local only
- **unmerged** → NOT a merged-pass target (the by-ticket pass may still take it)

If the set is empty:
> "No merged worktrees to clean. Checked all linked worktrees against `origin/master` (includes squash-merges)." — then go on to Step 2b (or Step 5 prune if the user declines).

### Step 2b — By-ticket pass

**Which worktrees:** branches matching `*develop*` / `*staging*` (cherry-pick copies that never merge into master by design), and feature branches (e.g. `DBZ-*`, `OMH-*`) whose ticket landed through another branch.

**Why it is safe once the ticket is on master:** `develop` is force-reset to master from time to time and `staging` is rebuilt from batch branches, so after the ticket reaches master these copies hold nothing master lacks. After a reset you re-merge the master-based feature branch — never an old `-develop` branch, which carries pre-reset history back in.

For each worktree:

1. **Ticket keys** — from the branch name **and** the worktree directory name: `(ELS|DBZ|OMH|OMT|XTN|BTBS|BTCS|AGNT|PP|DS)-<n>`, plus chained numbers (`DBZ-48-59-fix-r4` → `DBZ-48`, `DBZ-59`; `staging-cp-els-2838` → `ELS-2838`). Every key must pass the checks below. No key → keep.
2. **Ticket on master** — either:
   - a **merged PR into master** whose title or head names the key **and** whose merge commit is an ancestor of `origin/master`; fetch the list once: `gh pr list --base master --state all --limit 5000 --json number,title,headRefName,state,mergeCommit`
   - or a master commit whose **subject** names the key (`git log origin/master --format=%s`).

   A key that appears **only in a commit body** does not count — unrelated fixes list other tickets in their body.
3. **Nothing still open** — no OPEN PR into master for any key, and no open PR from this branch (any base).
4. **The branch's own ticket commits landed** — every non-merge commit in `origin/master..<branch>` whose subject names a key must be on master by patch-id (`git cherry origin/master <branch>` marks it `-`) **or** by an identical subject. Look at what is left:
   - develop/staging-only adaptations — a test fitted to the other line's constructor, a progress-file note, "squashed for staging", a route exception that exists on develop only → obsolete, fine to delete
   - real code — a perf fix, a feature, a refactor → **keep** and report the subjects
5. **Every other commit has a copy somewhere else** — step 4 only looks at commits that name the key, but a branch can carry another ticket's work: a branch merged into another feature's base, a `-develop` copy cut from develop before a reset, an old staging snapshot. Check **every** non-merge commit not on master, and count a copy only if it survives this cleanup — the branch's **own** `origin/<branch>` does not count, because it is about to be deleted:
   ```bash
   B=<branch>
   git log origin/master --no-merges --format=%s | sort -u > master-subjects.txt                 # once per run
   git log --no-merges --format=%s --exclude="origin/$B" --exclude=origin/HEAD --remotes \
     | sort -u > other-remote-subjects.txt                                                     # per branch
   git cherry -v origin/master "$B" | awk '$1=="+"' | while read -r _ sha subj; do
     grep -qxF -- "$subj" master-subjects.txt && continue                                      # landed under another sha
     git branch -r --contains "$sha" | grep -vxE "  origin/($B|HEAD.*)" | grep -q . && continue  # on another remote branch as-is
     grep -qxF -- "$subj" other-remote-subjects.txt && continue                                # on another remote branch, rebased
     echo "ONLY COPY: ${sha:0:10} $subj"
   done
   ```
   - nothing printed → no work is lost. If the commits that are not on master sit on another remote branch, say so in the report ("carries 300 ELS-5255 commits, all on `origin/ELS-5253-base`") so the user can see which branch the worktree really belonged to
   - any `ONLY COPY` line → **keep** and list the subjects with their authors. An old staging snapshot can hold the only copy of someone else's commits. A commit squashed into master under another title still prints here, so before reporting, check whether its added lines are already on master (`git grep -qF -- "<line>" origin/master -- <file>` over the commit's added lines). Report "content on master" or "N/M lines on master" next to each one, so the user decides on facts
   - `--exclude` takes `origin/<branch>`, **not** `refs/remotes/origin/<branch>`, when it applies to `--remotes`. The long form matches nothing, and git gives no error, so the branch's own remote is quietly counted as the copy and every commit passes
6. **Clean worktree** — dirty → the Step 4 dirty question.

Present: the count of candidates by group (develop / staging / feature), the kept worktrees with one reason each, then one bulk question.

### Step 3 — Pick worktree(s) to clean

Few candidates (≤ 4) → `AskUserQuestion` with `multiSelect: true`:

```
AskUserQuestion:
  question: "Select merged worktrees to remove"
  header:   "Clean"
  multiSelect: true
  options:
    - "<branch-1>" — description: "merged (squash) | clean | <path>"
    - "<branch-2>" — description: "merged | DIRTY: 2 uncommitted | <path>"
    - "<branch-3>" — description: "ticket on master (#1234) | clean | <path>"
```

More than 4 → the bulk question from the interaction convention. 1 candidate → skip to Step 4.

### Step 4 — Confirm removal scope

Ask once for the whole selection (worktree removal and branch deletion are separate decisions):

```
AskUserQuestion:
  question: "For the selected worktrees, what happens to their branches?"
  header:   "Scope"
  options:
    - "Worktree + local + own remote" (Recommended) — description: "git worktree remove, delete the local branch, delete the remote only where you created it (others' remotes are kept)"
    - "Worktree + local branch only" — description: "Keep every remote branch"
    - "Remove worktree only" — description: "Keep local and remote branches"
```

**If a worktree is dirty/unpushed**, do NOT offer a default-safe removal — require an explicit confirmation first:
```
AskUserQuestion:
  question: "Worktree <path> has uncommitted/unpushed changes. Remove anyway?"
  header:   "Dirty WT"
  options:
    - "Cancel" (Recommended) — description: "Inspect: git -C <path> status. Commit/push first."
    - "Force remove worktree" — description: "IRREVERSIBLE: git worktree remove --force discards uncommitted changes"
```

If the user is **currently inside** the worktree being removed → refuse and tell them to `cd` to the main repo first (you cannot remove the worktree you're standing in).

### Step 5 — Execute

Re-check every candidate **right before** acting on it (still merged / ticket still landed, still clean, still no open PR from the head — re-fetch the open-PR list first). Skip and log anything that changed.

**Remove worktree** (plain remove refuses if dirty — that's the safety we want):
```bash
git worktree remove "<wt_path>"
```
Only if the user explicitly chose "Force remove" in Step 4:
```bash
git worktree remove --force "<wt_path>"
```

**Delete the local branch**:
- merged pass — reuse `/omh-delete-branch` semantics: `git branch -d`, fall back to `-D` only if the cherry-check confirms the content is on master (`-d` also refuses when the remote is gone and the branch is not merged into the *current* HEAD, e.g. the main checkout sits on develop)
- by-ticket pass — `git branch -D`, only after every Step 2b check passed (these branches are not ancestors of master by design)

```bash
git branch -d <branch> || {
  git cherry origin/master <branch> | grep -q '^+' \
    || git branch -D <branch>     # safe: content on master via squash
}
```

**Delete the remote branch — own branches only**:
```bash
creator=$(gh api "repos/$REPO/activity?ref=refs/heads/<branch>&activity_type=branch_creation&per_page=20" \
  --jq 'sort_by(.timestamp) | last | .actor.login // empty')
if [ "$creator" = "$ME" ]; then
  git push origin --delete <branch>
else
  echo "remote kept (created by ${creator:-unknown})"
fi
```
The **latest** creation counts: a branch someone created and deleted a minute later, then you re-created, is yours. Skip entirely if the user kept branches or the remote is already gone.

> Prefer delegating the local-branch deletion to `/omh-delete-branch` if it's available, to keep one source of truth for delete safety. Otherwise inline the logic above.

**Interrupted run:** a `git worktree remove` cut off midway leaves a folder with **no `.git` file**. `git status` inside it then walks up and reports the *parent* repository's state — a false "dirty". Detect it with `[ ! -e "<wt_path>/.git" ]`: run `git worktree prune`, then delete the leftover folder (its content was committed when the run started), then finish the branch steps.

**Deleted a branch that should have stayed?** Do this before `git gc` prunes the objects (by default an unreachable commit lasts about two weeks). The remote's last tip is in the activity log, and the commit is usually still in the local object store:
```bash
sha=$(gh api "repos/$REPO/activity?ref=refs/heads/<branch>&activity_type=branch_deletion&per_page=5" --jq 'sort_by(.timestamp) | last | .before')
git cat-file -e "$sha^{commit}" && git branch "rescue/<branch>" "$sha"        # local safety ref first
git push origin "$sha:refs/heads/<branch>"                                  # restore the remote, only if the user asks
```

**Prune stale entries** (always, at the end):
```bash
git worktree prune
git remote prune origin
```

Log one line per branch (`branch | worktree | local | remote`) to a temp file and build the report from it. If any step fails (branch protection, permission, locked worktree) → surface the error verbatim, do not retry or force.

### Step 6 — Report

Totals first (worktrees removed, local deleted, remote deleted / kept / already gone, stale entries pruned, worktrees left), then the exceptions:
- **Branch**: `<branch>`
- **Worktree**: removed / kept / force-removed
- **Branch local**: deleted / kept
- **Branch remote**: deleted / kept (created by `<login>`) / kept (open PR #n) / already gone
- **Why it qualified**: merged (merge-commit) / merged (squash) / ticket on master (PR #n)
- **Kept by the by-ticket pass**: one reason each (ticket not on master, open master PR, real code not on master, a commit whose only copy is this branch (local or its own remote), live session)
- **Reminder**: if older merged worktrees remain, note the §12 3-day cleanup window

---

## Hard refusals

- Do NOT remove the **main** worktree
- Do NOT remove a worktree for `master` / `develop` / `staging` (§22)
- Do NOT remove the worktree you are currently `cd`'d into — switch to main repo first
- Do NOT use `--force` on `git worktree remove` without explicit confirmation
- Do NOT force-delete an **unmerged** branch — `git branch -D` only after a cherry-check confirms a squash-merge, or after every by-ticket check passed; otherwise ask
- Do NOT remove an unmerged worktree by default — it must be named explicitly in `$ARGUMENTS` or pass the by-ticket checks, and still pass the dirty-tree confirmation
- Do NOT delete a **remote** branch whose latest creator is someone else, or whose creator is unknown
- Do NOT take a `MERGED` badge or a ticket key in a commit **body** as proof that work is on master
- Do NOT count the branch's own `origin/<branch>` as the "other copy" of its commits when that remote is about to be deleted too
- Do NOT remove the worktree of a ticket another live session is working on, or a worktree outside the repo's worktree folders, by default

---

## What this skill does NOT do

- Does not create worktrees (use `/omh-new-worktree`)
- Does not take abandoned worktrees whose ticket never reached master (§12 reviews those separately) — only merged branches and branches whose ticket is verifiably on master, unless explicitly named
- Does not reset develop/staging (use `/omh-reset-develop` / `/omh-reset-staging`)
- Does not close PRs (use `gh pr close` or the Bitbucket UI)
