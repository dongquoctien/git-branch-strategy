---
description: "Turn a VOC SQL fix into a validated migration and open its PR to master (SOP SQL Validation §1–§6)."
argument-hint: "<JIRA-KEY>... [repo-path]  (ELS or BTBS keys)"
---
# VOC SQL Migration → PR to master (SOP SQL Validation §1–§6)

**Usage**: `/omh-voc-migration <JIRA-KEY>... [repo-path]`

Examples:
- `/omh-voc-migration ELS-2093` — pull SQL from the ticket's comments, scaffold a migration script, open the PR
- `/omh-voc-migration ELS-2093 D:\Code\oh-api` — point at a specific local clone
- `/omh-voc-migration BTBS-1908` — a Support request with no ELS ticket: work on the BTBS ticket itself
- `/omh-voc-migration BTBS-1908 BTBS-1894 BTBS-1893` — several requests handled in one PR

Parse arguments from: $ARGUMENTS
- Every token matching `^[A-Z]+-[0-9]+$` (or a Jira URL containing one) → **jira_keys**, in the order
  given. ELS (Product) and BTBS (Support) keys are both accepted; Step 0a decides which one is the
  working ticket.
- A filesystem path or repo name → **repo_path** (default `D:\Code\oh-api`)

This skill turns a VOC / data-fix request into a **reviewed, rollback-able SQL migration script** committed under the backend's `migration/` folder and opened as a PR to `master` — the only sanctioned path to running data-mutating SQL on Production (SOP §2). It performs the **Claude AI SQL Review** (SOP §3) itself and seeds the **Production Approval Checklist** (SOP §6) into the PR. It does **not** execute SQL anywhere. A VOC that only asks to check logs or history is answered with attached, masked log evidence instead (Step 1b).

---

## Rules (from SOP SQL Validation §1–§6, + Git Strategy + SLA §6)

- **Work on the ticket you were given (company rule, updated 2026-08-28)**: VOC work is **no longer** split into a separate Subtask — do **NOT** create one. Whatever key is passed is the working ticket, parent-level (Task, **VOC**, Bug, Story, Hotfix) or an older Subtask. On it, **backfill only the empty** schedule fields (Step 0): Start date = today; Due date + Stg release date = parent's Stg release date if there is a parent with one, else Medium (start + 1–2 days); Estimated duration in **days** (1 day = 8 h, so 1 h = 0.125). On a **BTBS** ticket the fields are Start date, Due date and labels instead (Step 0, item 2b). Never overwrite a value that is already set. Then post the **Rule 1 `My understanding:` comment** on the working ticket (Communication Guideline v0.2, 2026-10-08 — Jira blocks In Progress without it), and only then move the chain to **In Progress** — the working ticket (ELS transition **21**), the parent if the ticket is an older Subtask, and the original BTBS if cloned (transition **2**); skip any already started.
- **Read the linked BTBS source ticket (Step 1)**: an ELS VOC is usually a summary and often has **no attachments** — the room/promotion/booking code spreadsheets and the requester's original wording live on the **BTBS** issue, linked via **`Blocks`** (outward `blocks`) or **`Cloners`** (outward `clones`). Never write SQL against codes from a file you have not opened.
- **A VOC can start from BTBS (2026-12-30)**: Planning does not always open an ELS ticket. When given a BTBS key, use the ELS ticket that blocks it if there is one; if there is none, work on the BTBS ticket itself. **Do not create an ELS ticket just to have one** (Step 0a).
- **The BTBS request defines the change**: script exactly what the requester asked on the BTBS ticket, from its attached file. "Issue billing" → billing only; "change payment method and issue billing" → both. An ELS description is a summary and may propose a different fix. ELS-5647 asked to move 6 vendor payment condition dates, while its three BTBS tickets only asked for billing. When the two differ, follow the BTBS request, confirm with the user if unsure, and say on the ELS ticket why its approach was not used.
- **Prefer the narrowest change**: change the rows named in the request file (bookings, a billing), not a shared setting that every booking in a period reads (vendor payment condition, contract, rate plan). A back-dated setting re-applies to bookings nobody asked about, and it bypasses the screen guard that blocks it.
- **Leave out a step that is already done**: before scripting a flip, check whether the rows already hold the requested value. Ops often change the payment method in ELLIS first. If they already do, drop that step and record it in the script header, so the script only does what is still missing (ELS-4599, ELS-5647).
- Applies to Production-mutating SQL: `UPDATE` / `DELETE` / bulk `INSERT` / `ALTER TABLE` / data-migration / VOC scripts (SOP §1)
- **Prerequisites (SOP §2)**: a Jira ticket, committed to Git, PR approved, **merged to master before any execution**, following the Git Strategy. Direct PROD execution outside the Git process is **prohibited**.
- **Step 1 — Claude AI SQL Review (SOP §3)**: review Full-Table-Scan / Missing-Index / Lock / Estimated-Impact / Recommendations, and the review block **must be attached to the PR**.
- **Step 2 — Staging execution (SOP §4)** with evidence (execution time, rows affected, screenshot, CloudWatch) — this is a **human** step; the skill only checklists it, never runs SQL.
- **Large changes (SOP §5)**: split into smaller batches, not one large transaction.
- **Production Approval Checklist (SOP §6)**: 10 items; missing any one ⇒ must not run on Production.
- **SLA §6 overlay**: if the op is ≥ 50,000 rows or est. > 120 s, it is a Heavy Data Operation — also needs CTO approval, the Regular Deployment Window (Tue & Thu 06:00–08:00 GMT+7), and real-time monitoring.
- **Branch/PR**: the work branch `{JIRA-KEY}-voc-{desc}` is **always cut from `origin/master`** — never from the current HEAD, `develop`, `staging`, or any other branch (§11). Always `git fetch origin master` first so the base is up to date. Open the PR via `/omh-open-pr` (§13/§15) — do not reimplement PR logic here.
- **Secrets**: never commit real secrets/keys (e.g. an inline `AES_DECRYPT('<key>')`) into a git-tracked script (CLAUDE.md "no secrets in plugin/repo files") — stop and require a placeholder or secret store.
- **Log-check tickets need attached evidence (Step 1b)**: when the ticket asks to check logs or history ("check why…", "find where the error comes from", "check the log"), the answer must carry the log itself — an exported log file and/or a screenshot of the exported rows — attached to the ticket, with every sensitive value masked first. A conclusion with only a prose timeline is not enough.

