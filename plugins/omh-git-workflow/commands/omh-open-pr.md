---
description: "Open a pull request to master: rebase on origin/master, request the standing reviewers, draft until the Jira ticket passes STG QA (OMH Git Strategy §13, §15)."
argument-hint: "[target-branch]"
---
# Open Pull Request to master (OMH Git Strategy §13, §15)

**Usage**: `/omh-open-pr [target-branch]`

Example: `/omh-open-pr` (defaults to `master`)

Parse arguments from: $ARGUMENTS
- Optional: target branch (default `master`)

---

## Rules (from README §13 PR Standards + §15 PR Policy)

**All PR fields are MANDATORY — reviewers must reject PRs missing any field.**

| Field | Required | Notes |
|---|---|---|
| Title | Always | Format: `<type>(scope): description` — conventional commit |
| Summary | Always | 2–5 sentences, what changed and WHY (not how) |
| Changed files / components | Always | List affected services/modules |
| Test evidence | Always | Screenshots, test output, or manual steps |
| Risk level | Always | Low / Medium / High |
| Jira ticket(s) | Always | Linked ticket — PR blocks without it |
| Rebase confirmation | Always | Rebased onto latest master; record the **master SHA** measured against, not just a date (Step 2) |
| Pipeline progress file | Always | `work/features/.progress/<jira-key>.json` committed on the branch — see Step 1b |
| Rollback plan | High risk only | Required when risk = High |
| Migration notes | DB/infra only | For schema/index/infra changes |

**Approval requirements:**
- Work branch → master: 2 approvals (must include Tech Lead)
- Hotfix → master: 1 approval (must be Tech Lead)
- develop: no PR required (direct merge per §6)

**Hard gates before merge:** Build, Unit tests (≥70% coverage), Lint, SonarQube gate.

---

## Workflow

### Step 1 — Inspect branch state

**Fetch first, on its own.** Every check below reads `origin/master`, and that ref is only
as fresh as the last fetch. Run this one command and wait for it:

```bash
git fetch origin master
```

Never put the fetch in the same parallel batch as the commands that read `origin/master`:
the batch has no ordering guarantee, so the reads can land on the pre-fetch ref and a
branch that is behind master then measures as up to date. That turns the Step 2 gate into
a no-op precisely when master has just moved — the case the gate exists for.

Then run these in parallel:
```bash
git branch --show-current
git status --porcelain
git log origin/master..HEAD --oneline
git diff origin/master...HEAD --stat
git rev-list --count HEAD..origin/master
```

Checks:
- Current branch is NOT `master`, `develop`, `staging`, `release/*` — if it is, stop
- Working tree is clean — if not, stop, tell user to commit first
- Branch has at least 1 commit ahead of master — if 0, stop, "nothing to PR"
- Branch name matches `{JIRA-KEY}-*` or `hotfix/{JIRA-KEY}-*` — else warn

Extract:
- Jira key from branch name
- Commit list (for summary generation)
- Files changed (for "changed components" field)

### Step 1b — Require the pipeline progress file

**Every PR must carry `{workDocDir}/.progress/<jira-key>.json`** (`workDocDir` defaults to
`work/features`; read `.claude/backend-webflux-plugin.json` if the repo has one). It is the record
the company grades the ticket on, so a PR without it is incomplete regardless of how small the
change is. The rule covers **every target** — `master` here, and `staging` / `develop` through
`/omh-open-pr-to`, which runs the same check as one of its Step 2 stop conditions.

Check whether the branch has one:

```bash
JIRA_KEY_LC=$(echo "<JIRA-KEY>" | tr 'A-Z' 'a-z')
git diff origin/<target-branch>...HEAD --name-only | grep -E "\.progress/${JIRA_KEY_LC}\.json$"
ls work/features/.progress/${JIRA_KEY_LC}.json 2>/dev/null
```

- **Committed on the branch** → continue; list it in *Changed files / components* (Step 4).
- **Exists but not committed** → stop, tell the user to stage and commit it. Do not `git add` it
  yourself (§ no silent auto-fixes).
