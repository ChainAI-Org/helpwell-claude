---
name: in-app-announcement
description: Announce a feature or nudge users inside your product with HelpWell in-app messages (chat messages, pop-ups and banners) targeted by page, segment or behaviour, then test, publish and measure them. Use to announce a launch, drive feature adoption, collect feedback or promote an upgrade in-app.
---

# In-app announcement

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first. These tools are in the In-app messages and forms area, and need the chat widget installed (`get_widget_install`).

1. **Goal and audience.** What should people notice or do, who should see it (a segment from `list_segments`, a page, signed-in users), and when to stop. `list_proactive_messages` shows what is already live, so two messages do not compete; the per-visit cap applies to all of them.
2. **Pick the format.** A chat message for a personal nudge, a banner for a short notice across pages, a pop-up for a launch that deserves attention. Say why.
3. **Write it.** Short headline, one sentence of value, one button. `write_proactive_message_copy` can draft it with the workspace's AI. Use facts from `list_changelog_entries` or `read_article` and link the help article when there is one.
4. **Save as a draft.** `create_proactive_message`, then `update_proactive_message` for targeting and timing. Visitors see nothing yet.
5. **Test.** `test_proactive_message` shows it once to the person's own email on their next visit to the product's site, outside its rules and stats. It returns a preview first.
6. **Publish** only when the person says so: `publish_proactive_message` returns a preview of who will see it; confirm before calling again. `pause_proactive_message` takes it down.
7. **Measure.** `get_proactive_message_report` and `list_proactive_message_people` show views, clicks and who saw it.

To follow up by email, hand over to `newsletter-writer` or `email-journey-builder`. Do not make claims the product cannot back up.
