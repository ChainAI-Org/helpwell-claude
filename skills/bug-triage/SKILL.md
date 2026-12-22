---
name: bug-triage
description: Triage HelpWell's issue tracker, which groups JavaScript errors, failed requests, rage clicks and dead clicks caught by session replay with bugs and feature requests reported from support chats. Rank by customer impact, merge duplicates, prepare a fix brief for a coding agent, and put issues on the roadmap. Use for bug triage, issue tracking or "what is broken for customers?"
---

# Bug triage

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first. These tools are in the Issues and session replay area.

1. **The queue.** `list_issues` (open, sorted by people affected; `chats` sorts by customers waiting on a fix). Warnings are left out unless asked for. State how many you looked at.
2. **Understand each top issue.** `get_issue` returns the stack trace, console errors and failed requests around it, the steps people took, browsers, the repository, its GitHub issue, and what customers said (their words, never their names). Open one of its sessions with `get_session` when the steps are unclear.
3. **Rank.** People affected, customers waiting in chat, how recent, and whether it blocks a core task such as sign-in, checkout or saving work. Separate what the data shows from your judgment.
4. **Tidy up**, only with the person's agreement:
   - Same problem reported twice: `merge_issues` (cannot be split again; say so first).
   - Related problems to fix together: `combine_issues` puts them under one parent.
   - Status, assignee, due date or estimate: `update_issue`.
   - Findings for the team: `comment_issue`.
   - Feature requests: `list_issue_roadmaps`, then `add_issue_to_roadmap` (internal roadmaps only; customers waiting become votes).
5. **Fix brief.** For an issue someone will fix now, write a brief a coding agent can act on: the symptom, where it happens, the evidence (stack frame, request and response, steps), the likely cause marked as a hypothesis, and how to verify the fix. When a coding agent fixes it, it can reference the GitHub issue with "Fixes #number" and set the status with `update_issue`.

Never paste customer names, emails or payment details into an issue, comment or GitHub. Do not mark an issue fixed without evidence that the fix shipped. Deleting an issue (`delete_issue`) is permanent: only on an explicit request.