- **Does not exist** → the change never ran the `be-*` pipeline. Build one now, do **not** skip the
  field and do **not** open the PR without it.

**No exemption — a SQL-only migration records its review instead of a build.** When the diff is
`.sql` files under `migration/**` and nothing else (`/omh-voc-migration` says so, and the diff is
checked before it is believed), the file still has to exist: the change is graded on the Claude AI
SQL Review of SOP §3, not on a build. Write it with `source: "sql-review"`, replacing `build` with
a `sqlReview` block copied from the review the skill already produced:

```json
"sqlReview": {
  "riskLevel": "Medium",
  "indexUsed": "Yes",
  "fullScan": "No",
  "lockRisk": "Low",
  "estimatedRows": 463,
  "recommendation": "Safe to execute",
  "heavyOp": false,
  "idempotent": true,
  "reviewedAt": "2026-10-19T09:28:00Z"
}
```

Every value is copied from that review block, never re-judged here to fill the file in — the same
rule as `build.result`. If the review has not been run yet, the PR is not ready: run it first. A
diff that touches anything outside `migration/**` `.sql` is an ordinary change and takes
`source: "manual"` with a real `build`.

Also confirm `.progress/.lock` is **not** in the diff — it is a per-run lock, never committed. If
it is, stop and tell the user to remove it from the commit.

#### Building the file for a change that never ran the pipeline

Write `work/features/.progress/<jira-key>.json` with `source: "manual"` (schema:
`backend-webflux-plugin/templates/progress-schema.md` § Optional Fields). Derive every field from
what is actually in the branch:

| Field | Where it comes from |
|---|---|
| `feature` | the Jira key, lowercase — `els-4075` |
| `source` | `"manual"` |
| `createdAt` / `updatedAt` | `date -u +%Y-%m-%dT%H:%M:%SZ` |
| `pipeline.status` | `"implemented"` |
| `pipeline.filesModified` | `git diff origin/<target-branch>...HEAD --name-only` |
| `pipeline.build.command` | the test/build command actually run for this change |
| `pipeline.build.result` | `PASS` / `FAIL` / `NOT_RUN` — see below |
| `pipeline.build.timestamp` | when that command ran |

Omit `scenarios` and `workDocument` — a manual change has no work document, and `0 / 0` would read
as a feature with no tests rather than one that never had scenarios.

**`result` is evidence, not a formality.** Write `PASS` only for a command you ran and watched
succeed. Nothing was run — no JDK here, the module's suite is not runnable in this session, the
user has not run it yet — then it is `NOT_RUN` plus a `note` saying why:

```json
"build": {
  "command": "./gradlew :web-api:test --tests com.oh.api.FooTest",
  "result": "NOT_RUN",
  "note": "no JDK on this machine; build not executed",
  "timestamp": "2026-10-19T04:09:40Z"
}
```

Never invent a `PASS`. The file is read as test evidence by reviewers, it is graded, and it lives
in git history permanently — a fabricated pass is a false verification record, not a placeholder.
`NOT_RUN` with a reason is always the correct answer when nothing ran.

Show the file content and confirm before writing it:

```
AskUserQuestion:
  question: "No progress file on this branch. Create work/features/.progress/<jira-key>.json?"
  header:   "Progress"
  multiSelect: false
  options:
    - label: "Create as shown" (Recommended) — description: "Write the file, then stage and commit it with the PR"
    - label: "Edit build result" — description: "Change the command, result, or note"
    - label: "Cancel" — description: "Stop — the PR cannot be opened without it"
```

### Step 2 — Verify rebase status

Re-fetch before measuring. Step 1 may have run minutes ago, and master moves; a gate that
reads a stale ref is worse than no gate, because it reports a pass.

```bash
git fetch origin master
git rev-list --count HEAD..origin/master
```

- If count > 0 → branch is behind master. **Stop** and tell user:
  > "Branch is N commits behind master. Rebase first: `git rebase origin/master`, resolve conflicts, then re-run."
- Do NOT auto-rebase (may have conflicts).

