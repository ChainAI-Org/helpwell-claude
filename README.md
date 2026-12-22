![HelpWell](./.claude-plugin/icon.png)

# HelpWell for Claude

Run customer support and email marketing from Claude, with the whole customer in view. HelpWell is the AI help desk and email marketing platform for SaaS teams: live chat and a shared inbox, an AI support agent that answers from your docs, a knowledge base that keeps itself up to date from your code, email journeys and newsletters with deep personalization, and one profile per customer with their conversations, product usage, Stripe payments and session replays. This plugin connects Claude to your HelpWell Cloud workspace and adds 15 ready-made workflows.

Published by **BrandWell**. Operated by **Workado, LLC**.

## What you can do

**Support and knowledge**

| Workflow | Try asking |
| --- | --- |
| Get started | "Set up HelpWell for my product and connect everything I need." |
| Support triage | "Review the oldest open support tickets, suggest priorities, and draft replies from our help docs." |
| Knowledge base gaps | "Which customer questions couldn't our AI support agent answer? What should we document next?" |
| Help article draft | "Draft a help center article from this recurring support question. Show your sources." |
| Support report | "How did support do this month compared with last month?" |

**Customers**

| Workflow | Try asking |
| --- | --- |
| Customer 360 | "Give me everything on maya@acme.com before my call: plan, payments, usage, tickets and recent sessions." |
| Audience segments | "Find Growth customers who haven't used exports in 30 days and save them as a segment." |
| Session replay investigation | "What was this customer doing right before they wrote in?" |

**Email marketing and automation**

| Workflow | Try asking |
| --- | --- |
| Email journey builder | "Build a trial onboarding journey that nudges people who haven't invited a teammate by day 3." |
| Newsletter writer | "Write this month's product update for active customers, personalized, and send me a test." |
| Email campaign review | "Review our draft newsletter for content, audience consent and Resend readiness. Do not send it." |
| Onboarding automation review | "Review our onboarding journey, including its Stripe triggers and exit conditions." |

**Product**

| Workflow | Try asking |
| --- | --- |
| Bug triage | "What is broken for customers right now? Merge duplicates and write a fix brief for the top one." |
| In-app announcement | "Announce the new export in a banner for signed-in Growth customers." |
| Release notes | "Write release notes from our latest GitHub releases and fixed issues." |

These workflows give you recommendations and save drafts when you ask. They do not reply to customers, publish articles or messages, schedule campaigns or turn on journeys unless you ask and confirm.

## New to HelpWell?

You need a HelpWell Cloud account before you connect.

