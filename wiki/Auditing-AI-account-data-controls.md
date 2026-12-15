# Auditing data controls before using an AI account for business

An employee can use the same conversational AI application through a personal account or an organization-managed workspace. Those accounts may operate under different agreements and settings. Before approving a service for company documents, determine which account employees will use and what the provider can do with the submitted information.

A privacy setting that limits model training answers only one question about the handling of business data. Retention, access by administrators, external integrations, deletion and contractual restrictions require separate checks. OpenAI's documentation distinguishes these controls for personal and managed accounts (OpenAI, n.d.).

| Quick facts | Details |
| --- | --- |
| Audience | Business owners and account administrators |
| Difficulty | Beginner |
| Prerequisites | Access to the intended AI account and current provider documentation |
| Cost | No additional purchase for the audit; workspace features depend on subscription |
| Last source check | December 15, 2026 |

## Questions to resolve before approval

| Control | Question to ask | Evidence to retain |
| --- | --- | --- |
| Model improvement | Can submitted content be used for training? | Provider policy and applicable setting |
| Retention | How long can conversations and uploads remain stored? | Retention terms and account configuration |
| Access | Which employees, administrators or outside parties can access the data? | Workspace permissions and provider terms |
| Integrations | Can the tool send information to other services? | Connected applications and permissions |
| Deletion | What can be deleted, and what exceptions apply? | Deletion documentation and request process |

Keep these findings in a spreadsheet with the service name, account type, owner, evidence URL, review date and approval status. A blank cell should mean the answer is unknown. Do not interpret a blank as permission.

## Checking a ChatGPT account

OpenAI documents the following procedure for signed-in web accounts as of the source-check date. The menu may differ in managed workspaces; use the provider's help page if the setting is unavailable (OpenAI, n.d.).

1. Open ChatGPT and confirm that the selected workspace is the one intended for business use.
2. Open the profile menu, select Settings, then select Data controls.
3. Locate the option named Improve the model for everyone. If your company requires opting out and the setting is available, turn it off.
4. Reopen the settings and confirm the chosen value. Document the account type and date without capturing account identifiers or confidential information in a shared screenshot.
5. Check retention and deletion requirements independently. Disabling model improvement does not remove existing conversations.
6. For managed workspaces, ask the administrator to confirm the applicable organization-level policy. Record any unanswered questions before allowing business data.

OpenAI says that content from Business, Enterprise and Edu workspaces is excluded from model training by default. Temporary chats have separate handling rules, including possible retention for safety purposes. Neither statement establishes permission to upload a particular customer's information.

## Applying the procedure to other assistants

For Claude, Gemini or another service, open the provider's official privacy documentation and locate the material applicable to the exact account and plan. Compare the terms against the five controls in the table; do not assume similarly named switches have the same effect. If a third-party connector is involved, determine what information that connector receives and which policy governs its handling.

An illustrative bookkeeping firm might approve a managed workspace for public procedure manuals while withholding client tax records until it has confirmed suitable contractual protections. The firm can conduct the initial audit with synthetic documents, then have its designated administrator review the recorded evidence. The important result is a documented decision on permitted data, not a successful conversation with the assistant.

## See also

- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)
- [Designing human approval gates for routine AI workflows](Approval-gates-for-AI-workflows.md)

## References

OpenAI. (n.d.). *Data controls in ChatGPT*. Retrieved December 15, 2026, from https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt
