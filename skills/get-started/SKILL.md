---
name: get-started
description: Set up a HelpWell help desk from Claude. Use when someone is new to HelpWell, has no HelpWell account yet, has not connected HelpWell, or asks what is left to set up, such as the live chat widget, AI support agent, help center or support email.
---

# Get started with HelpWell

First find out which of these three applies. Try `get_setup_status`. If HelpWell's tools are not available, or the sign-in did not finish, ask one question: "Do you already have a HelpWell account?"

## No account yet

HelpWell's tools work only with a HelpWell Cloud account. Give these steps, in this order, because the sign-in is simplest when the trial has already started:

1. Open the sign-up page, https://app.helpwell.ai/signup?utm_source=claude&utm_medium=plugin&utm_campaign=helpwell-claude&utm_content=get-started, and sign up with a work email. Always give this link, never the sign-in page. Free personal mailboxes are not accepted.
2. Choose a plan and complete checkout to start the 7-day trial. Billing starts when the 7 days end unless they cancel first in Settings, Billing. The HelpWell website has current prices.
3. Open the confirmation email and confirm the address.
4. Come back to Claude, connect HelpWell, choose the workspace and press Allow access.

Say plainly that the trial is for one user, and that email to customers starts once the plan is active. If a hosted account does not suit them, mention that HelpWell also has a free open-source edition they can host themselves, and that this plugin does not connect to it.

Never create the account, accept terms, choose a plan or enter payment details for the person. Never ask for a password or card in the chat.

## Has an account, not connected

Ask them to connect HelpWell from this plugin. If the page opens on sign-up, they choose **Already have an account? Sign in**. Then they choose the workspace, then choose **Read only** or **Read and manage** and the tool areas they want. If the page says to confirm their email or start their trial first, they do that and then connect again.

## Connected

Use `get_setup_status` and work from what it returns, not from memory.

1. Say in a line or two what is done and what is left.
2. Suggest the next unfinished step only. Each one comes with its own action or settings page. The usual order is product, brand, AI agent, help articles, chat widget, support email, help center address.
3. For a step a tool can do, say what will change and do it when the person agrees:
   - No product yet: `create_product`.
   - Brand: `import_brand_from_website` returns suggestions without saving. Show them, then `update_brand`.
   - Chat widget: `get_widget_install` gives the snippet for their site.
   - Help articles: `create_article` saves a draft unless told to publish.
4. For a step that needs an API key or an approval, such as OpenRouter for the AI agent, Resend for email, GitHub or Slack, use `settings_link` and let the person paste or approve it there. Never accept a key in the chat.

If `get_setup_status` says a tool area is switched off or not in the plan, say so and give the link it returns. Do not work around it.