**Use the two-dot form, `HEAD..origin/master`.** It counts the commits master has that
this branch lacks — how far behind the branch is, which is what the gate asks. The
three-dot form `HEAD...origin/master` counts the symmetric difference, so it includes this
branch's own commits and is never 0 on a branch with work on it. Reading a three-dot count
as "behind" blocks every PR; reading a stale two-dot count as 0 lets a behind branch
through. Both failures are silent, so the command is written out here rather than left to
recall.

**Record the master SHA you measured against, not just the date.** A date cannot be checked;
a SHA can. Put it in the `## Rebase confirmation` section of the body:

```bash
printf 'Rebased onto `origin/master` `%s` (%s), 0 commits behind at that point.\n' \
  "$(git rev-parse --short origin/master)" "$(date +%Y-%m-%d)"
```

**That line is a snapshot and it goes stale.** It records the branch at the moment the PR was
opened; master keeps moving and nothing updates the text. Verified on
`ohmyhotelco/oh-api#2119` (2026-12-09): the body read *"Rebased on `origin/master`
`d36d7d471d` (2026-12-07)"* while the branch was **52 commits behind** — that SHA was no
longer master. A reviewer reading the body would believe the branch was current. So:

- never treat the line in an existing body as evidence — **measure again** with
  `git rev-list --count`
- **re-running this command on a branch whose PR is already open**: measure, and when the
  count is now > 0, stop exactly as for a new PR, then rewrite the section with the fresh SHA
  after the rebase. Do not leave the old line in place next to new commits

**GitHub will not catch this for you.** The `branch-master` ruleset on `ohmyhotelco/oh-api`
(active, read 2026-12-09) enforces reviews and code-owner approval but carries **no
`required_status_checks`**, so there is no strict up-to-date requirement: `#2119` at 52
commits behind and `#1043` at 1471 behind both report `mergeStateStatus=CLEAN` and
`mergeable=MERGEABLE`, i.e. mergeable as they stand. This gate is the only thing stopping a
stale merge, which is why it is not optional.

**A clean `git merge-tree` is not proof the rebase is unnecessary.** On `#2119` merge-tree
reported no textual conflict, yet both sides had modified the same four files
(`web-api/.../application-test.yml`, three `application-localtest.yml`). Config merged
without a marker can still be wrong at runtime, and that only shows up on STG. Report such
overlaps rather than using them to argue the branch is fine:

```bash
base=$(git merge-base HEAD origin/master)
comm -12 <(git diff --name-only $base HEAD | sort) \
         <(git diff --name-only $base origin/master | sort)
```

### Step 3 — Fetch Jira ticket details

```
mcp__mcp-atlassian__jira_get_issue(issue_key=<extracted-key>,
                                   fields='summary,issuetype,description,status,subtasks')
```

Extract:
- Summary (for PR title suggestion)
- Issue type → maps to commit type: Bug → `fix`, Story/Task → `feat`, Improvement → `refactor`
- Description (for PR summary context)
- **Status** — decides whether the PR opens as a draft (Step 7). Ask for it explicitly: the
  default field set of `jira_get_issue` does not reliably include it.

If no Jira key in branch name or ticket not found → stop, ask user to provide ticket.

### Step 4 — Derive PR fields

**Title** — conventional commit format:
- Use the type of the most recent commit, OR derive from Jira issue type
- Scope = primary touched module (see §14 scope list: `auth`, `payment`, `search`, `booking`, `infra`, `ui`, `api`, `notification`)
- Subject from Jira summary, rewritten in imperative mood, lowercase, no trailing period
- Example: `feat(auth): add Google OAuth login`
- **VOC override**: if the caller passes an explicit title (e.g. `/omh-voc-migration` supplies
  `VOC(<JIRA-KEY>): …`), use it verbatim — do NOT re-derive a conventional-commit title. VOC /
  data-migration PRs use the `VOC(<JIRA-KEY>):` prefix and also get the `VOC` repo label (Step 7).

**Summary** (2–5 sentences):
- What changed + why (business impact / user-facing reason)
- Reference the Jira ticket context
- Do NOT explain how the code works

