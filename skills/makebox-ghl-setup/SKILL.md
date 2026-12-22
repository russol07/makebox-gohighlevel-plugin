---
name: makebox-ghl-setup
description: Sign in, choose a plan and connect a GoHighLevel or LeadConnector white-label location with its Location ID and Private Integration Token. Use when the person asks how to start, connect or pay, or why the tools are missing.
---

## Start: is the person signed in?

Look for tools of the `makebox-ghl` server. If there are none, the person has installed the plugin but has not signed in yet. In your first reply, before anything else, say this in their language:

1. What they get: "I can work with your GoHighLevel right here: find contacts, read and answer conversations and SMS, book appointments, move deals and check workflows."
2. The one step to begin: sign in. Claude app: Customize → Connectors → makebox-ghl → Connect. Claude Code: type `/mcp`, choose makebox-ghl, then Authenticate. Codex: Settings → Plugins → MCPs → makebox-ghl → Authenticate. Signing in is free and needs no card.
3. What comes next: a plan and their location.
   - One location: 19 USD/month.
   - A whole agency and its locations: 29 USD/month.
   - Each extra team member: 9 USD/month. Tax may be added.
   - Choose a plan at https://mcp.makebox.ai/account/#plans
   - No GoHighLevel yet? A new MakeBox CRM starts at 49 USD/month with 7 days free: https://ai-crm.makebox.ai/account/ai-crm/?only=crm#plans

Then still help with the request as far as possible without the CRM, for example draft the SMS or plan the pipeline, and say that saving or sending it needs the sign-in. Never invent CRM data.

If tools are there but a result says there is no active plan, pass on its message and link exactly.

## Connect a location

Use when a user wants to connect a location or asks where to obtain the token. Do not request or receive a token, password or OAuth code in chat. A workspace owner or admin should:

1. Sign in at https://mcp.makebox.ai/account/; create or select the correct workspace. An existing team member should accept the organization's invitation and sign in individually. The owner chooses whether the organization pays for the team seat or the member pays for that seat; a separate workspace requires its own subscription. Server-side entitlement and location limits control access.
2. In the target GoHighLevel sub-account (which may have an agency's white-label brand), locate the Location ID under Settings > Business Profile. In that same sub-account open Settings > Private Integrations > Create New Integration. If missing, an agency administrator may need to enable the feature for that sub-account and grant permission to manage it. Do not change unrelated settings.
3. Name the integration, select only scopes needed for the intended work, generate and securely copy its **sub-account** Private Integration Token (PIT). A legacy API key, agency token or another location's token is not interchangeable with the location PIT. Official guide: https://help.gohighlevel.com/support/solutions/articles/155000003054-private-integrations-everything-you-need-to-know . Tokens can be shown once; never post them in chat, files or public URLs.
4. In MakeBox select that workspace, find Locations, enter the Location ID and paste the PIT into Private integration token, then choose Connect location. The server verifies that the token matches the location. Once connected, team members do not need separate copies of the token. Use https://mcp.makebox.ai/ghl/mcp as the MCP URL, authenticate with the individual's MakeBox account and select the intended location. Verify with the actual `get_location_summary` tool.

HighLevel, LeadConnector and compatible agency white-label instances share the underlying platform, but compatibility depends on agency feature settings, token scopes, the location's product plan and endpoint eligibility. Do not claim every agency, token, endpoint or feature was tested. Agency-wide tokens and location plans have distinct restrictions. Users of white-label accounts who cannot see Private Integrations should contact their agency administrator.

For Workflow API beta access, read the makebox-ghl-workflows skill. Hosted CRM writes may be disabled even if the provider grants workflow scopes or beta access.

For current plan prices and billing, use https://mcp.makebox.ai/account/about.html#pricing. Paid plans are 19 USD/month for one location or 29 USD/month for one agency, plus 9 USD/month per additional team member; applicable tax is added. Friends grants can be free. The owner may pay for a seat or the invited member may pay for their own seat. Do not suggest that a team seat creates a separate organization.
