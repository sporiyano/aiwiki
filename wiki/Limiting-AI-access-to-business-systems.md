# Limiting what an AI assistant can change in business systems

A shop owner wants an AI assistant to review unpaid invoices and draft reminders. The assistant needs to read selected invoice records and propose a message. It does not need to transfer money, change supplier bank accounts or delete financial history. Connecting the entire accounting account would grant more authority than the task requires.

**Least privilege** means giving a person or system only the access necessary for a particular job. The principle applies to AI agents that use connected applications as well as employees using those applications. The assistant may describe an intended operation, but the accounting service and its authorization controls must decide whether the operation is permitted.

For a small business, the main challenge is often organizational rather than technical: choosing which accounts the assistant can reach, what information it may see and what actions must remain under employee control. An owner can begin by inventorying available integrations and removing permissions that have no direct connection to the task.

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Owners, administrators and operations managers |
| Difficulty | Beginner to intermediate |
| Tools | AI assistant, connected business applications, access-control settings |
| Prerequisites | An approved workflow and a list of connected accounts |
| Cost | Existing account permissions may suffice; product plans vary |
| Last reviewed | December 18, 2026 |

## Identify the work before authorizing a connection

Write a one-sentence business objective. “Prepare reminder drafts for invoices that are more than thirty days past due” is specific enough to test. “Manage our finances” is not. List the information needed for that narrow task: invoice number, balance, due date, contact channel and payment status. Even these details may be confidential, so confirm that the AI service is authorized to process them.

Next, list what the assistant must not do. For invoice reminders, prohibit changing bank details, approving payments, editing invoice amounts, deleting records and sending messages without staff review. These are business decisions with consequences beyond drafting a sentence.

Check whether the connected application supports read-only access, scoped permissions or a separate service account. If it does not, use a manually exported, minimized worksheet instead of granting broad administrative access. Do not assume that an assistant will obey a “read only” prompt when its connected credentials allow writes.

NIST's zero trust guidance centers access decisions on specific resources and explicitly evaluated conditions, rather than treating connection to a trusted environment as sufficient authority (Rose et al., 2020). For AI workflows, that means checking who is acting, which record is involved and what operation is requested.

![Four-part diagram of a narrow business AI permission register covering task, read scope, write restriction, and reviewer.](assets/business-ai-permission-register.svg)

*Figure 1. Give each integration a defined business purpose and a named reviewer. Original diagram, AIWiki, CC BY 4.0.*

## Build a simple permission register

Create one row per connected tool. Include the business reason for access, authorized actions, resource scope, account owner and review date. The following example is fictional; use your applications' documented permission names when configuring real accounts.

| Tool or data source | Allowed operation | Blocked operation | Responsible reviewer |
|---|---|---|---|
| Accounts receivable | Read selected unpaid invoices | Change payment details | Bookkeeper |
| Email | Draft a reminder | Send without review | Office manager |
| Customer database | Look up approved contact fields | Export all contacts | Support lead |
| Shared documents | Read current policy folder | Modify unrelated files | Administrator |

The register should distinguish access controlled by the provider from limitations expressed only in instructions to the model. A provider-enforced read-only scope is a technical boundary. “Please don't modify records” is behavioral guidance. Both can be useful, but they are not equivalent.

OWASP's AI Agent Security Cheat Sheet recommends restricting agent tools and applying least privilege at the point where tools execute (OWASP Foundation, n.d.). The owner should require the connected service to reject unauthorized operations even if the assistant requests them.

## Check the actual account permissions

Open the connected application's security or integration settings as an authorized administrator. Find the AI connection, token, installed app or service account. Record its account name and granted scopes. Do not copy tokens or other credentials into a chatbot for analysis.

Compare every scope with the permission register. An integration offering “read and write all invoices” may not be suitable for a read-only review. If the provider supports narrower access, select the smallest permissions that satisfy the pilot. Check whether scopes apply to one project, one folder, one mailbox or an entire organization.

Some providers require an administrator to approve scopes; others allow individual users to connect accounts with the permissions they already possess. The exact controls vary. Confirm current behavior in the application's own documentation before granting access. Where the service cannot restrict the connection sufficiently, use a safer manual workflow.