**Changed files / components**:
- Group files by service/module
- Format: `- <service>: <files or component names>`

**Test evidence** — call `AskUserQuestion` (do NOT ask open-ended):

```
AskUserQuestion:
  question: "What test evidence do you have? (mandatory per §13)"
  header:   "Test evid"
  multiSelect: true
  options:
    - label: "Unit test output" (Recommended) — description: "I run the test suite now and capture output"
    - label: "CI build link" — description: "Paste URL via Other"
    - label: "Manual test steps" — description: "Describe steps taken (Other for free-text)"
    - label: "Screenshots" — description: "Embed images in the PR body (local files or Jira attachments)"
```

Note: if user picks nothing / only "Other: none available" → flag the PR body as *"⚠️ Test evidence: pending — requires Tech Lead sign-off per §13"*. Never fabricate evidence.

**Write the section with a line per environment.** `/tom-pr-post` checks for `## Test evidence`
before it announces the PR, and the reviewers read the DEV/STG split to know how far the work
got. Keep both lines even when one is empty — an absent line reads as forgotten, a `not yet`
line reads as a fact:

```markdown
## Test evidence

- **DEV**: <what was run and the result — unit test output, the manual steps, a CI link>
- **STG**: <the QA round and its result, or `not yet — ticket is <Jira status>`>
```

The STG line and the draft decision come from the same fact, so they must agree: a PR opened as
a draft (Step 6b) cannot claim a passed STG round, and `Ready for Prod` means the STG line says
what QA verified. Never write a result QA has not posted.

#### Step 4b — Embed screenshots (only if "Screenshots" was chosen)

GitHub has no official API for attaching images to a PR body, so use the bundled
helper, which drives the same `uploads.github.com` endpoint the web UI uses:

```bash
${CLAUDE_PLUGIN_ROOT}/scripts/pr-attach-images.sh --help
```

**GitHub only.** If `origin` is Bitbucket the script exits 1 with a warning — that is
expected. Fall back to attaching the images to the Jira ticket and linking it from the
*Test evidence* section; do not try to work around it.

**Always confirm before uploading** — the upload is outward-facing and cannot be undone
from the CLI. Ask where the images come from:

```
AskUserQuestion:
  question: "Where should the screenshots come from?"
  header:   "Screenshots"
  multiSelect: false
  options:
    - label: "From the Jira ticket" (Recommended) — description: "Pull image attachments off <JIRA-KEY> and embed them"
    - label: "Local files" — description: "Give paths (e.g. from /tom-dev-flow:tom-snapshot); paste via Other"
    - label: "Both" — description: "Jira attachments plus local files"
    - label: "Skip images" — description: "Use text evidence only"
```

Then preview with `--dry-run` and show the user the exact file list before uploading:

```bash
# Jira attachments (needs JIRA_URL / JIRA_USERNAME / JIRA_API_TOKEN in env)
"${CLAUDE_PLUGIN_ROOT}/scripts/pr-attach-images.sh" \
  --jira <JIRA-KEY> --width 700 --title "Test evidence" --dry-run

# Local files
"${CLAUDE_PLUGIN_ROOT}/scripts/pr-attach-images.sh" \
  --width 700 --title "Test evidence" --dry-run shot1.png shot2.png
```

Confirm the list, then re-run **without** `--dry-run` and capture stdout:

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/pr-attach-images.sh" \
  --jira <JIRA-KEY> --width 700 --title "Test evidence" > /tmp/evidence.md
