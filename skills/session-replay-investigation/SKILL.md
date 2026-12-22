---
name: session-replay-investigation
description: Investigate HelpWell session replays to see what a customer did before they wrote in, where people get stuck on a page, or what led to an error, rage click or failed request. Use for "what happened in this session?", "why did this customer get stuck?" or UX research on a page or flow.
---

# Session replay investigation

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first. Session replay is part of HelpWell's Growth plan and the Issues and session replay tool area. If `list_sessions` says recording is off or not in the plan, say so and offer `settings_link` with page replays.

Pick the starting point:

- **A customer:** `search_contacts`, then `list_sessions` with their contactId. When they wrote in, `get_conversation` gives the time, and the session around it is the one to read.
- **A page or flow:** `list_session_pages` to find the page key, then `list_sessions` with that page, often with problems true.
- **An error or issue:** `get_issue`, then the sessions it lists.
- **Recent trouble:** `list_sessions` with problems true, or chats true for visits where someone asked for help.

Read the two to five most relevant sessions with `get_session`: the pages in order, the summary, and every error, failed request, rage click and dead click with its time and page.

Report in plain words:

1. What the person was trying to do, and how far they got.
2. Where it went wrong, with the moment and page, and the evidence (the error message, the failed request and its status, the element they clicked repeatedly).
3. Whether it was a bug, a confusing screen or expected behaviour, marked as your reading when the data cannot prove it.
4. What to do: a reply for the customer, an issue (`create_issue`, or the existing one from `list_issues`), or a help article. Give the session links so the team can watch the moments you cite.

Before recording starts, HelpWell has a workspace admin confirm that their terms or privacy policy says so. If someone asks to turn recording on, say they need that wording in place first, and that the settings page has a sample for their legal team to review.

Recordings can contain personal data. Quote only what is needed, and never copy typed values, payment details or anything hidden in recordings into issues or replies. This workflow only reads; creating an issue or replying is a separate step the person asks for.