---

## Interaction convention — ALWAYS use AskUserQuestion

**Do NOT print numbered options as text and wait for the user to type a number.** Every input uses the `AskUserQuestion` tool.

- `header`: ≤12 chars chip label
- `options`: 2–4 items, mutually exclusive unless `multiSelect: true`
- Do NOT add an "Other" option — the tool adds it for free-text
- First option = recommended/safest, suffix `" (Recommended)"`
- Destructive / outward-publishing options last, description starting with `"IRREVERSIBLE: "` or `"PUBLISHES: "`
- Always offer Cancel for non-trivial actions
- Bundle independent questions into ONE call (max 4)
- Every Jira write or PR creation is an outward action → preview + confirm

---

## Workflow

### Step 0a — Resolve the working ticket (ELS or BTBS)

Fetch every key with `jira_get_issue(<key>, fields="summary,issuetype,status,issuelinks,attachment")`,
then pick the **working ticket**: the one that carries the PR key, the start comment and the result.

| Keys given | Working ticket | Sources |
|---|---|---|
| An ELS key | that ELS ticket | the BTBS ticket(s) it blocks or clones (Step 1) |
| BTBS key(s), all blocked by the **same** ELS ticket (inward `is blocked by` / `is cloned by`) | that ELS ticket | every BTBS key. ELS-5647 groups BTBS-1908, 1894 and 1893 |
| BTBS key(s) with **no** linked ELS ticket | the **first** BTBS key | every BTBS key; the PR title lists the others |
| BTBS keys blocked by **different** ELS tickets | stop; one run per ELS ticket | — |

When the working ticket is a **BTBS** ticket:

- **Fill its Start date, Due date and labels (Step 0, item 2b).** BTBS has those two dates, but no Stg release date and no Estimated duration.
- The start comment and the transitions go on the BTBS ticket: **IN PROGRESS = 2**, and later **Done = 41**.
- Name everything after it. Branch `BTBS-1908-voc-<desc>`, folder `YYYYMMDD-BTBS-1908-<desc>`, progress file `btbs-1908.json`, PR title `VOC(BTBS-1908): …`.
- `/omh-open-pr` reads the key from the branch name, so a BTBS key works there unchanged.