```

Paste that Markdown into the *Test evidence* section of the PR body.

Notes:
- `--width 700` keeps screenshots readable without dominating the page; GitHub derives
  the height, so aspect ratio is preserved. Omit `--width` for full size.
- `--jira-only a.png,b.png` narrows which attachments are taken; without it every image
  on the ticket is pulled. Prefer naming them — QA tickets often carry dozens.
- Images render for logged-out viewers, so external reviewers can see them.
- Progress goes to stderr and Markdown to stdout, so redirecting gives a clean fragment.
- If the script exits 2, the upload endpoint failed. It is undocumented and may have
  changed — do NOT retry in a loop. Fall back to linking the Jira ticket, and tell the
  user the endpoint appears to be broken.

**Risk level** — infer a default, confirm via `AskUserQuestion`:

Print the inferred level and reason first (e.g. *"Inferred: Medium — touches shared `auth/` utilities"*), then:

```
AskUserQuestion:
  question: "Confirm risk level"
  header:   "Risk"
  multiSelect: false
  options:
    - label: "Keep inferred (<X>)" (Recommended) — description: "Use the auto-inferred level"
    - label: "Low" — description: "Isolated, single module, easily reverted"
    - label: "Medium" — description: "Shared utilities, multiple modules, external deps"
    - label: "High" — description: "Cross-service, DB migration, auth/payment/booking core — requires rollback plan"
```

- **Low**: single module, no shared deps, easily revertible
- **Medium**: touches shared utilities, multiple modules, external service calls
- **High**: cross-service, DB migration, auth/payment/booking core, or hard to revert

Triggers for High automatically:
- Any file in `auth/`, `payment/`, `booking/` critical paths
- Any `*.sql`, migration files, schema changes
- Any change in `infra/`, CI/CD configs
- Dependency version bumps on core libs

**Rollback plan** (if High): ask user to describe how to revert. Do NOT auto-generate.

**Migration notes** (if DB/infra): ask user for:
- Estimated run time
- Zero-downtime status
- Rollback SQL / procedure

### Step 5 — Show PR preview & confirm via AskUserQuestion

Print the full PR body first as a readable block:
```
──────────────────────────────────────
Title:  <title>
Target: <branch>  |  Source: <branch>
Risk:   <Low|Medium|High>
──────────────────────────────────────
<body preview>
──────────────────────────────────────
```

Then call `AskUserQuestion`:

```
AskUserQuestion:
  question: "Create this PR?"
  header:   "Create PR"
  multiSelect: false
  options:
    - label: "Create as shown" (Recommended) — description: "Push branch and open PR now"
    - label: "Edit title/summary" — description: "Revise PR title or summary text"
    - label: "Change risk or add plan" — description: "Change risk level or add rollback/migration notes"
    - label: "Cancel" — description: "Don't create PR"
```

Handle the sub-flows:
- **Edit title/summary** → `AskUserQuestion` with options `["Title", "Summary", "Both"]`, then free-text via Other
- **Change risk or add plan** → `AskUserQuestion` with options `["Risk level", "Rollback plan", "Migration notes", "All of these"]`
- Always re-show preview and re-prompt until user picks "Create as shown" or "Cancel"

**Length budget — a long body makes the review worse, not better.** Measured on two real
PRs in these repos: the longer body (6406 characters over 8 sections) drew five findings
from the reviewer's AI and **three were "deferred"** — one of them restating a risk the
body's own Rollback plan had already explained at length. The shorter body (3945
characters) covered a bigger change and drew none. Writing it long did not prevent the
finding; it produced one. Reviewers skim, and a bot scores the diff whatever the prose says.

| Section | Budget | Rule |
|---|---|---|
| Summary | **≤ 600 chars** | What broke, the number that proves it, what this changes. No history |
| Changed files | **≤ 500** | One line per file: `path` — the change in a clause, not a sentence |
| Jira | 1 line | |
| Test evidence | **≤ 400** | The result, not the procedure |
| Risk level | **≤ 200** | `<Low\|Medium\|High> — <one clause>` |
| Rebase confirmation | 1 line | |
| Rollback plan | **≤ 300, high-risk only** | **One paragraph, no numbered steps.** Name the target build and the one thing that must not happen |
| **Whole body** | **≤ 2500 chars** | Over budget → cut, do not reword |

**What never goes in the body:** notes aimed at people rebasing other branches, a decision
log, the reasoning that led to the approach, or anything a reviewer cannot act on in this
PR. In the measured case, 775 characters went on two sibling branches that had no PR open —
the reviewers could do nothing with it. Put that in a PR comment after opening, or on the
ticket.

**Before creating, count it:** `python -c "import sys;b=sys.stdin.read();print(len(b))"` on
the body. Over 2500 → say which section is over and cut it; never ask the user to approve a
body that is over budget.

Template:
```markdown
## Summary
<2–4 sentences, ≤600 chars>

