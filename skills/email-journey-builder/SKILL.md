---
name: email-journey-builder
description: Design and build a HelpWell email marketing automation journey on the visual journey canvas, such as onboarding, trial conversion, failed payment, win-back, feature adoption or upsell, triggered by product events, tags, segments or Stripe changes, with personalized emails, waits, branches and goals. Use when someone wants a new automation or drip sequence built for them.
---

# Build an email journey

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first. Journeys need the Journeys tool area; email steps also need email marketing in the workspace's plan. `get_setup_status` says which areas are on.

## 1. Understand the goal

Ask at most two questions, only if the answer changes the build: who it is for, and what should happen (for example "trial users who have not invited a teammate by day 3"). Then gather the facts the journey depends on:

- `list_fields`: the contact fields (from your app, Stripe and enrichment), their merge tags, and the events seen in the last 7 days. Build triggers and conditions only on fields and events that exist here.
- `list_segments` and `list_journeys`: reuse an existing segment, and avoid a journey that already does the same job.
- `list_journey_recipes`: start from a recipe when one fits (onboarding, trials, billing and dunning, retention and churn, expansion, feedback, support follow-up, newsletters).

## 2. Propose the journey

Describe it in plain words before saving anything: trigger, who is excluded, each step in order (email, wait, condition or branch, tag, Slack or teammate notification, conversation), the goal that ends it, and the exit rules. For each email give a subject, preheader and short body that uses merge tags from `list_fields`, with a fallback for empty values. Say what HelpWell will do on its own and what the person must decide.

## 3. Build it as a draft

When the person agrees:

- From a recipe: `create_journey_from_recipe`, then `get_journey` and `update_journey` to fit the trigger, steps and copy.
- From scratch: `create_journey` with the full definition, or `generate_journey` for a single follow-up email written by the workspace's AI.
- Email copy: `get_newsletter` and `update_newsletter` on each step's email, or `use_email_template` with purpose journey.

Everything stays a draft. Then run `test_journey` with one real contact the person names, and show the path they would take and why. `get_journey` lists any problems that stop it going live.

## 4. Going live

`publish_journey` emails real contacts. It returns a preview first: show who can enter, the emails it will send and when, and call again with confirm only after the person says yes. Never publish because a review or draft was requested. Afterwards, `get_journey_performance` shows entries, opens, clicks and goal conversions.

Rules: do not invent events, fields, trial lengths or billing links. Payment status is not marketing consent; HelpWell applies consent, suppressions and the frequency cap itself, so never try to work around them. Stop on reply is off unless the person asks for it.