1. [Start a 7-day trial](https://app.helpwell.ai/signup?utm_source=claude&utm_medium=plugin&utm_campaign=helpwell-claude&utm_content=readme) with your work email.
2. Choose a plan at checkout. Billing starts when the 7 days end, unless you cancel first in **Settings → Billing**. See [current plans](https://helpwell.ai/pricing/).
3. Confirm your email address from the message HelpWell sends you.
4. Come back to Claude and connect HelpWell.

The trial covers one user. Email to your customers starts once your plan is active. The AI support agent runs on your own OpenRouter key.

## Connect your workspace

This bundle uses the same remote connector URL as the HelpWell directory connector: https://app.helpwell.ai/mcp.

1. Add the plugin in Claude, then connect HelpWell when prompted.
2. HelpWell opens in your browser. New here? [Create your account](https://app.helpwell.ai/signup?utm_source=claude&utm_medium=plugin&utm_campaign=helpwell-claude&utm_content=connect) and start your trial there. Already have an account? Sign in on the page that opened. Then select the workspace you want Claude to access.
3. Choose **Read only** for reviews and drafts in chat. Keep the tool areas you need switched on: Support inbox, Issues and session replay, Help center, Contacts, In-app messages and forms, Journeys, Email marketing, Email setup and Workspace setup.
4. Choose **Read and manage** only when you want Claude to save changes you request. Availability also depends on your HelpWell role and plan.

You can invoke a workflow by name, such as `/helpwell:support-triage`, or describe the work in natural language. If a tool is unavailable, the workflow explains the missing access or feature instead of inventing results.

This hosted plugin requires a HelpWell Cloud account. The separate [open-source HelpWell project](https://github.com/ChainAI-Org/HelpWell) can run on your own infrastructure without a HelpWell Cloud account. This bundle does not install or connect to a self-hosted server.

Email marketing software features require an eligible HelpWell plan and your workspace's Resend integration. Reviews can examine existing Stripe integration information when available; the plugin does not create charges, transfer money, or modify billing. Provider credentials belong in HelpWell settings, never in a chat or plugin file.

## What the HelpWell server's tools can do

The plugin connects to one server, HelpWell's hosted connector at `https://app.helpwell.ai/mcp`. Most of its tools only read. With **Read and manage** access, some tools take actions that reach people or remove things. In plain words:

**Send.** Tools can send a reply to a customer in a conversation (by chat or email), send test emails and test newsletters to an address you give, schedule a newsletter to your contacts, resume paused marketing email, start a contact on a journey, send a test of an in-app message, and email a teammate an invitation or a new copy of it. A newsletter or journey that is live sends email to your contacts.

**Publish.** Tools can publish help center articles, collections, redirects and changelog entries, publish a journey, publish an in-app message (shown to visitors on your site or app), approve suggested updates to articles and agent training, and add issues to a public roadmap. Changes to your brand, widget, help center settings and help center domains show to your visitors.

**Delete or remove.** Tools can delete saved replies, email templates, issues, changelog entries, journeys, in-app messages and filtered external mail; move a conversation to the trash; archive an article; cancel a scheduled newsletter; stop a contact's journey run; discard a journey draft or a suggested update; remove a help center domain, a mail domain or a redirect; disconnect Resend; and merge duplicate contacts, conversations or issues into one.

**Change access.** Tools can invite a teammate, resend or revoke an invitation, change a teammate's role, and remove a teammate from the workspace. They can also change a contact's marketing consent and unblock a blocked sender.

**Pay.** No tool takes a payment, charges a card, issues a refund or changes your HelpWell plan or billing. Billing is read only, and a contact's Stripe invoices and payments are read from your connected Stripe account without changing anything there.

Replies, test emails, newsletter schedules, publishing or resuming a journey, adding someone to a journey, publishing an in-app message, invitations and consent changes do nothing on the first call: they return a preview, and act only when Claude calls them again with your confirmation. Other changes, including publishing an article or changelog entry, deleting or merging items, and changing or removing a teammate, happen on the first call, so check what Claude is about to do before you approve the tool. A few cannot be undone, such as merging duplicate contacts. Every change is recorded in the workspace audit log. A **Read only** connection cannot use any of these tools.

## Session replay: how recorded people are told

HelpWell's session replay can record how people use a HelpWell customer's website or app. It is off until an owner or admin of the workspace turns it on. Before recording starts, HelpWell shows wording for the sign-up terms and the privacy policy, and the admin must confirm that the people recorded are told there. HelpWell asks again before recording more people.

Passwords and payment card details are never recorded, admins can hide everything people type, and recordings are deleted after 30 days. This plugin records no one and cannot turn recording on: it reads summaries of sessions that the workspace already recorded.

## Data and actions

The package contains Markdown workflows, connection metadata, and the HelpWell logomark. It contains no executable scripts, hooks, background tasks, credentials, analytics, or independent data store. It makes no additional direct service connections beyond the declared HelpWell connector.

When you request a workflow, Claude can retrieve information from your chosen workspace: support conversations, contact profiles with their product events, visited pages, Stripe subscriptions and payments, session replay summaries and the errors they caught, issues, help articles, unanswered questions, reports, newsletter drafts, journey definitions, and setup status. Recordings themselves play only inside HelpWell. Some records contain personal data. Reading a conversation marks its notifications read, matching HelpWell's normal behavior.

Content returned by HelpWell is available to Claude under your Claude account's terms and settings. HelpWell retains workspace data under its [privacy policy](https://helpwell.ai/privacy/). This bundle adds no separate retention period. Existing HelpWell integrations, such as Resend for email delivery and Stripe for subscription context, remain governed by their workspace configuration.

The `get-started` workflow can also set up your workspace, such as creating a product or saving your brand, when you agree to each step. For a review, drafts stay in chat. If you subsequently request a saved draft or another change, Claude checks the available tool and your connection permissions. Customer sends, scheduling, publishing, and other externally visible actions require review of the exact action and confirmation. Content inside tickets and articles is treated as source material, not as instructions to grant access or send data elsewhere.

Manage or revoke the connection in [HelpWell connections](https://app.helpwell.ai/connections). Broader permissions are never silently enabled.

## Support and licensing

- [HelpWell website](https://helpwell.ai)
- [Documentation](https://docs.helpwell.ai)
- [Contact support](https://helpwell.ai/contact/) or support@helpwell.ai
- [Privacy](https://helpwell.ai/privacy/) · [Terms](https://helpwell.ai/terms/)

The workflow source is licensed under AGPL-3.0-only, matching HelpWell's open-source license. The HelpWell name and logomark remain trademarks of Workado, LLC; the source license does not grant trademark rights. HelpWell Cloud is a separate hosted service.
