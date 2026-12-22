---
name: audience-segments
description: Build HelpWell contact segments from product usage, events, Stripe plan and subscription status, enrichment, tags, consent and email engagement, then size them and use them in newsletters, journeys and in-app messages. Use to find power users, at-risk or churned customers, trial users who have not activated, or any audience.
---

# Audience segments

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first.

1. **What exists.** `list_fields` lists every contact field by source (HelpWell, Stripe, enrichment, your app) with its type and how many contacts have it, plus the events seen in the last 7 days. `list_segments` shows saved segments and their size now. Reuse one when it already fits.
2. **Translate the ask.** Turn "trial users who never connected email" or "customers on Growth who opened nothing in 60 days" into rules on fields that exist. Say plainly when an idea needs data HelpWell does not have yet, and which page or setup step would bring it in (for example sending a field from your app on the Install page, or connecting Stripe with `settings_link`).
3. **Size it.** `count_contacts` and `search_contacts` with sample results let the person sanity-check who is in it. Show a few example contacts by name only.
4. **Save it.** With the person's agreement, `create_segment` or `update_segment`. Warn before changing a segment that a live journey starts on: people who now match can enter it.
5. **Use it.** Offer the next step: a newsletter (`newsletter-writer`), a journey (`email-journey-builder`), or an in-app message (`in-app-announcement`). For email, `count_newsletter_audience` shows how many can actually receive it after consent and suppressions.

To tag people instead of saving rules, `tag_contacts` adds or removes tags in bulk, and tagging can start journeys that begin on a tag: say so first. Never change marketing consent to grow a segment; `set_contact_consent` is only for a real opt-in or opt-out the person reports.