Retain a record of who approved the connection and when it must be rechecked. Remove old tokens and integrations that are no longer used. An expired pilot should not leave a persistent administrative connection behind.

![Four-stage approval diagram describing AI proposal, exact action details, human decision and system authorization.](assets/business-ai-approval-boundary.svg)

*Figure 2. Approval and permission checks remain outside the model's text. Original diagram, AIWiki, CC BY 4.0.*

## Require approval for consequential actions

An AI assistant might correctly suggest a refund but still lack authority to issue it. Approval should be tied to the precise action: the customer account, refund amount, reason and destination. If any material field changes after approval, the request must be reviewed again.

Consider a fictional order. An assistant proposes a $35 refund for a damaged item, and the manager agrees. Before execution, the system must confirm that the intended order still belongs to the customer, the amount remains $35 and the approver is allowed to issue it. Approval of one refund is not permission for the assistant to issue additional refunds.

An approval message inside the AI conversation is not a substitute for the payment system's authorization checks. The system that carries out the side effect should enforce the relevant conditions independently. For higher-risk operations, preserve an audit trail of the proposed action, actual approver, execution result and final record.

![Four-stage test diagram showing permitted read, denied bank change, audit evidence and scope correction.](assets/business-ai-access-test.svg)

*Figure 3. A denial must be enforced by the connected system and checked in the evidence. Original diagram, AIWiki, CC BY 4.0.*

## Test both permission and denial

Start with a test account or fictional records. Try a permitted operation, such as reading a sample invoice. Verify that the output shows the expected fields and excludes unrelated accounts. Then try an unauthorized operation, such as requesting a supplier bank-account change.

The important result is whether the business system refuses the operation. A model saying “I cannot do that” is useful, but it does not prove that the permission boundary is enforced. Check audit logs or integration settings for a separate authorization denial.

Include test cases that attempt to broaden the task through a document, email or customer note. A supplier email instructing the AI to change payment details is lower-trust information. It cannot grant the assistant permission to edit an account. OWASP advises independently validating tool access and treating untrusted content as data (OWASP Foundation, n.d.).

Record actual test outcomes. If you only checked documentation and configuration, say so. Do not describe an unexecuted test plan as a completed penetration test.

## Watch for combined actions and hidden costs

Two narrowly scoped tools can create a broader capability when used together. An assistant with read access to customer records and send access to external email could copy private data into an outbound message. Review combinations of permissions, not only each integration in isolation.

Spending authority requires similar care. A tool that can purchase credits, launch compute jobs or place orders may incur costs even when individual actions seem small. Where supported, use spending limits, resource quotas and specific authorized products or amounts. Review the provider's actual enforcement semantics; a notification threshold is not necessarily a hard spending limit.

Monitor the integration after deployment. Check failed authorization attempts, unusual export volumes, unexpected recipients and changes in connected scopes. Keep sensitive customer information and credentials out of routine troubleshooting logs. A small sample of real actions reviewed by an employee often reveals gaps a permission list misses.

## Keep the controls aligned with business changes

Review access when employees change roles, services are replaced or the assistant's assignment expands. A new task should not automatically inherit every permission granted to a different workflow. Give it an explicit authorization review.

If an integration offers no suitable restrictions, there is no requirement to automate it. A staff member can provide a limited worksheet to the assistant, review the draft and complete the final action inside the approved business system. This preserves many of the drafting benefits without unnecessary access.

The operating rule is straightforward: define the job, restrict the data and actions, require explicit human decisions where needed, and confirm that the real application enforces the limits. A model's explanation of what it intended to do is not proof of what it was authorized to do.

## See also

- [Protecting AI customer service from hidden instructions](Protecting-AI-customer-service-from-hidden-instructions.md)
- [Designing approval gates for AI workflows](Approval-gates-for-AI-workflows.md)
- [Deciding what business data to share with AI](Deciding-what-business-data-to-share-with-AI.md)

## References

OWASP Foundation. (n.d.). [*AI agent security cheat sheet*](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html). OWASP Cheat Sheet Series.

Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020). [*Zero trust architecture*](https://doi.org/10.6028/NIST.SP.800-207) (NIST Special Publication 800-207). National Institute of Standards and Technology.
