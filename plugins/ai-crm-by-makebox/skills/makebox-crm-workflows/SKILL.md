---
name: makebox-crm-workflows
description: Inspect MakeBox CRM workflows, check extended Workflow API eligibility and guide an owner to the provider's beta request when required.
---

Verify the selected location. Use `list_workflows` for the list and `get_workflow_api_status` to check extended Workflow API availability. A successful list does not establish permission to create or edit definitions. `WORKFLOW_API_NOT_ENABLED_FOR_LOCATION` means this location is not enabled for the private beta; adding scopes or changing a subscription alone does not enroll it. Other errors can mean something else: do not automatically label every error as lack of beta access.

The CRM platform's current official guide links its application form at https://link.apisystem.tech/widget/form/qqPIi8Ue6zdqIaHb2cXE . For details, contact the CRM platform support team. If the form is inaccessible or changes, follow the current guide or contact CRM support. Do not submit an application or send a message on the user's behalf without explicit authorization. Do not ask for API secrets in chat or include them in an application.

For a permitted location, the token needs the relevant scopes: `workflows.readonly` to inspect, `workflows.write` to create or update, `workflows.publish` to change publication status, `workflows.delete` to delete, and `workflows.logs` for execution logs. Logs may contain personal data. API approval and token scopes do not override the MakeBox server's own write gate; registered workflow creation, editing, publication and deletion require the relevant provider enrollment, scopes and user permissions. Check current access, require user authorization and read back changes. For unavailable writes, prepare a draft of triggers, conditions and actions without claiming it was created. Review live automation changes with the user and verify provider status and readback.

In this Claude directory profile, workflow creation, editing, publication, deletion and enrollment are not exposed, even when the location has beta approval. Restrict work to available read operations and describe a proposed workflow without claiming it was created.
