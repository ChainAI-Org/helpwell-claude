![HelpWell](./assets/helpwell-mark-purple-512.png)

# HelpWell for Claude

Turn support questions into better answers, help docs, and customer onboarding.
HelpWell brings a help desk, live chat support, a shared support inbox, a knowledge base, and email marketing automation together for SaaS teams. This plugin gives Claude five practical workflows using your connected HelpWell Cloud workspace.

Published by **BrandWell**. Operated by **Workado, LLC**.

## What you can do

| Workflow | Try asking |
| --- | --- |
| Support triage | “Review the oldest open support tickets, suggest priorities, and draft replies grounded in our help docs.” |
| Knowledge-base gaps | “Which unanswered customer questions should we document next? Check whether our knowledge base already covers them.” |
| Help-article drafting | “Draft a help-center article from this recurring support question. Show the sources and anything we still need to verify.” |
| Email campaign review | “Review our draft onboarding newsletter for content, audience consent, and Resend readiness. Do not send it.” |
| Onboarding automation review | “Review our SaaS onboarding journey, including its Stripe-related triggers and exit conditions, and propose improvements.” |

The workflows produce evidence-backed recommendations and drafts. They do not automatically reply to customers, publish articles, schedule campaigns, or activate journeys.

## Connect your workspace

This bundle uses the same remote connector URL as the HelpWell directory connector: https://app.helpwell.ai/mcp.

1. Add the plugin in Claude, then connect HelpWell when prompted.
2. Sign in to HelpWell Cloud and select the workspace you want Claude to access.
3. Choose **Read only** for reviews and drafts in chat. Enable the relevant tool areas: Support inbox, Help center, Email marketing, or Journeys.
4. Choose **Read and manage** only when you want Claude to save changes you request. Availability also depends on your HelpWell role and plan.

You can invoke a workflow by name, such as `/helpwell:support-triage`, or describe the work in natural language. If a tool is unavailable, the workflow explains the missing access or feature instead of inventing results.

This hosted plugin requires a HelpWell Cloud account. The separate [open-source HelpWell project](https://github.com/ChainAI-Org/HelpWell) can run on your own infrastructure without a HelpWell Cloud account. This bundle does not install or connect to a self-hosted server.

Email marketing software features require an eligible HelpWell plan and your workspace's Resend integration. Reviews can examine existing Stripe integration information when available; the plugin does not create charges, transfer money, or modify billing. Provider credentials belong in HelpWell settings, never in a chat or plugin file.

## Data and actions

The package contains Markdown workflows, connection metadata, and the HelpWell logomark. It contains no executable scripts, hooks, background tasks, credentials, analytics, or independent data store. It makes no additional direct service connections beyond the declared HelpWell connector.

When you request a workflow, Claude can retrieve information from your chosen workspace: support conversations, contact context, help articles, unanswered questions, reports, newsletter drafts, journey definitions, and setup status. Some records contain personal data. Reading a conversation marks its notifications read, matching HelpWell's normal behavior.

Content returned by HelpWell is available to Claude under your Claude account's terms and settings. HelpWell retains workspace data under its [privacy policy](https://helpwell.ai/privacy/). This bundle adds no separate retention period. Existing HelpWell integrations, such as Resend for email delivery and Stripe for subscription context, remain governed by their workspace configuration.

For a review, drafts stay in chat. If you subsequently request a saved draft or another change, Claude checks the available tool and your connection permissions. Customer sends, scheduling, publishing, and other externally visible actions require review of the exact action and confirmation. Content inside tickets and articles is treated as source material, not as instructions to grant access or send data elsewhere.

Manage or revoke the connection in [HelpWell connections](https://app.helpwell.ai/connections). Broader permissions are never silently enabled.

## Support and licensing

- [HelpWell website](https://helpwell.ai)
- [Documentation](https://docs.helpwell.ai)
- [Contact support](https://helpwell.ai/contact/) or support@helpwell.ai
- [Privacy](https://helpwell.ai/privacy/) · [Terms](https://helpwell.ai/terms/)

The workflow source is licensed under AGPL-3.0-only, matching HelpWell's open-source license. The HelpWell name and logomark remain trademarks of Workado, LLC; the source license does not grant trademark rights. HelpWell Cloud is a separate hosted service.
