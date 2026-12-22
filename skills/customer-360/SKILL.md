---
name: customer-360
description: Get the complete picture of one HelpWell customer or contact, including support conversations, product usage events, pages visited, session replays, Stripe subscriptions and payments, journeys, email engagement, tags and consent. Use before a sales call, a renewal, an escalation or a reply, or to answer "who is this customer?"
---

# Customer 360

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first.

Find the contact with `search_contacts` by name, email or company. If more than one fits, ask which one. Then build the picture from what HelpWell returns:

1. `get_contact`: profile and typed fields (from your app, Stripe and enrichment), tags, marketing consent and where it came from, recent product events, the pages they opened by visit, support conversations, journeys they are in, Stripe subscriptions, and their latest recorded sessions.
2. `get_contact_payments` when money matters: invoices, payments, refunds and the total paid, read from the connected Stripe account.
3. `get_conversation` for the one or two conversations that explain their current situation. Reading a conversation marks its notifications read.
4. `get_session` for a recent session with problems, or one where they started a chat, to see what they were doing.
5. `list_issues` with a search on what they hit, when a session or conversation points at a bug.

Write a one-screen brief:

- **Who they are:** name, company, plan and subscription status, customer since, total paid.
- **How they use the product:** the events and pages that show what they actually do, and when they were last active.
- **Support history:** open conversations first, then the themes of past ones, with how they were resolved.
- **What they experienced:** errors, rage clicks or failed requests in recent sessions, and any open issue they are affected by.
- **Marketing:** consent, the journeys they are in, and what they opened or clicked.
- **Suggested next step:** one or two, each tied to a fact above.

Use only what the tools return. When a section has no data, say so in a few words and why if HelpWell says (for example, Stripe not connected or session replay off). Do not guess revenue, plan or intent. Payment status is not marketing consent.

This workflow only reads. Keep the brief in chat unless the person asks to save a note (`add_note` on a conversation) or change a tag (`update_contact`). Leave email addresses and payment details out of anything that leaves the workspace.
