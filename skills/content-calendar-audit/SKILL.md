---
name: content-calendar-audit
description: >
  Audit a Planable workspace's content calendar for a given period — surface what's
  scheduled, what's missing, what has no date, and what might have publishing issues.
  Use this skill when the user asks about upcoming content, wants to review the
  calendar, says things like "what's scheduled this week", "check the calendar for
  [client]", "what's going out next week", "any gaps in the schedule", "content audit",
  "what do we have planned", or wants a weekly/monthly content overview for a workspace.
---

# Content calendar audit

Review a Planable workspace's content schedule for a given period — what's ready, what's missing, what needs attention.

## How this skill works

1. Identify the workspace and time window
2. Fetch scheduled and unscheduled posts
3. Surface gaps, issues, and a clean calendar view
4. Flag anything that needs action before posts go live

---

## If Planable isn't connected

If no Planable tools are available, or the first Planable call returns a sign-in error, stop and tell the user: "Planable isn't connected. Connect the Planable connector from the Claude directory, or reconnect it, then try again. In Claude Code, connect it on claude.ai, then start a new session."

## Step 1: Gather inputs

- **Workspace / client name** — which workspace to audit
- **Time window** — default to the next 7 days if not specified; accept "this week", "next week", "this month", or a custom range
- **Platforms** — all pages by default, or specific platforms if requested

---

## Step 2: Fetch posts

Call `show_calendar` only when that tool is in your tool list. If it is absent, use the `list_posts` calls below for every window, including a calendar week or month.

When `show_calendar` is available and the window is a calendar week or month, call it (`view: "week"` or `"month"`, with `date` inside the period) instead of the scheduled-posts `list_posts` call below. It returns every dated post grouped by day in the workspace timezone, each with a `status` (`draft`, `scheduled`, `approved`, `issues`, `published`) and `failedToPublish`:

- Count only `scheduled` posts as confirmed for publishing. Other dated posts only have a proposed date, and `published` ones already went out.
- `failedToPublish: true` marks a post whose publishing failed.
- If `truncated` is true, the result holds only the first 150 of `totalCount` posts: fetch the remaining days with `list_posts` before calling any day empty.
- In Claude chat the result shows as a calendar card, so in Step 3 skip the day-by-day overview and go straight to the gap analysis. In Claude Code and other clients without the card, list the posts by day as in Step 3.

For any other window, such as the next 7 days or a custom range, and whenever `show_calendar` is not in the tool list, use the `list_posts` calls below.

`list_posts` results are paginated (25 per page by default, up to `limit: 100`). When you only need a count, such as undated drafts, read `totalCount` from the first page and pass `includeText: false`. Page through with `offset: nextOffset`, as long as `hasMore` is true, only for the posts you will list.

```
list_workspaces → find workspaceId
list_pages(workspaceId) → get pageIds for context

// Scheduled posts in window
list_posts(
  workspaceId,
  postStatus: ["SCHEDULED"],
  scheduledAfter: [start of window],
  scheduledBefore: [end of window]
)

// Posts with no date set (drafts that may be intended for this period)
list_posts(
  workspaceId,
  postStatus: ["NO_DATE_SET"]
)

// Posts that failed to publish inside this window
list_posts(
  workspaceId,
  postStatus: ["PUBLISHED_WITH_ERRORS"],
  scheduledAfter: [start of window],
  scheduledBefore: [end of window]
)

// Posts with incompatible content inside this window (e.g. Instagram without media)
list_posts(
  workspaceId,
  postStatus: ["WITH_ERRORS"],
  scheduledAfter: [start of window],
  scheduledBefore: [end of window]
)
```

A failure or an incompatible post outside that window is not part of this audit. `NO_DATE_SET` has no scheduled time, so that call stays unwindowed: label the count as all undated drafts in the workspace, not as drafts for this period. Undated posts with incompatible content stay out of the window's error count. If you mention them, say they have no date.

If the workspace has an approval workflow (`approvalWorkflow` from `get_workspace_details` is not "none"), also check for posts dated in the window that are still waiting on approval:

```
list_posts(
  workspaceId,
  approvalStatus: ["NOT_APPROVED"],
  postStatus: ["NOT_PUBLISHED"],
  scheduledAfter: [start of window],
  scheduledBefore: [end of window]
)
```

Keep only the posts that have `pendingApprovers`: someone was asked to approve them. `NOT_APPROVED` also returns dated drafts nobody was asked to approve, so do not count those. Do not filter on `SCHEDULED` here: when approval is required, a post can be scheduled only after it is approved, so a post waiting on approval is not scheduled yet.

---

## Step 3: Build the audit view

### Calendar overview

Show scheduled posts grouped by day, plus the posts still waiting on approval on the day they are dated. For each day:

- List platform + post preview (first 80 chars)
- Flag approval status inline (✅ approved / ⏳ pending / ❌ not approved)
- Flag any errors (🔴)

**Example format:**

```
Monday, May 19
  • LinkedIn — "Three things we learned running 50 client campaigns..."  ✅
  • Instagram — "Behind the scenes of our Q2 content sprint..."  ⏳ pending approval

Tuesday, May 20
  ⚠️ Nothing scheduled

Wednesday, May 21
  • Facebook — "Meet the team: this month we're spotlighting..."  ✅
  🔴 Instagram — Publishing error — needs attention
```

### Gap analysis

After the calendar view, add a short summary:

- **Total posts scheduled:** [n] across [n] platforms
- **Days with no content:** list them
- **Posts with no date set:** [n] drafts not yet placed on the calendar
- **Posts with errors:** [n] inside this window — list them with platform and preview, keeping failed-to-publish posts apart from posts with incompatible content. Leave out failures from outside the window.
- **Posts waiting on approval:** [n] dated in this window — flag urgency if within 24–48h

### Recommendations

2–4 short, specific callouts. Examples:

- "Wednesday has nothing scheduled across any platform — consider moving [post X] there."
- "2 Instagram posts dated tomorrow are still waiting on the client's approval."
- "3 LinkedIn drafts have no date — worth placing them before the end of the week."

Keep recommendations specific to what's in the data. Don't generate generic best-practice advice.

---

## Step 4: Optional follow-up

After the audit, offer:

- "Want me to draft posts to fill the gaps?"
- "Should I check another client or a different date range?"

---

## Edge cases

- **Many workspaces**: If the user asks to audit "all clients", loop through workspaces and produce one summary section per workspace. Warn if there are more than 5 — it may take a moment.
- **Empty calendar**: If nothing is scheduled, say so directly. Offer to draft posts if appropriate.
- **Recurring / synced posts**: Grouped posts show as one unit — note this if multiple platforms are covered by a single grouped post.
- **Time zones**: `show_calendar` groups days in the workspace timezone. `list_posts` returns scheduled times in UTC. On the `list_posts` path, call `get_posting_times` and group days in the `timezone` it returns. Do not group by the UTC date: a post at 23:30 local can fall on the next UTC day. If `get_posting_times` is unavailable, say the times are UTC.
