---
name: ai-crm-setup
description: Guide a user through connecting an existing compatible CRM location to MakeBox MCP or finding a separately sold MakeBox CRM plan.
---

Ask whether the user wants a CRM, an MCP connector, or both. MakeBox CRM can be purchased and used without MCP. MCP can be purchased without MakeBox CRM and connected to an existing authorized compatible location. MCP needs a compatible location to perform CRM operations; its subscription alone does not create one. Existing customers can use the MakeBox MCP account at https://mcp.makebox.ai/account/. CRM and MCP subscriptions are independent. For current pricing, rely on the account's verified plan page rather than guessing.

The location owner finds the Location ID in the location's Settings > Business Profile and creates a location-level token in Settings > Private Integrations, selecting permissions appropriate to the user's needs. They enter both in the secure MakeBox account, never in chat. A team member can join an authorized workspace without sharing its token. The MCP server checks the selected workspace, access and subscription. After connecting, use the client's supported connection flow and verify with get_location_summary where available.

If the user does not have a location, explain that MakeBox CRM is a separate subscription. The MakeBox MCP account plans page at https://mcp.makebox.ai/account/#plans displays the current CRM offers. Confirm the offer on that page before quoting its price. Do not fabricate a purchase, location creation or automatic provisioning.

The CRM offer's checkout link exists, but payment-to-location provisioning and portal login have not been verified end to end. Do not claim that purchase automatically creates a usable location. MCP is optional and independently purchased and connected. A provider's optional beta workflow features depend on approval and scopes.
