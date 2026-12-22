---
name: ai-crm-setup
description: Sign in, choose a plan, connect a CRM location or get a new CRM for AI CRM by MakeBox. Use when the person asks how to start, connect, pay, or why the tools are missing.
---

## Start: is the person signed in?

Look for tools of the `makebox-crm` server. If there are none, the person has installed the plugin but has not signed in yet. In your first reply, before anything else, say this in their language:

1. What they get: "I can work with your CRM right here: find contacts, read and answer conversations, book appointments and move deals."
2. The one step to begin: sign in. Claude app: Customize → Connectors → makebox-crm → Connect. Claude Code: type `/mcp`, choose makebox-crm, then Authenticate. Signing in is free and needs no card.
3. What comes next:
   - They already use GoHighLevel or MakeBox CRM: the AI connector is 19 USD/month for one location.
   - They have no CRM: a MakeBox CRM starts at 49 USD/month with 7 days free, and the connector is added in the same cart.
   - Both are chosen at https://ai-crm.makebox.ai/account/ai-crm/#plans

Then still help with the request as far as possible without the CRM, for example draft the reply or plan the pipeline, and say that saving it to the CRM needs the sign-in. Never invent CRM data.

If tools are there but a result says there is no active plan, pass on its message and link exactly.

## They already have GoHighLevel or MakeBox CRM

1. Choose the AI connector, 19 USD/month, at https://ai-crm.makebox.ai/account/ai-crm/#plans
2. In the CRM: Settings → Business Profile has the Location ID; Settings → Private Integrations creates a token for that location.
3. Enter both in the MakeBox account, never in chat.
4. Come back and ask for the location summary to confirm the connection.

## They need a CRM

Plans: Starter 49 USD, Growth 149 USD, Scale 349 USD a month. The first 7 days are free, a card is required, and new customers get 50% off the first paid month. Phone, SMS, email and AI usage inside the CRM is billed separately. After checkout an activation email arrives; if nothing comes in 10 minutes, write to sales@makebox.ai. The connector has no free trial.

The plans page shows the current prices: if it differs from this text, the page is right. Do not claim that a payment or a connection worked until the account or a tool shows it.