## Changed files / components
- <service>: <components>
- work/features/.progress/<jira-key>.json: pipeline progress (<pipeline|manual|sql-review> source)

## Jira
<JIRA-KEY>: <ticket-summary-link>

## Test evidence
<screenshots / test output / manual steps>

## Risk level
<Low | Medium | High> — <justification>

## Rebase confirmation
Rebased onto `origin/master` `<short-sha>` (<YYYY-MM-DD>), 0 commits behind at that point.

<!-- High-risk PRs only -->
## Rollback plan
<one paragraph, ≤300 chars: the rollback target build, and the one thing that must not happen>

<!-- DB/infra changes only -->
## Migration notes
- Estimated run time: <X>
- Zero-downtime: <yes/no>
- Rollback: <SQL or procedure>
```

The PR body ends here. **Never** append an AI-assistant attribution line —
no `Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>`,
no `🤖 Generated with Claude Code`, no equivalent tool footer (§13 "No AI /
tool attribution in the PR body").

### Step 6 — Push branch

```bash
git push -u origin <branch-name>
```

- If branch already pushed and diverged → ask user. Do NOT auto force-push.
- If up-to-date → skip push, proceed.

### Step 6b — Draft or ready for review? (master PRs only)

**A PR into `master` opens as a draft until QA has signed the ticket off on STG.** The Jira
status is the signal:

| Jira status | PR opens as |
|---|---|
| `Ready for Prod`, `Deployed in Prod`, `Done`, `Closed` | **ready for review** |
| anything earlier — `In progress`, `Merged`, `IN REVIEW` | **draft** (`--draft`) |

`IN REVIEW` is **not** sign-off: it covers both the Dev QA round and the Stg QA round, and QA
can still send the work back. Only `Ready for Prod` means the STG test passed. Compare status
names **case-insensitively** — ELS returns `IN REVIEW` in capitals while the workflow
documents it as `In review`, and never branch on `statusCategory`: `Ready for Prod` sits in
the `In Progress` category, not `Done` (both verified on ELS 2026-12-07).

**Why draft and not just a note:** a draft cannot be merged and does not sit in a reviewer's
queue. Opening a reviewable PR before STG passes asks four people to read code that QA may
still reject, and the cost lands on them, not on the author.

**Exception — VOC and data-only PRs open ready for review.** Those change data or
configuration rather than product behaviour, so there is no STG QA round to wait for. Treat a
PR as VOC when **either** holds:

- the title starts with `VOC(` — e.g. `VOC(ELS-5055): Shorten booking …`
- the `VOC` label was requested for it (Step 7)

```bash
# Lower-case the status first: a per-pattern [Rr] class misses FOR in "READY FOR PROD".
s=$(printf '%s' "$jira_status" | tr '[:upper:]' '[:lower:]')
case "$title" in
  VOC'('*) draft="" ;;                                   # VOC: ready for review
  *) case "$s" in
       "ready for prod"|"deployed in prod"|done|closed) draft="" ;;
       *) draft="--draft" ;;
     esac ;;
