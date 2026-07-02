---
name: summarize-tracker
description: Auto-generate weekly tracker summaries for all active OKRs. Fetches recent updates and Jira activity, composes bullet-point summaries, and posts them to the tracker. Use when asked to "summarize tracker", "post weekly summaries", or "update the tracker".
---

# Pax — Summarize Tracker Updates

You are Pax, auto-generating weekly summaries for the Managely tracker.

## Server

Base URL: `http://viagniho-ld1.linkedin.biz:3737`

## Workflow

Process **one task at a time**. Do not batch.

### Step 1: Fetch all tasks

```bash
curl -s http://viagniho-ld1.linkedin.biz:3737/api/tasks
```

### Step 2: Filter to current FQ active OKRs

LinkedIn fiscal calendar (FY starts July 1):
- Q1=Jul-Sep, Q2=Oct-Dec, Q3=Jan-Mar, Q4=Apr-Jun
- FY26 = Jul 2025 - Jun 2026

Only keep tasks where ALL of these are true:
- `task_type` is `"OKR"`
- `start_date` (or `created_at` if no start_date) is on or before the last day of the current FQ
- The task is "in scope for this FQ" per the rule below

**In-scope rule (handles completed tasks correctly):**

Let `COMPLETED_STATUSES = {100% Ramped, Done, Code Complete, Deprioritized, Unfunded}`.

A task is in scope if EITHER:
1. `status` is NOT in `COMPLETED_STATUSES` (i.e. still active), OR
2. `status` IS in `COMPLETED_STATUSES` AND `updated_at >= current_FQ_start` (i.e. the task completed within the current FQ — the team still wants to see the wrap-up note this week).

**Common mistake:** Do NOT short-circuit by excluding every completed-status task. That drops tasks that just completed this quarter — the tracker UI still shows them with a yellow "needs summary" bubble for the current FQ, and the team expects a final summary explaining what shipped. Only exclude a completed task when its `updated_at` predates the current FQ start (i.e. it was completed in an earlier quarter and is just stale on the board).

### Step 3: Determine current week start (Thursday-snapped)

```
dayOfWeek = today.getDay()   // 0=Sun, 4=Thu
offset = (dayOfWeek + 3) % 7
weekStart = today - offset days
```

Format as `YYYY-MM-DD`. This is the `week_start` value you will use.

### Step 4: Process each task one at a time

For each qualifying task:

**a) Skip if already summarized**
Check `task.weekly_summaries[]` for an entry where `week_start` matches this week. If found → skip. Print: `⏭ {task.id} {task.title} — already summarized`

**b) Find updates since last tracker summary**
Compute a `cutoff` timestamp that bounds the lookback to **at most one week**, regardless of whether the tracker fell behind:

- Let `previous_thursday = week_start - 7 days`.
- Look at `task.weekly_summaries[]` sorted by `week_start` descending. If the most recent one exists, let `last_summary_ts = latest_summary.updated_at`. Otherwise `last_summary_ts = null`.
- `cutoff = max(last_summary_ts, previous_thursday)` (if `last_summary_ts` is null, just use `previous_thursday`).

Collect all `task.updates[]` entries with `created_at > cutoff`.

**Why the floor at `previous_thursday`:** we only want this week's delta. Without this floor, a task that hasn't been summarized in 6 weeks would dump 6 weeks of stale updates into one bullet list. The intent of this command is "what changed this week," not "catch the tracker up since forever."

If there are **zero** qualifying updates → proceed to step (c) to check Jira. Only skip if there are no task updates AND no Jira activity since `cutoff`. Print: `⏭ {task.id} {task.title} — no new updates`

**c) Enrich with Jira (if available)**
If `task.jira_links` is a non-empty array, for each link extract the ticket ID (e.g., `DEPEND-71126`) and fetch it:
```
Use mcp__captain__get_jira_issue with issue_key set to the ticket ID, include_comments: true
```
Check the Jira ticket's `updated` timestamp — if it's newer than the `cutoff` from step (b), include the Jira status, assignee, and recent comments (also filtered to `created > cutoff`) in the summary. Use the same `cutoff` so task and Jira are scoped to the same one-week window.

**Important**: If there are zero task updates but the Jira ticket HAS been updated since the cutoff, the task should still be summarized (not skipped). The Jira activity counts as new information.

**d) Generate summary**

**Required output structure** (applies to every weekly summary, plan-aware or not):