### Step 0 — Prepare the ticket (schedule fields + status)

**Company rule (updated 2026-08-28): work directly on the ticket you were given.** VOC work is
**no longer** split into a separate Subtask — do **NOT** create one. Whatever key the user passes
(`jira_key`) is the working ticket: a parent-level issue (Task, **VOC**, Bug, Story, Hotfix …) or an
older Subtask created back when the subtask rule applied. Either way, work on it directly.

> **Do Step 0 up front, and don't let a flaky MCP skip it.** If `mcp-atlassian` drops mid-run,
> pause the Jira-side work and resume it once reconnected — do NOT proceed to write SQL / open the
> PR and silently leave the ticket unprepared.

1. **Fetch the ticket** — `jira_get_issue(jira_key, fields="issuetype,summary,assignee,duedate,customfield_10015,customfield_10178,customfield_10179,labels,status")`.
   No branching on `issuetype.subtask` any more: the key you were given is the one you work on.

2. **Backfill the schedule fields — ONLY the ones that are still empty.** Never overwrite a value
   the ticket already has; the operator may have set it deliberately. Write with
   `jira_update_issue(jira_key, fields={...})`, including **only** the empty ones. **ELS field IDs**
   (project-scoped — resolve with `jira_get_create_fields(project_key="ELS", issue_type_id=<id>)` if
   unsure, do NOT reuse another project's `customfield_*`):
   - **Start date** = `customfield_10015` → **today** (the day work starts). Take "today" from the
     session's current-date reminder — script globals have no clock.
   - **Due date** = `duedate` (system) **AND** **Stg release date** = `customfield_10178` → same
     value, the staging release date. **Priority:** (1) if this ticket has a parent and that parent
     has a Stg release date, use it; (2) else default **Medium: start + 1–2 working days** (a typical
     VOC data-fix is ~1 day, so start + 1; use +2 for a larger multi-part change).
   - **Estimated duration** = `customfield_10179` → **in DAYS**, where **1 working day = 8 h**
     (1 h = **0.125**, 2 h = **0.25**, 4 h = 0.5, a full day = 1). Estimate the *actual effort*, not
     the due-date window: a single-column/method flip or allotment revert ≈ 1–2 h
     (**0.125–0.25**); a multi-statement / multi-room migration ≈ 0.5. Confirm via AskUserQuestion
     when unsure.

   Example (payment-method flip started 2026-08-28, ticket had none of the four set):
   `fields = {"customfield_10015":"2026-08-28", "duedate":"2026-08-29",
              "customfield_10178":"2026-08-29", "customfield_10179":0.25}`.

   If all four are already filled, skip the write entirely and say so in the report.

2b. **On every BTBS ticket in the chain, fill Start date, Due date and labels (2026-12-31).** Ops
   fills these on every BTBS ticket they work (BTBS-1887, BTBS-1873). A BTBS ticket without them
   shows up as incomplete; on BTBS-1914 they had to be set by hand after the run. This covers the
   BTBS working ticket (Step 0a) and every source BTBS that item 5 moves to In Progress.
   - **Start date** = `customfield_10015` (same id as on ELS) → **today**.
   - **Due date** = `duedate` → the day the result is expected. That is **today** for a data fix
     that runs today (BTBS-1914: Start = Due = 2026-12-31). Use the next working day when the run
     waits for a merge or for the next day. Never a weekend.
   - BTBS has **no** Stg release date and **no** Estimated duration. Do not send `customfield_10178`
     or `customfield_10179` to a BTBS ticket.
   - **Labels**: add `voc` plus one type label. Use `changedata` for a data change by script (the
     usual case here) and `investigation` for a log or history check answered under Step 1b. If
     the ticket already has a type label (`unsoldrooms`, `updateinfo`, `cancel_booking`, `export`,
     `inquiry`, …), keep it and only add `voc` when it is missing. Never remove a label. Labels
     are lowercase, with `_` for spaces.

   As in item 2, write only the dates that are empty. `labels` replaces the whole list, so send
   the labels already on the ticket plus the new ones. Example (BTBS-1914, ticket had none):
   `fields = {"customfield_10015":"2026-12-31", "duedate":"2026-12-31",
              "labels":["changedata","voc"]}`.

3. **Confirm before writing** (outward write) via AskUserQuestion — preview which fields are empty,
   the value each will get, and the labels to add. Skip the prompt only if the user explicitly
   asked to auto-fill.

4. **Post the Rule 1 `My understanding:` comment FIRST — Jira blocks In Progress without it.**
   Communication Guideline v0.2 (CTO, 2026-10-08) and `tom-jira-ticket-rules` §11. On the
   **working ticket**, before any transition:

   ```markdown
   My understanding:
   - I will: <the data fix, named concretely — which table, which bookings, which value>
   - I won't: <what is out of scope — e.g. "I won't change the contract currency itself">
   - By: <the Due date you just set>
   - Questions: <unknowns and the assumptions being made; never leave this empty
     when an assumption exists>
   Please confirm or correct.
   ```

   Do **not** copy the VOC request back verbatim — `I won't` and `Questions` are the two
   fields the evaluation inspects. Draft it, show it, confirm via AskUserQuestion, then
   post with `jira_add_comment`. If the requester does not reply within **1 working day**,
   proceed on what was written.

5. **Move the chain to In Progress — THIS is the moment status changes.** Status is deliberately NOT
   touched at clone time (`[[jira-clone-btbs-els]]` leaves everything in To Do). It moves only now,
   because a *doing / voc / create-script* command was issued. Transition every not-yet-started
   ticket in the chain: the **working ticket** and **every source BTBS** it came from (there can be
   several, Step 0a), found in
   `issuelinks` under either **`Blocks`** (outward `blocks`) or **`Cloners`** (outward `clones`) —
   see Step 1 for the lookup. If the working
   ticket is an older Subtask, also transition its **parent** if it has not started. Transition IDs
   differ per board: **ELS "In Progress" = 21**, **BTBS "IN PROGRESS" = 2** — fetch with
   `jira_get_transitions` if unsure. Skip any already In Progress or further along.

6. **The branch, commit and PR reference the working ticket's key** (Step 0a — ELS or BTBS) for the
   `VOC(<key>):` title and the migration folder. If the working ticket is an older Subtask, use its
   **parent** key for the PR title instead, so the PR still points at the parent-level issue.

### Step 1 — Load the ticket & collect SQL

Read the ticket: `mcp__mcp-atlassian__jira_get_issue(issue_key=jira_key, fields="*all", comment_limit=50)`. Extract summary, description, attachments, and **every fenced ```` ```sql ```` block across all comments** (a ticket may carry several — e.g. "Tháng 4" / "Tháng 5" as separate comments, like ELS-2093).

**Also read the linked BTBS source ticket.** An ELS VOC is usually only a summary of the original
request: the ELS issue commonly has **zero attachments**, while the room codes / promotion codes /
booking lists needed to write the SQL live as spreadsheets on the **BTBS** issue. Follow the link and
read it before deciding there is not enough information.

Find the BTBS key in the ELS ticket's `issuelinks` — it appears under either link type, so check both:
- **`Blocks`** — outward `blocks` → the BTBS issue (e.g. ELS-3374 *blocks* BTBS-1249)
- **`Cloners`** — outward `clones` → the BTBS issue (e.g. ELS-3257 *clones* BTBS-1218)

The ELS description often names it too ("Source VOC: BTBS-1249"), but resolve from `issuelinks` — it
is structured and always present when the link exists. If a link points at another **ELS** issue
rather than a BTBS one, follow that as well; a VOC can be cloned from an earlier ELS VOC (ELS-3293
clones ELS-3226 *and* blocks BTBS-1202).

Then fetch it — `jira_get_issue(<BTBS-KEY>, fields="summary,description,attachment,comment", comment_limit=50)`
— and harvest:
- the **original request wording** from the reporter (the PIC, e.g. Naoki), which carries intent the
  ELS summary drops
- **attachments** — the `.xlsx` / `.csv` lists of hotel, room, plan and promotion codes that the SQL
  has to target, plus red-boxed screenshots showing exactly what to change
- **comments** — clarifications and follow-up corrections agreed with the requester

Download an attachment you need with `jira_download_attachments(<BTBS-KEY>)`, or read a spreadsheet's
codes directly. That tool returns the file as base64 only. Decode it into a new, empty scratch folder
and read it with `python -I` and openpyxl. **Never invent codes** that are only present in an attachment you have not opened — if
a needed file cannot be read, stop and say so rather than guessing.

**One script per request file.** Several BTBS tickets, or one ticket with several files, become
numbered scripts `01_…`, `02_…`, each with its own `_verify.sql` and an explicit run order. One ticket
can also carry two different lists, for example a change-method file and a billing file. The change
file decides which rows are flipped and the billing file decides what goes on the billing, and they
can differ: BTBS-1893 had 9 bookings to flip and 8 to bill.

**Known shapes** — reuse the committed precedent rather than inventing a new script:

| Request | Precedent in `migration/` |
|---|---|
| Change payment method, then issue vendor billing | `20261016-ELS-4113-pandanus-postpay-cash-billing` |
| Issue vendor billing only, or bookings already flipped | `20261130-ELS-4599-pandanus-billing`; three files at once: ELS-5647 (oh-api PR #2536) |

A billing import that fails with "Contact the person in charge" is answered by issuing the billing
from the file. Do not move the vendor payment condition dates to fix it (ELS-5647).

If the working ticket has no source file and no SQL, treat it as under-specified: ask the user before
generating anything.

Present what was found and how to split it:

```
AskUserQuestion:
  question: "Found <N> SQL block(s) in <jira_key>. How to scaffold?"
  header:   "SQL blocks"
  multiSelect: false
  options:
    - "One file per block" (Recommended) — description: "e.g. 01_thang-4.sql, 02_thang-5.sql — runs in order"
    - "Single combined file" — description: "All blocks concatenated in order into one .sql"
    - "Let me pick which blocks" — description: "Multi-select the blocks to include"
    - "Cancel" — description: "Stop"
```

If **no** SQL block is found:

```
AskUserQuestion:
  question: "No SQL in the ticket. Where should the SQL come from?"
  header:   "SQL source"
  options:
    - "Generate from VOC description" (Recommended) — description: "Use ohmyhotel MCP (generate_voc_sql / generate_sql) from the ticket's VOC intent, then you review it"
    - "I'll paste the SQL" — description: "Provide the SQL via Other / follow-up"
    - "Cancel" — description: "Stop"
```

For generation, call the ohmyhotel MCP (`generate_voc_sql`, else `generate_sql`) and show the result for confirmation before continuing. Never run it; never invent table/column names — generate only from the MCP/schema.

### Step 1b — Log-check / investigation tickets (answer with evidence, usually no SQL)

Some VOCs ask for an investigation, not a data change: "check why bookings came through after stop
sell", "check the history", "find where the error comes from (vendor side or ELLIS)". For these:

1. **Investigate read-only** — PROD_LOG `BS_VENDOR_TRANSACTION_LOG` / `BS_CHANNEL_TRANSACTION_LOG`,
   Kibana, and PROD tables via the read-only MCP. Build the timeline from logged facts (seq, TID, URL,
   timestamp, response) — never from assumptions.
2. **Export the evidence** — at least one of:
   - a **log file** (`<KEY>_evidence_log.txt` / `.csv` / `.json`): header with source (DB/index, env,
     table), extraction time, timezone, then each row with its seq / TID / timestamp and the
     request/response text, plus the DB rows that prove the effect (who changed what and when);
   - a **screenshot** (`<KEY>_evidence.png`) of the exported rows — e.g. render the extract as a small
     HTML table and screenshot it in the browser MCP — highlighting the rows that prove the answer.
3. **Mask before anything leaves the machine** — replace every sensitive value with `<MASKED>`:
   passwords, secrets, API keys/tokens, channel keys, `Authorization` / `Bearer` values, signatures,
   card data (PAN/CVV), and customer contact details (email, phone). Mask by key name when walking the
   JSON, then grep the final file for `password|secret|token|key|bearer|auth` and stop on any hit that
   is not `<MASKED>`. Do not export request bodies known to carry credentials at all (e.g. HotelLink
   `/ota/getInventory` REQUEST_MESSAGE holds the channel key) — say in the file header that they were
   left out. Check the screenshot by eye for the same values before attaching.
4. **Prove the export is exact** — when log text is copied out of an MCP result, compare its SHA-256
   with `SHA2(<column>, 256)` computed on the server (and a `SHA2(GROUP_CONCAT(...))` for transcribed
   table rows). Any mismatch → fix the transcription; never attach an unverified copy. State the check
   in the file header.
5. **Attach and reference** — upload the files to the working ticket (`jira_upload_attachment`; files
   must sit under the repo path, e.g. `verify/<KEY>-upload/`, deleted after upload), embed the
   screenshot in the answer comment on its own line (`![<file>](<file>|width=900)`), and list the
   attachments under an `Evidence:` line in the Rule 2 answer. File names with `_` go in backticks.
6. **Route the fix** — if the cause is a code defect, the fix goes to a separate Bug linked
   `blocks` → this ticket (reuse an existing Bug if it is the same defect); no `migration/` folder or PR
   is created here unless the ticket also needs a data change, which then follows Steps 2–6 as usual.

### Step 2 — Claude AI SQL Review (SOP §3) — performed by this skill

Analyze the collected SQL and produce the review block in the SOP format. Cover every scope item:

- **Full Table Scan Risk** — any `UPDATE`/`DELETE` with no `WHERE`, or a `WHERE` that isn't sargable / hits no index.
- **Missing Index Risk** — predicate columns vs. likely indexes; flag large `IN (...)` lists, `JOIN`s on unindexed columns.
- **Lock Risk** — wide `UPDATE`/`DELETE`, multi-statement writes in sequence, `ON DUPLICATE KEY`, temp-table churn.
- **Estimated Impact** — best-effort rows affected (e.g. count of IDs in an `IN (...)` list) and rough duration class.
- **Recommendations** — batching, adding `WHERE`/`LIMIT`, index hints, separating verification `SELECT`s.

Also raise blockers explicitly:
- ⚠️ **Inline secret** — a literal key/password in the SQL (e.g. `AES_DECRYPT(UNHEX(...),'<key>')`). This is a hard stop for committing: ask to replace with a placeholder / secret reference before writing the file (Hard refusal below).
- ⚠️ **Verification `SELECT *` interleaved** — recommend moving to a separate `_verify.sql` so the apply script only mutates.
- ⚠️ **Non-idempotent** — note it in the header so re-runs are understood.

Render the block exactly in SOP §3 shape (to be attached to the PR):

```
Claude AI SQL Review (SOP §3)
Risk Level: Low / Medium / High
Summary:
- Index used: <Yes/No/Partial>
- Full Scan: <Yes/No>
- Lock Risk: <Low/Medium/High>
- Estimated rows affected: <n or range>
- Recommendation: <Safe to execute | Execute in batches | Fix before execution>
Notes: <blockers / caveats, incl. secret / idempotency findings>
```

### Step 3 — Large-change & Heavy-Op classification

From the impact estimate:
- If the op looks **large** (SOP §5) → recommend splitting into **smaller batches**; offer to scaffold per-batch files.
- If **≥ 50,000 rows or est. > 120 s** → flag **Heavy Data Operation (SLA §6)**: the PR/checklist must additionally call out CTO approval, the Regular Deployment Window (Tue & Thu 06:00–08:00 GMT+7), and real-time monitoring. Surface this; do not silently drop it.

### Step 4 — Locate the migration folder & scaffold the script(s)

Resolve `repo_path` (default `D:\Code\oh-api`) and verify the migration dir exists:
`<repo_path>\web-api\src\main\resources\migration`. If it doesn't exist → stop and report the expected path (do not create the whole tree blindly).

Create a dated folder matching the existing convention (e.g. `20260602-hotel-count-region-code`):
`migration/YYYYMMDD-<JIRA-KEY>-<short-desc>/` (confirm the folder name via AskUserQuestion if ambiguous).

Write each script with a standard header + explicit APPLY / ROLLBACK sections:

```sql
-- <JIRA-KEY>: <short description>
-- Source: VOC ticket <JIRA-KEY> (comment "<label>")
-- Date: <YYYY-MM-DD>   Author: <you>
-- Idempotent: <Yes/No>   Run order: <NN of MM>
-- SLA §6 Heavy-Op: <Yes/No>   Claude AI Review: attached in PR
-- ===== APPLY =====
<the user's SQL, unchanged in intent; secrets replaced with placeholders>

-- ===== ROLLBACK =====
-- <reverse statements, OR>
-- NOT REVERSIBLE: <reason> — recovery plan: <restore from backup taken pre-run / etc.>
```

Move any verification `SELECT` statements into a sibling `NN_<desc>_verify.sql` so the APPLY file only mutates.

> The skill writes files into the **oh-api** repo (not this plugin repo). Make that clear in the report.

### Step 5 — Branch & open the PR (delegate)

In `repo_path`:
- **Always `git fetch origin master` first**, then create the work branch **from `origin/master`** (never current HEAD / develop / staging): `git checkout -b {JIRA-KEY}-voc-{desc} origin/master` (§11) — same semantics as `/omh-new-branch`. If the working tree is dirty, stop and surface it (no silent stash).
- Stage the new migration file(s).
- **Delegate PR creation to `/omh-open-pr`** (§13/§15). Inject into the PR body:
  - The **Claude AI SQL Review block** from Step 2 (SOP §3 requires it attached).
  - The **Production Approval Checklist** (SOP §6, all 10 items as unchecked boxes).
  - The Heavy-Op note (SLA §6) if flagged.
- **Pipeline progress file — create it, recording the SQL review.** Every PR carries
  `work/features/.progress/<jira-key>.json`; a VOC migration is no exception. It runs no build, so
  the file records what this flow *does* gate on — the Step 2 Claude AI SQL Review (SOP §3) — under
  `source: "sql-review"`:

  ```json
  {
    "feature": "<jira-key lowercase>",
    "source": "sql-review",
    "createdAt": "<date -u +%Y-%m-%dT%H:%M:%SZ>",
    "updatedAt": "<same>",
    "pipeline": {
      "status": "implemented",
      "sqlReview": {
        "riskLevel": "<Low|Medium|High>",
        "indexUsed": "<Yes|No|Partial>",
        "fullScan": "<Yes|No>",
        "lockRisk": "<Low|Medium|High>",
        "estimatedRows": <n>,
        "recommendation": "<Safe to execute|Execute in batches|Fix before execution>",
        "heavyOp": <true|false>,
        "idempotent": <true|false>,
        "reviewedAt": "<when Step 2 ran>"
      },
      "filesModified": ["<each migration .sql written in Step 4>"]
    }
  }
  ```

  **Every value is copied from the Step 2 review block**, never re-judged while writing the file —
  it is a record of that review, and it is read as evidence. `heavyOp` is the Step 3 SLA §6
  classification. Write it under `{repo}/work/features/.progress/`, stage it with the migration
  scripts, and list it in *Changed files / components*. Never commit `.progress/.lock`.

  If the PR also changes application code, it is not this case: `source: "manual"` with a real
  `build`, per `/omh-open-pr` Step 1b.
- **VOC PR format (override the default conventional-commit title):**
  - **Title** starts with `VOC(<JIRA-KEY>):` — NOT `migration(...)` / `fix(...)` / `feat(...)`.
    e.g. `VOC(ELS-2800): Prepay/VCC -> Prepay/Cash + issue vendor billing (Pandanus Resort)`.
    (The commit message and the `migration/` folder name still use `migration(...)` — only the PR
    title changes.)
  - **Add the GitHub label `VOC`** to the PR right after it opens: `gh pr edit <n> --add-label VOC`
    (label exists on `ohmyhotelco/oh-api`, color `F5A757`). On Bitbucket, apply the equivalent
    `VOC` label/tag. This is a **repo PR label**, not a Jira label.
  - Pass the `VOC(<JIRA-KEY>): …` title into `/omh-open-pr` so it does not re-derive a
    conventional-commit title, and confirm the label was applied in the Step 6 report.

Confirm before opening:

```
AskUserQuestion:
  question: "Open PR to master for <JIRA-KEY> migration script?"
  header:   "Open PR"
  options:
    - "Open PR via /omh-open-pr" (Recommended) — description: "PUBLISHES: pushes branch + opens PR with SOP review block + §6 checklist"
    - "Just commit locally" — description: "Commit the script(s); I'll open the PR myself"
    - "Cancel" — description: "Stop"
```

### Step 6 — Report

Print:
- **Working ticket**: `<key>` — `<summary>`, and how Step 0a chose it (ELS given / ELS blocking the BTBS ticket(s) / BTBS with no ELS)
- **Schedule fields**: which of Start date / Due date / Stg release date / Estimated duration were empty and got filled this run — or "already set, unchanged"; for each BTBS ticket, the Start date, Due date and labels set (item 2b)
- **Status**: which tickets were transitioned to In Progress (working ticket / parent / original BTBS), or "already started"
- **Rule 1 comment**: posted on `<jira_key>` (comment id), or "already present" — this is what unblocks In Progress
- **Source BTBS**: every `<BTBS-KEY>` and which of its attachments/comments each script was built from — or "none linked"
- **Steps left out**: any step dropped because the rows already held the requested value (e.g. "payment method already Postpay/Cash — billing only")
- **Files**: each `migration/<folder>/<file>.sql` (+ any `_verify.sql`) written into `<repo_path>`
- **Claude AI Review**: Risk Level + one-line summary (full block in PR)
- **Heavy-Op (SLA §6)**: Yes/No
- **PR**: link (if opened) or "committed only"
- **Pipeline progress file**: `work/features/.progress/<jira-key>.json` written, with the Step 2 review recorded under `sqlReview` (risk level + recommendation)
- **Evidence (log-check tickets, Step 1b)**: each attached file, the integrity check result (SHA-256 vs DB), the masking result (values masked + grep clean), and the linked Bug if the cause is a code defect
- **Production Approval Checklist (SOP §6)** — print all 10 items with current state. The skill can mark **#1 Jira / #2 committed / #5 Claude AI review** as done; the rest (#3 PR approved, #4 merged, #6–#10 **Staging execution + evidence**) are **human steps**.
- **Reminder**: per SOP §2, the script **must be merged to master before any Production run**, and per SOP §6, **missing any checklist item ⇒ do not execute on Production**. Staging execution + CloudWatch evidence are done by the engineer, not this skill.
- **After the run**: the `Done:` result goes on the working ticket **and on every source BTBS ticket**, because the request arrived there. Each one is a separate comment, previewed and confirmed before posting.

---

## Hard refusals

- Do NOT execute SQL on Production or Staging — this skill scaffolds and PRs only; running SQL + capturing evidence is a human step (SOP §4)
- Do NOT open the PR without the Claude AI SQL Review block attached (SOP §3)
- Do NOT write a migration file that contains a real secret/key (e.g. inline `AES_DECRYPT('<key>')`) — require a placeholder / secret store first
- Do NOT silently rewrite the user's SQL logic — only relocate verification `SELECT`s and replace secrets, both with the user's confirmation
- Do NOT drop the Heavy-Op (SLA §6) classification when thresholds are exceeded
- Do NOT mark the script "ready for Production" while any SOP §6 checklist item is incomplete
- Do NOT bypass the Git process (commit → PR → approve → merge) — direct PROD execution is prohibited (SOP §2)
- Do NOT cut the work branch from anything other than `origin/master` (never current HEAD / develop / staging); always fetch first (§11)
- Do NOT create an ELS ticket only so a BTBS request has one — work on the BTBS ticket (Step 0a)
- Do NOT change a shared setting (vendor payment condition, contract, rate plan) when the request can be met by changing only the rows in its file
- Do NOT write `sqlReview` values that the Step 2 review did not produce, and do NOT open the PR before that review has run — the block is a record of the review, not a field to fill in
- Do NOT post the answer to a log-check ticket without an attached log file or screenshot of the exported log (Step 1b)
- Do NOT attach or paste a log, screenshot or SQL result that still shows a password, secret, key/token, `Authorization` value, card data or customer contact details — mask first, grep, then attach

---

## What this skill does NOT do

- Does not run SQL or take CloudWatch screenshots (SOP §4 Staging evidence is the engineer's)
- Does not approve or merge the PR (review/merge per §15)
- Does not reimplement PR creation (delegates to `/omh-open-pr`)
- Does not create the incident/PIR for a failed migration (use the SLA plugin: `/omh-incident-triage`, `/omh-create-pir`)