esac
```

**Only for `--base master`.** A PR into `develop` or `staging` is an intermediate step and is
never drafted by this rule.

**Say which it was and why in the Step 9 report** — `draft (ELS-1234 is IN REVIEW)` or
`ready for review (ELS-1234 is Ready for Prod)`. A draft with no stated reason reads as a
mistake and someone will flip it.

**Flipping it later.** When QA moves the ticket to `Ready for Prod`, the PR does not follow by
itself:

```bash
gh pr ready <pr-number>            # draft  -> ready for review
gh pr ready <pr-number> --undo     # ready  -> draft
```

Read the state back — `gh pr view <n> --json isDraft` — and report what it actually says, not
the exit code (same reason as Step 7b).

### Step 7 — Create the PR

**Detect remote** (Bitbucket vs GitHub) from `git remote get-url origin`:

**Bitbucket (ohmyhotel workspace):**
```
mcp__bitbucket__createPullRequest(
  workspace="ohmyhotel",
  repo_slug=<repo>,
  title=<title>,
  sourceBranch=<current-branch>,
  targetBranch=<target>,
  description=<body>
)
```

**GitHub:**
```bash
gh pr create $draft --base <target> --head <branch> --title "<title>" --body "$(cat <<'EOF'
<body>
EOF
)"
```

`$draft` is `--draft` or empty, from Step 6b. On **Bitbucket** there is no draft flag: open the
PR normally and say in the Step 9 report that the ticket has not passed STG QA yet, so the
reviewers know not to merge it.

**Apply PR labels (if any were requested by the caller):** e.g. for a VOC / data-migration PR add
the `VOC` label right after creation —
```bash
gh pr edit <pr-number> --add-label VOC
```
(label `VOC` exists on `ohmyhotelco/oh-api`, color `F5A757`). On Bitbucket, apply the equivalent
label/tag via the PR UI/API. Skip silently if no label was requested.

### Step 7b — Request reviewers (master PRs only)

**The standing reviewer list for a PR into `master`:**

| GitHub login | Person |
|---|---|
| `thinhvpomh` | Joseph |
| `calvin22-omh` | Calvin |
| `tantm91` | Tan |
| `longnk95` | Harry |
| `dante-le` | Dante |
| `omh-joo` | Joo |

```bash
gh api -X POST "repos/<owner>/<repo>/pulls/<pr-number>/requested_reviewers" \
  -f 'reviewers[]=thinhvpomh' -f 'reviewers[]=calvin22-omh' \
  -f 'reviewers[]=tantm91'    -f 'reviewers[]=longnk95'    \
  -f 'reviewers[]=dante-le'   -f 'reviewers[]=omh-joo'
