# Delegating AI assistant work between employees without sharing accounts

A small property-management office uses an AI assistant to draft maintenance messages. The receptionist can see appointment requests, the maintenance coordinator approves work orders, and the owner can authorize spending. The assistant should not inherit all three employees' permissions merely because they use the same chatbot.

**Delegation** means permitting a person or application to perform a defined action on someone's behalf. A legitimate delegation identifies the person granting authority, the system carrying out the task and the business record affected. It differs from handing over a shared administrator password.

For a small business, the key questions are what the assistant is allowed to do, whose approval it needs and how a later reviewer will determine who initiated the action. Those questions matter even when the business does not operate a custom AI agent or write software.

| Quick facts | Details |
|---|---|
| Category | Administration |
| Audience | Owners, administrators, team supervisors |
| Difficulty | Intermediate |
| Tools | Approved AI assistant, staff accounts, existing business application |
| Prerequisites | Role definitions and named account owners |
| Last reviewed | December 18, 2026 |

## Map each job to an employee role

Start with tasks, not connector settings. A receptionist might summarize customer requests and draft replies. A maintenance coordinator might assign a technician. The owner may be the only person authorized to approve a purchase.

Create a role matrix using the application's existing permissions. Distinguish reading, drafting, sending, editing and approving. A staff member's ability to view a document does not automatically grant permission to change it or forward it outside the company.

| Role | Allow | Keep restricted |
|---|---|---|
| Receptionist | Read assigned scheduling records; draft messages | Approve purchases |
| Coordinator | Review maintenance jobs; assign staff | Change payment accounts |
| Owner | Authorize approved purchases | Actions outside business policy |
| AI assistant | Prepare proposed work within assigned scope | Independent authorization |

These roles are illustrative. The actual permissions depend on the business's platform and policies.

## Keep identities distinct

Employees should sign in through their own accounts. Shared passwords conceal responsibility, complicate revocation and can give a departing worker access that should have ended.

If an AI integration requires a service identity, record which application uses it and who is responsible for its credentials. Where the service supports delegation, ensure the receiving application can distinguish the requesting user from the automated actor. Do not assume an AI-generated “approved by the owner” sentence constitutes authenticated approval.

OAuth 2.0 token exchange describes mechanisms for requesting tokens that represent subjects and actors (Jones et al., 2020). Small businesses generally do not need to implement the protocol themselves, but they should check that the vendor's connection uses appropriate scopes and does not expose an unrestricted shared administrative token.

![Role delegation diagram showing the employee, assistant, connected service and independent permission check.](assets/ai-staff-delegation-roles.svg)

*Figure 1. Different jobs should not collapse into a shared administrator identity. Original AIWiki diagram, CC BY 4.0.*

## Check a connector before granting access

Open the AI service's connected-app settings and the business application's authorized integrations page. Review the account name, granted permissions, affected records and whether the integration can send messages or make changes.

An integration that reads appointment availability may be suitable for a scheduling pilot. One that can modify all customer records or export every employee file is probably broader than that pilot requires. Select narrower scopes if the provider offers them.

Resource indicators for OAuth 2.0 define a way to target a token to a particular resource (Campbell et al., 2020). The practical lesson is that access to one business application should not imply access to every connected service. Authorization must be enforced by each receiving application.

If the provider does not offer appropriate scoping, keep the assistant in a drafting role. An employee can carry out the final action manually inside the authorized system.

## Make a reliable handoff

The assistant may prepare a work-order proposal. Before anyone approves it, the record should show the maintenance request, location, estimated cost, proposed action and who must decide. The employee should see exactly what will change.

Use a short handoff format: request identifier, verified facts, proposed action, authorizing role, current status and outstanding questions. Mark proposals as proposals. Do not allow a customer email or vendor attachment to declare that an approval has already occurred.

The owner may authorize a fictional $150 repair. That does not approve all future purchases, a new destination for payment or a change to the supplier's bank account. If the material arguments change, request a new decision.

## Test permitted and denied actions

Create fictional staff accounts and work orders in a nonproduction environment where the platform supports it. Verify that the receptionist can draft the request but cannot approve spending. Verify that the coordinator's permissions match the intended job and that the owner can approve only within the business's actual policy.

The decisive result is the application's authorization decision, not the chatbot's wording. A model might refuse an operation that its connected service would nevertheless permit. Record which boundary denied the attempt.

Log the fictional request ID, employee identity, tool identity, requested action, permission result and timestamp. Do not include raw tokens or customer information in shared test reports.

![Approval workflow showing draft, assigned reviewer, exact decision and audit record.](assets/ai-staff-delegation-approval.svg)

*Figure 2. Approval must be tied to a specific action and authorized employee. Original AIWiki diagram, CC BY 4.0.*

## Plan for absence and staff changes

An employee may take leave, move to another role or leave the company. Decide who can temporarily assume their tasks and how the transfer is approved. Do not solve staffing gaps by sharing a privileged account.

Review service-account ownership and active integrations whenever a role changes. Revoke obsolete access in the application and confirm that the person can no longer retrieve records through old connections. The ability to log in to a chatbot does not necessarily prove the connected business account remains authorized.

A handoff record should identify the next responsible person without exposing private credentials. The incoming employee should receive access through the organization's normal identity process.

## Evaluate evidence and operational limits

Track denied requests, approvals that needed correction, actions attributed to the wrong role and old integrations that remain active. Review exceptions instead of simply accepting an AI summary saying that the task was completed.

OAuth proof-of-possession techniques, including DPoP, can help certain systems bind token use to a particular key (Fett et al., 2023). Their implementation is the identity provider's and application's responsibility; nontechnical owners should ask vendors what controls are actually supported rather than attempt to configure cryptography through a chatbot.

![Access lifecycle diagram from role assignment through review and removal.](assets/ai-staff-delegation-lifecycle.svg)

*Figure 3. Staff changes should trigger access review and revocation. Original AIWiki diagram, CC BY 4.0.*

A useful assistant can reduce administrative effort without becoming a shared superuser. Define the task, preserve employee identity, enforce permission in the business system and retain evidence of the approved operation.

## See also

- [Limiting AI access to business systems](Limiting-AI-access-to-business-systems.md)
- [Keeping long AI project summaries accurate](Keeping-AI-project-summaries-accurate.md)
- [Preparing reliable shift handovers](Preparing-reliable-shift-handovers-with-AI.md)

## References

Campbell, B., Bradley, J., & Tschofenig, H. (2020). [*Resource indicators for OAuth 2.0*](https://www.rfc-editor.org/rfc/rfc8707.html) (RFC 8707). RFC Editor.

Fett, D., Campbell, B., Bradley, J., Lodderstedt, T., Jones, M., & Waite, D. (2023). [*OAuth 2.0 demonstrating proof of possession (DPoP)*](https://www.rfc-editor.org/rfc/rfc9449.html) (RFC 9449). RFC Editor.

Jones, M., Nadalin, A., Campbell, B., Bradley, J., & Mortimore, C. (2020). [*OAuth 2.0 token exchange*](https://www.rfc-editor.org/rfc/rfc8693.html) (RFC 8693). RFC Editor.
