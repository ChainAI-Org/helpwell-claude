---
name: get-started
description: Set up HelpWell from Claude, from sign-up to a complete view of every customer. Use when someone is new to HelpWell, has no account yet, has not connected HelpWell, or asks what is left to set up or connect, such as the chat widget, AI support agent, help center, support and marketing email, contacts from their app, Stripe, session replay, Slack or GitHub.
---

# Get started with HelpWell

First find out which of these three applies. Try `get_setup_status`. If HelpWell's tools are not available, or the sign-in did not finish, ask one question: "Do you already have a HelpWell account?"

## No account yet

HelpWell's tools work only with a HelpWell Cloud account. Give these steps, in this order, because the sign-in is simplest when the trial has already started:

1. Open the sign-up page, https://app.helpwell.ai/signup?utm_source=claude&utm_medium=plugin&utm_campaign=helpwell-claude&utm_content=get-started, and sign up with a work email. Always give this link, never the sign-in page. Free personal mailboxes are not accepted.
2. Choose a plan and complete checkout to start the 7-day trial. Billing starts when the 7 days end unless they cancel first in Settings, Billing. The HelpWell website has current prices.
3. Open the confirmation email and confirm the address.
4. Come back to Claude, connect HelpWell, choose the workspace and press Allow access.

Say plainly that the trial is for one user, and that email to customers starts once the plan is active. Only if they ask about hosting HelpWell themselves: there is a separate open-source edition, and this plugin does not connect to it.

Never create the account, accept terms, choose a plan or enter payment details for the person. Never ask for a password or card in the chat.

## Has an account, not connected

Ask them to connect HelpWell from this plugin. If the page opens on sign-up, they choose **Already have an account? Sign in**. Then they choose the workspace, then choose **Read only** or **Read and manage** and the tool areas they want. If the page says to confirm their email or start their trial first, they do that and then connect again.

## Connected

Use `get_setup_status` and work from what it returns, not from memory. The goal is that the person configures as little as possible: you do each step a tool can do, and for the rest you hand them the one link where they approve or paste something.

1. Say in a line or two what is done and what is left.
2. Suggest the next unfinished step only. The usual order:
   - **Product and brand:** `create_product` if there is none. `import_brand_from_website` returns the logo and colors without saving; show them, then `update_brand`.
   - **AI support agent:** the OpenRouter key goes in through `settings_link` page ai. `get_agent` and `update_agent` set its name, tone, instructions and when it hands a conversation to a person.
   - **Knowledge base:** connect GitHub (`settings_link` page repositories), then `build_knowledge_base` drafts articles from the code, and HelpWell keeps them current as the code changes. Or `create_article` for a first few by hand (drafts unless told to publish).
   - **Chat widget and contacts from the app:** `get_widget_install` gives the script tag and the server code that signs signed-in users, so each visitor becomes a known contact with the fields and events your app sends. Offer to add it to their code if they have their repository open; the identity secret is only shown in the app (page install).
   - **Stripe:** `settings_link` page stripe. Customers, plans, subscriptions and payments then appear on each contact and can start journeys.
   - **Email:** `settings_link` page email for the Resend key, then the email setup tools add the sending domain and show the exact DNS records. Support replies and the support inbox come next.
   - **Session replay:** `get_session_replay_settings` shows whether visits are recorded; `settings_link` page replays changes who is recorded and what is hidden. Before recording starts, an admin confirms there that the people recorded are told, in the sign-up terms or privacy policy; the page has sample wording.
   - **Help center address and Slack:** `settings_link` pages domains and slack.
3. For a step a tool can do, say what will change and do it when the person agrees.
4. For a step that needs an API key or an approval, use `settings_link` and let the person paste or approve it there. Never accept a key in the chat. Every page in HelpWell also has ready-made instructions for an AI agent, so a coding agent can do the code side of a step.

If `get_setup_status` says a tool area is switched off or not in the plan, say so and give the link it returns. Do not work around it.

Once the basics work, point to what comes next: `customer-360` for a full view of a customer, `email-journey-builder` for automations, `support-triage` for the inbox.
