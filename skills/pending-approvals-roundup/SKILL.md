---
name: pending-approvals-roundup
description: >
  Fetch and summarize all posts pending approval across one or more Planable workspaces.
  Use this skill when the user asks about Planable approvals, wants to know what's waiting
  for review, or says things like "what needs my approval", "show me pending posts",
  "what's waiting for sign-off", "approval queue", "morning check-in on approvals", or
  "what posts are stuck".
---

# Pending approvals roundup

Surface all posts waiting for approval across one or more Planable workspaces, so nothing gets missed.

## How this skill works

1. Identify which workspaces to check
2. Fetch posts filtered by approval status
3. Summarize clearly — grouped by who still has to approve, with post previews and context

---

## If Planable isn't connected

If no Planable tools are available, or the first Planable call returns a sign-in error, stop and tell the user: "Planable isn't connected. Connect the Planable connector from the Claude directory, or reconnect it, then try again. In Claude Code, connect it on claude.ai, then start a new session."

## Step 1: Scope the check

Ask (or infer from context):

- **Which workspaces?** — a specific client, a list, or all workspaces. If the user names none and there is more than one workspace, ask which ones before fetching. Do not pick a subset on your own.
- **Whose approvals?**
  - "my approval", "needs my approval", "waiting on me" → `PENDING_MY_APPROVAL`
  - "I requested", "waiting on the client", "what I sent for approval" → `REQUESTED_BY_ME`
  - "stuck", "waiting for sign-off", "approval queue", or any approval question that does not say whose → posts someone was asked to approve

**Stuck queue:** skip a workspace whose `approvalWorkflow` from `get_workspace_details` is "none": nobody can be asked to approve there. In the others, fetch the unpublished `NOT_APPROVED` posts and keep only the posts that have `pendingApprovers`. `NOT_APPROVED` is every post with `approved: false`, including drafts nobody was asked to approve. A post without `pendingApprovers` is not waiting on anyone. Do not call it stuck, do not list it, and do not report the `NOT_APPROVED` count as the queue. `PARTIAL_APPROVED` and `PENDING_MY_APPROVAL` alone miss posts waiting on someone else: in a workspace with a single approval level, a post is either approved or has no approval at all.

**Default when the user does not say whose:** the stuck queue, across every workspace they named. If they named none, ask first.

---

## Step 2: Fetch pending posts

For each workspace in scope:

```
list_posts(
  workspaceId,
  approvalStatus: ["NOT_APPROVED"],
  postStatus: ["NOT_PUBLISHED"],
  includeText: false,
  limit: 100
)
```

Keep only the posts that have `pendingApprovers`. Most posts this returns are drafts you drop, so `includeText: false` keeps each page small. For the text preview, call `get_post` only for the posts you show.

For "my approval", pass only `approvalStatus: ["PENDING_MY_APPROVAL"]`. For "what I sent", pass only `approvalStatus: ["REQUESTED_BY_ME"]`. These lists are short: leave out `postStatus` and `includeText`, and use `textPreview` from the list.

**Approval status reference:**
| Status | Meaning |
|---|---|
| `PENDING_MY_APPROVAL` | Posts where this user is a required approver |
| `NOT_APPROVED` | Every post that is not fully approved, including drafts nobody was asked to approve |
| `PARTIAL_APPROVED` | Posts with some but not all required approvals |
| `REQUESTED_BY_ME` | Posts where this user requested approval from others (can include posts approved or published since) |

Results are paginated, 25 posts per page by default, and `limit: 100` needs fewer calls. While `hasMore` is true, call `list_posts` again with `offset: nextOffset` so no pending post is missed. For the stuck queue, `totalCount` also counts drafts nobody was asked to approve, so count only the posts you kept. If more than about 50 posts are waiting, show the count and the most urgent posts, and ask before listing them all. `totalCount` is absent when `approvalStatus` is only `PENDING_MY_APPROVAL`, so page until `nextOffset` is undefined before reporting that count.

---

## Step 3: Organize and present results

**If results exist**, group by who still has to approve, and how long since `requestedAt`. `pendingApprovers` gives each person's `userId`: call `list_workspace_members` once per workspace for their names. A `userId` it does not return belongs to someone who has left the workspace, so say that. For "what I sent" only, a post without `pendingApprovers` is no longer waiting: list it in a separate "No longer waiting" group. Say it was approved only when the post shows `approved: true`; if it shows `published: true` with `approved: false`, say it was published without approval. For each post show:

- Workspace name
- Platform/page name
- Post preview (first 100–150 chars of `textPreview`, or of `plainText` from `get_post`)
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

- "Want me to approve any of these, or send one back with a comment?" — approve with `approve_post`. To send a waiting post back, add the reason with `create_comment` (`teamOnly: true` keeps it from the client). Do not use `disapprove_post` here: it only revokes an approval a post already has, and on a post that is still waiting it changes nothing. A comment does not change the approval either: the post stays waiting on the same person and shows up in the next roundup. Tell the user that when you add it.

Approve only the posts the user names, after they confirm. This needs an approval workflow in the workspace (`approvalWorkflow` from `get_workspace_details` is not "none") and the user's approve permission. Before approving, mention that approving can auto-schedule the post if the workspace is set up that way, and that a post with a `groupId` (created for several pages at once) is approved together with every post in its group.

---

## Edge cases

- **Many workspaces**: If there are more than 10, tell the user how many and ask them to confirm before fetching each one.
- **No workspace specified**: Ask which workspaces. If they already said "all" or "all clients", check every workspace. The reply names how many workspaces were checked. Never say "nothing pending" after checking only some of them.
- **Posts with problems**: posts that failed to publish (`PUBLISHED_WITH_ERRORS`) and posts with incompatible content (`WITH_ERRORS`, such as an Instagram post without media) are likely blocking issues — call them out separately if the user asks for them or they show up.