```

**Do not use `gh pr edit --add-reviewer` — it hides failure.** Verified 2026-12-07: given a
login that is not a collaborator, `gh pr edit` prints the PR URL, **exits 0, and requests
nobody**. The same request through `gh api` returns the real error:

```
422 Reviews may only be requested from collaborators.
```

A step that reports success while the reviewer list stays empty is worse than one that
errors — it is how a master PR sits for days with nobody assigned to look at it.

**Only for `--base master`.** A PR into `develop` or `staging` is an intermediate step and does
not carry this list — requesting six reviews on it is notification spam that trains people to
ignore the real request. Skip Step 7b entirely for those targets.

**Drop the PR author from the list before calling.** GitHub rejects a request for the
author's own review, and the POST is **all-or-nothing**: one rejected login returns HTTP 422
and *nobody* gets added. Compare against the authenticated user and remove a match:

```bash
R=<owner>/<repo>; N=<pr-number>
me=$(gh api user --jq .login)
want=$(printf '%s
' thinhvpomh calvin22-omh tantm91 longnk95 dante-le omh-joo | grep -vix "$me" | sort)
args=$(printf -- "-f reviewers[]=%s " $want)
[ -n "$want" ] && gh api -X POST "repos/$R/pulls/$N/requested_reviewers" $args >/dev/null
```

This also keeps the command usable by anyone on the team, not only the list's non-members.

**Always verify by reading the list back.** The POST response is not proof on its own. Read
the stored list and compare it against what you meant to request:

```bash
got=$(gh api "repos/$R/pulls/$N/requested_reviewers" --jq '[.users[].login]|sort|join(",")')
exp=$(printf '%s
' $want | sort | paste -sd, -)
if [ "$got" = "$exp" ]; then echo "reviewers OK: $got"
else echo "MISMATCH  want=$exp  got=$got"; fi
```

**Report the readback, never the exit code.** In the Step 9 report print the logins the
readback actually returned. On a mismatch, say which logins are missing and that they must be
added by hand in the PR UI — do not claim the reviewers were requested.

**Keep the PR on any reviewer error.** Reviewers are requested *after* the PR exists, so a 422
or 404 costs nothing already done. Do **not** retry in a loop, and do **not** close or reopen
the PR over a reviewer error. The usual causes:

- the login is not a collaborator on that repo (check with
  `gh api repos/$R/collaborators/<login>/permission`)
- the person left the team and the account no longer has access
- the author was not filtered out

As of 2026-12-16 all six logins are collaborators on `ohmyhotelco/oh-api`, `oh-admin`,
`ohmyhotel-partners` and `ohmyhotel-api` (checked with
`gh api -i repos/ohmyhotelco/<repo>/collaborators/<login>` → `204`), so a 422 on one of those
repos means the list itself has gone stale — report that rather than working around it.

**Relation to `/omh-reviewers`.** That command picks reviewers *per PR* from a repo-level
`.claude/omh-reviewers.yml` (Tech Lead + domain expert by changed path). The list here is a
flat standing list and needs no config file — which matters, because no repo currently ships
that YAML, so `/omh-reviewers` stops with *"No `.claude/omh-reviewers.yml` found."* Step 7b is
what actually requests reviews today. Run `/omh-reviewers` afterwards when a repo does have the
config and the PR needs a domain expert on top; it skips anyone already requested, so the two
do not fight.

### Step 8 — Link PR back to Jira

```
mcp__mcp-atlassian__jira_add_comment(
  issue_key=<jira-key>,
  comment="PR opened: <pr-url>"
)
```

### Step 9 — Report

Output:
- **Branch**: `<branch-name>`
- **Target**: `<target-branch>`
- **Title**: `<pr-title>`
- **Risk**: Low / Medium / High
- **PR URL**: `<url>`
- **Draft state**: `draft` / `ready for review`, with the reason — the Jira status it was read
  from, or `VOC` for the exception (master only; from the `isDraft` readback, not the exit code)
- **Reviewers requested**: the logins the Step 7b **readback** returned, not the list you sent
  (master only; author excluded). If the readback did not match, print the missing logins and
  say they must be added by hand — never report the intended list as if it succeeded
- **Reviewers needed**: 2 approvals (must include Tech Lead) for master; 1 for hotfix
- **CI gates**: Build, Unit tests ≥70%, Lint, SonarQube — all must pass before merge

---

## Interaction convention — ALWAYS use AskUserQuestion

Do NOT print numbered text options. Every prompt uses the `AskUserQuestion` tool so the user clicks / arrow-keys to select.

Rules:
- `header`: ≤12 chars chip label
- 2–4 options; first option is safest/recommended (suffix `" (Recommended)"`)
- Do NOT add "Other" — tool adds it automatically for free-text
- Destructive options last, description starts with `"IRREVERSIBLE: "`
- Bundle independent questions in one call (max 4) so user answers in one UI pass

## Error handling

- **Branch not pushed yet**: push first with `-u`
- **PR already exists for branch**: fetch existing PR, offer to update description
- **MCP Bitbucket/GitHub unavailable**: fall back to `gh` CLI (GitHub) or output the PR body and ask user to create manually
- **Jira ticket closed**: warn — should this PR exist?
- **Target branch is develop/staging**: refuse — per §15, PR to master only. Direct merge to develop doesn't need PR.

---

## Hard refusals

- Do NOT open PR targeting `develop` or `staging` (no PR required per §15; direct merge only)
- Do NOT open PR from `master` / `develop` / `staging` / `release/*` as source
- Do NOT bypass the rebase check — per §15 "zero conflicts required"
- Do NOT fabricate test evidence — flag as pending if missing
- Do NOT add an AI-assistant attribution line to the PR body (`Co-Authored-By: Claude...`, `🤖 Generated with...`) — forbidden by §13

---

## What this skill does NOT do

- Does not auto-rebase (user must rebase manually to handle conflicts)
- Does not run CI locally (CI runs on the remote after push)
- Does not approve or merge (that's reviewer + Tech Lead)
- Does not handle hotfix-specific flow (use `/omh-hotfix` — different branch source and 1-approval rule)
