---
name: pending-approvals-roundup
description: >
  Fetch and summarize all posts pending approval across one or more Planable workspaces.
  Use this skill whenever the user asks about approvals, wants to know what's waiting
  for review, says things like "what needs my approval", "show me pending posts",
  "what's waiting for sign-off", "approval queue", "morning check-in", or
  "what posts are stuck". Also activate when the user asks for a daily or weekly
  content status across clients. Always use this skill for approval-related queries
  that touch Planable.
---

# Pending approvals roundup

Surface all posts waiting for approval across one or more Planable workspaces, so nothing gets missed.

## How this skill works

1. Identify which workspaces to check
2. Fetch posts filtered by approval status
3. Summarize clearly — grouped by workspace/client, with post previews and context

---

## Step 1: Scope the check

Ask (or infer from context):

- **Which workspaces?** — a specific client, a list, or all workspaces. If the user names none and there is more than one workspace, ask which ones before fetching. Do not pick a subset on your own.
- **Whose approvals?**
  - "my approval", "needs my approval", "waiting on me" → `PENDING_MY_APPROVAL`
  - "I requested", "waiting on the client", "what I sent for approval" → `REQUESTED_BY_ME`
  - "stuck", "waiting for sign-off", "approval queue", or any approval question that does not say whose → posts someone was asked to approve

**Stuck queue:** fetch `PARTIAL_APPROVED` and `PENDING_MY_APPROVAL`. From a `NOT_APPROVED` result, keep a post only when it has `pendingApprovers`. `NOT_APPROVED` is every post with `approved: false`, including drafts nobody was asked to approve. Do not call those stuck, and do not report that count as the queue.

**Default when the user does not say whose:** the stuck queue, across every workspace they named. If they named none, ask first.

---

## Step 2: Fetch pending posts

For each workspace in scope:

```
list_posts(
  workspaceId,
  approvalStatus: ["PARTIAL_APPROVED", "PENDING_MY_APPROVAL"]
)
```

For "my approval", pass only `PENDING_MY_APPROVAL`. For "what I sent", pass only `REQUESTED_BY_ME`.

**Approval status reference:**
| Status | Meaning |
|---|---|
| `PENDING_MY_APPROVAL` | Posts where this user is a required approver |
| `NOT_APPROVED` | Every post that is not fully approved, including drafts nobody was asked to approve |
| `PARTIAL_APPROVED` | Posts with some but not all required approvals |
| `REQUESTED_BY_ME` | Posts where this user requested approval from others (can include posts approved since) |

For the stuck queue, do not query `NOT_APPROVED` alone. A post with no `pendingApprovers` was never sent for approval.

Results are paginated (25 posts per page by default; pass `limit: 100` to need fewer calls). While `hasMore` is true, call `list_posts` again with `offset: nextOffset` so no pending post is missed. When `totalCount` is present, it says how many posts match: if there are more than about 50, show the count and the most urgent posts, and ask before listing them all. `totalCount` is absent when `approvalStatus` is only `PENDING_MY_APPROVAL`, so page until `nextOffset` is undefined before reporting that count.

---

## Step 3: Organize and present results

**If results exist**, group by who still has to approve (`pendingApprovers`: name, and how long since `requestedAt`). If that person is no longer in the workspace, say so. For each post show:

- Workspace name
- Platform/page name
- Post preview (first 100–150 chars of `textPreview`)
- Scheduled date (if set) — flag posts that are scheduled soon (within 24–48 hours)
- Current approval status
- Number of approvals received vs. required (if available)

**Sort order within each person:** most urgently scheduled first, then by creation date.

**Format:**

```
⏳ Waiting on [name] since [requestedAt]
  • [Workspace] · [Platform] — "[Post preview...]"
    Scheduled: [date] ⚠️ (if within 48h)
    Status: [approval status]

  • [Workspace] · [Platform] — "[Post preview...]"
    No date set
    Status: Partially approved (1/2)
```

**If no pending posts**, say so clearly. Don't pad the response.

---

## Step 4: Optional follow-up actions

After showing results, offer:

- "Want me to show you the full text of any of these?"
- "Should I check a specific workspace in more detail?"

- "Want me to approve any of these, or send one back with a comment?" — approve with `approve_post`. To send a waiting post back, add the reason with `create_comment` (`teamOnly: true` keeps it from the client). Do not use `disapprove_post` here: it only revokes an approval a post already has, and on a post that is still waiting it changes nothing.

Approve only the posts the user names, after they confirm. This needs an approval workflow in the workspace (`approvalWorkflow` from `get_workspace_details` is not "none") and the user's approve permission. Before approving, mention that approving can auto-schedule the post if the workspace is set up that way, and that a post with a `groupId` (created for several pages at once) is approved together with every post in its group.

---

## Edge cases

- **Many workspaces**: If there are more than 10, tell the user how many and ask them to confirm before fetching each one.
- **No workspace specified**: Ask which workspaces. If they already said "all" or "all clients", check every workspace. The reply names how many workspaces were checked. Never say "nothing pending" after checking only some of them.
- **Posts with problems**: posts that failed to publish (`PUBLISHED_WITH_ERRORS`) and posts with incompatible content (`WITH_ERRORS`, such as an Instagram post without media) are likely blocking issues — call them out separately if the user asks for them or they show up.