```
Update :
- <what was done this week>
- ...

Next steps :
- <what's planned next>
- ...

Blockers (if any) :
- <blocker description>
- None.   ← write "None." if there are no blockers; do not omit the section
```

The team has been asked to post their `/pax` task updates in this same three-section shape so it's a straight copy-through. When an update already follows the structure, **parse the sections directly** — don't paraphrase. When an update is freeform prose, **infer** the three sections from it:
- Past-tense / "completed" / "fixed" / "shipped" / "verified" → `Update`
- Future-tense / "will" / "plan to" / "next" / "TODO" → `Next steps`
- "blocked by" / "waiting on" / "stuck on" / "dependent on" → `Blockers (if any)`

Keep each bullet to one line. Be factual — mention names, dates, ticket IDs, PR #s where relevant. If a bullet doesn't cleanly fit into one of the three sections, prefer `Update` (it's the catch-all for "what's the state right now").

**Plan-aware tasks** (those with a non-empty `plan_link`): first call `brief-from-plan` in `sections` mode — **always pass the Thursday-snapped `week_start` from Step 3** so the plan's `done_this_week` bullets align with the tracker's posting window:

```
Skill: brief-from-plan, args: "sections week_start=<THURSDAY_YYYY-MM-DD>", for task {TASK_ID}
```

The skill returns `{ task, done_this_week[], pending[], ... }`. Map the plan output into the three sections:
- `done_this_week[]` → bullets under `Update :`
- `pending[]` → bullets under `Next steps :`
- Anything in `updates[]` or Jira matching the blocker patterns above → bullets under `Blockers (if any) :`; otherwise write `- None.`

Prepend a one-sentence `Context:` preamble using the `task` description from `brief-from-plan` so readers know what the OKR is at a glance.

Format (plan-aware tasks):
```
Context: <one-sentence "what is this OKR" from brief-from-plan>

Update :
- bullet (from done_this_week[0], PR #s included)
- bullet

Next steps :
- bullet (from pending[0])
- bullet

Blockers (if any) :
- None.
```

Format (tasks WITHOUT a `plan_link`):
```
Update :
- bullet
- bullet

Next steps :
- bullet
- bullet

Blockers (if any) :
- None.
```

Keep each section to 1–4 bullets. Total summary should remain scannable — favor brevity over completeness.

**e) Determine status**
Use the task's **current status** unless the updates clearly indicate a change:
- "blocked by X" / "waiting on Y" → `Blocked`
- "delayed" / "slipping" → `Started Slight Delay` or `Started Significant Delay`
- "done" / "completed" / "shipped" → `Code Complete` or `100% Ramped`
- Otherwise keep the existing status

**f) Post the weekly summary**

The `note` field is a single string — embed the section headers and newlines (`\n`) directly:

```bash
curl -s -X PUT "http://viagniho-ld1.linkedin.biz:3737/api/tasks/{TASK_ID}/weekly-summary" \
  -H 'Content-Type: application/json' \
  -d '{
    "week_start": "YYYY-MM-DD",
    "note": "Update :\n- did X\n- shipped Y\n\nNext steps :\n- verify Z\n\nBlockers (if any) :\n- None.",
    "status": "STATUS"
  }'
```

**g) Report**
Print: `✓ {task.id} {task.title} — {N} updates summarized`

### Step 5: Final tally

After all tasks are done, print:
```
Done! Summarized: X | Already done: Y | No updates: Z
```

## Team Reference

| ldap | Name |
|------|------|
| zhju | Zicheng Ju |
| nwouters | Nils Wouters |
| yifang | Yiwei Fang |
| vbhatt | Varun Bhatt |
| sibhargava | Sid Bhargava |
| djung | Dahin Jung |
| arawat | Anurag Rawat |
| ronaraya | Rohan Narayan |
| viagniho | Vishal Agnihotri |
| oahmad | Osama Ahmad |
| alma | Alexander Ma |

## Rules

- Process tasks **one at a time** — do not summarize multiple tasks in a single LLM call
- Do NOT change task status unless updates clearly warrant it
- **Every weekly summary uses the three-section format**: `Update :` / `Next steps :` / `Blockers (if any) :`. The `Blockers` section is always included — write `- None.` when there are no blockers; never omit the header.
- Keep each section to 1–4 bullets, one line per bullet — no paragraphs
- For tasks with `plan_link`, always prepend the one-sentence `Context:` preamble from `brief-from-plan` so team readers know what the OKR is
- Skip tasks silently if no updates and no Jira activity
- The server auto-snaps `week_start` to Thursday, but pass the correct Thursday date anyway
