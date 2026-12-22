---
name: support-report
description: Summarize HelpWell customer support performance for a week, month or quarter, including ticket volume, response and resolution times, AI support agent resolutions and top topics. Use for a support report, help desk metrics or a team update.
---

# Support report

Resolve the product with `list_products` when the person means one product; otherwise report on the workspace and say so.

Call `get_reports` with `days` of 7, 30 or 90, or with `from` and `to` dates. For a comparison, call it again for the period just before and compare the same figures. `report_summary` adds the AI agent's resolved and unresolved questions and the topics people ask about most.

Write a report someone can read in a minute:

1. One sentence on how support went.
2. The figures that matter, each with its previous value when you have one: conversations, first response time, resolution time, and the share the AI agent resolved.
3. What customers asked about most.
4. One to three suggested actions, each tied to a figure or topic above.

Use only figures HelpWell returned, and name the date range. Do not estimate a missing figure, invent a target or an industry benchmark, or call a change a trend when the counts are small. When a range has no data, say that.

To explain a topic, read a few of its conversations with `list_conversations` and `get_conversation`. Reading a conversation marks its notifications read. Leave customer names, email addresses and private ticket details out of the report unless the person asks for them.

This is a read-only workflow. Offer `knowledge-base-gaps` when unanswered questions stand out, and `support-triage` when old tickets are waiting.
