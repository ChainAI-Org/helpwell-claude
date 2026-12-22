---
name: newsletter-writer
description: Write a HelpWell newsletter or product update email with dynamic personalization tags, pick its audience segment, preview it as a real contact, send a test and get it ready to schedule. Use to draft a newsletter, announcement, product update or customer email campaign.
---

# Write a newsletter

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first. Newsletters need email marketing in the workspace's plan and the Email marketing tool area.

1. **Brief.** Ask what it is about and who it is for, unless the person already said. Pull real material when it helps: `list_changelog_entries` for what shipped, `list_issues` for fixed problems people asked about, `get_reports` for help center or support facts. Never invent features, numbers or customer quotes.
2. **Audience.** `list_segments` for a saved audience, or `create_segment` when the person agrees to a new one. `count_newsletter_audience` shows how many it reaches after consent, suppressions and the frequency cap.
3. **Personalization.** `list_fields` lists the merge tags this workspace has (for example first name, company, plan, or any field your app or Stripe sends). Use them where they make the email better, each with a sensible fallback.
4. **Draft.** Start from `list_email_templates` and `use_email_template`, or `create_newsletter` with the copy you wrote, or `generate_newsletter` to have the workspace's AI write it from your brief. It is saved as a draft; nothing is sent.
5. **Check.** `preview_newsletter` as one or two real contacts shows the merged subject and body and any tag that prints nothing. `check_newsletter` runs every content, link, sender and audience check. Fix what they report with `update_newsletter`.
6. **Test.** `send_test_newsletter` emails it, marked [TEST], to the connected person only. It returns a preview first; confirm with the person.

Scheduling is a separate decision. When the person asks, `schedule_newsletter` can send now, at a time, at a local time in each contact's time zone, or at each contact's best time. It returns a preview: show the audience count, sender, subject and timing, and confirm. `cancel_newsletter` stops it before it goes. After sending, `get_newsletter_results` gives opens, clicks by link, A/B subject results and survey responses.

Write plainly, lead with the reader's benefit, one call to action. Do not weaken consent or suppression to grow an audience.
