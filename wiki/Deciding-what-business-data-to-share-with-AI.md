# Deciding what business information can enter an AI service

A business needs to decide which information staff may submit to an AI service before employees begin using it for real work. A customer email can contain an address, an order history and a description of a personal problem. A drafting task may need only the approved return policy and a general description of the issue.

The decision depends on the information, the service and the intended use. A business can permit public product descriptions while restricting confidential contracts. It can also approve a particular service account for a defined purpose and prohibit the same information in personal accounts. Record the decision so staff can apply it consistently.

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Owners and staff responsible for business information |
| Difficulty | Beginner |
| Tools | Data inventory, service documentation and approved account settings |
| Last reviewed | 2026-12-15 |

## Identify the information

An information inventory describes the records the business uses and who is responsible for them. Begin with a task such as preparing a response to a customer question. Identify the source system, the fields involved and the person who can authorize their use. Record the purpose for which the information was collected.

Public information can include an approved website description. Internal information can include staff procedures that are not published. Confidential information can include customer records, contract terms and unreleased prices. The business should define its own categories and apply any applicable legal or contractual requirements with qualified advice.

A document may contain several categories. A public brochure can have an internal comment attached to a working copy. A spreadsheet can contain hidden columns with contact details. Inspect the actual file that will be shared, including comments and metadata, before assigning a classification.

| Example | Information needed for a task | Review action |
|---|---|---|
| Published product description | Public specifications | Confirm the public version |
| Customer complaint | General issue and approved policy | Remove unnecessary identifiers and obtain approval |
| Payroll report | Usually unnecessary for drafting | Keep within approved payroll procedures |
| Supplier contract | Relevant clause and effective date | Obtain authorization from the contract owner |

## Identify the service and account

A service may offer personal and business accounts with different terms and controls. Record the account type, administrator and intended task. Review the applicable documentation for training use, retention, access and connected applications. A setting that limits model training does not by itself establish how long a service retains information.

OpenAI documents data controls for ChatGPT and separate privacy information for its business products (OpenAI, n.d.-a, n.d.-b). Check the documentation for the account actually used. Interface labels and available settings can change. Record the date of the check and the person responsible for reviewing changes.

Ask who can access submitted material through the service, including administrators and connected applications. Determine whether the service permits sharing links and whether staff can upload files. Review whether the business can remove information and what exceptions apply to deletion. Escalate unanswered questions to the service owner before approving sensitive use.

The NIST generative AI profile identifies information privacy as a risk to manage across the system lifecycle (Autio et al., 2024). The business can use a documented review to connect that risk to its own information and operations. A general vendor assurance is insufficient to establish the suitability of every account and task.

## Prepare a limited working copy

Identify the minimum fields needed for the task. A customer service draft may need the product type, the general problem and the applicable policy. It may have no need for the customer's name, telephone number or delivery address. Staff can add an approved greeting in the business application after review.

1. Open the original record in the authorized business system.
2. Select the fields needed for the defined task.
3. Remove unnecessary identifiers, credentials and unrelated notes.
4. Inspect the working copy for identifying details in free text.
5. Confirm the service and account are approved for the remaining information.
6. Obtain any required authorization and record the decision.

Removing names does not guarantee anonymity. A description of an unusual event can identify a person when combined with public information. If a case is distinctive, consider a fictional example for developing the procedure. Use actual information only when the business has established an appropriate basis and safeguards.

Avoid copying a full document to ask a question about one paragraph. Extract the relevant passage through an approved process and check whether it includes confidential information. Keep the original in the controlled location so an authorized reviewer can verify the passage.

## Work through a service request

A fictional retailer receives an email describing a defective lamp. The email includes a home address and a photograph of a shipping label. The support employee wants help drafting a response based on the retailer's approved replacement policy.

The employee first checks whether the service is approved for customer information. If the approval covers only public material, the employee should not upload the email or photograph. The employee can instead prepare a general scenario describing a defective lamp and use the public policy if permitted.

Suppose the policy requires a proof of purchase before a replacement decision. A draft can explain the required evidence and the approved contact route. It should not assert that a replacement has been approved. The employee checks the order in the support system and sends the final response through the established channel.

If the case involves a safety concern, follow the retailer's escalation procedure. A general drafting prompt cannot establish the cause of a product defect. Avoid sharing images containing personal details unless the service and use have been authorized.

## Record an approval decision

A useful approval record names the information category, service, account, task and responsible owner. Include the date, conditions and review date. Identify restrictions on uploading files or connecting other applications. Record who can suspend the use if the conditions change.

A decision may approve a narrow set of fields while holding other material for review. For example, an owner may approve public product descriptions and require separate authorization for supplier prices. Staff need a clear way to ask about a field that is not covered by the existing decision.

Store the decision where employees can find it during normal work. A short internal policy can link to the approved service register. Keep sensitive assessment details in the restricted location designated by the business.

## Handle connected applications

An assistant connected to a document system may be able to retrieve material beyond the file a staff member intended to use. Review the connection permissions with the system owner. Restrict access to the smallest appropriate set of records and test the actual configuration using designated test data.

A shared account can complicate accountability. Determine whether individual users have named accounts and whether access follows their existing permissions. Check what happens when a staff member changes roles. Remove access through the relevant administrative process.

A prompt asking an assistant to ignore confidential files cannot enforce access restrictions. If the connection grants broad access, the service may retrieve data outside the intended task. Keep the connection disabled until the business can establish an appropriate control.

## Respond to accidental sharing

If someone submits information outside the approved scope, follow the business incident procedure. Record the service, account, time and type of information involved. Avoid copying the sensitive content into a general incident channel. Notify the responsible security or privacy contact through the approved route.

The incident owner can assess available actions such as removing shared links, requesting deletion or reviewing connected access. The options depend on the service and circumstances. Preserve necessary evidence according to the organization's procedures and applicable obligations.

Do not assume that deleting a conversation immediately removes every retained copy. Consult the relevant service documentation and obtain qualified advice about notification duties when appropriate. Record the decisions and corrective actions.

## Train staff with examples

Use fictional examples that resemble ordinary work. Ask staff to identify which fields are needed for a product description, a meeting summary and a customer reply. Discuss cases where free text reveals information outside the intended category.

A useful exercise presents a workbook with a public product sheet and a hidden customer sheet. Staff should inspect the workbook and prepare an approved extract before sharing. The exercise can reveal whether the business has a reliable method for removing hidden information.

Provide a contact for uncertain cases. Staff should be able to pause a task and receive a decision without sending the private material to an unapproved service. Record recurring questions and update the policy with examples.

## Review the decision over time

Review approvals when the service terms, account type or business purpose changes. A new integration can change who has access to records. A previously approved public drafting task may require a different assessment if staff begin supplying customer histories.

Check a sample of approved workflows using authorized evidence. Confirm that staff use the intended account and that working copies contain only approved fields. Record discrepancies and assign an owner to correct them.

Retention requirements apply to working copies and approval records. Follow the business's policy for storage and disposal. Keep source records in their designated systems and avoid creating unnecessary duplicates for review.

## Work with a confidential contract

A fictional wholesaler wants to compare renewal clauses in two supplier agreements. The contracts contain prices, contact details and confidentiality provisions. The contract owner should determine whether any part may be shared with the proposed service.

If the owner approves an extract, include the relevant clauses and their effective dates. Remove unrelated commercial terms and personal information. The comparison can identify differences in notice periods for review. A qualified person should interpret the contract and determine the business's obligations.

If authorization is unavailable, perform the comparison within the approved document environment. The business can still use fictional clauses to develop a review checklist. Keep actual contract text within its permitted handling process.

## Distinguish data handling questions

Training use, retention and access are separate questions. Training use concerns whether submitted content may be used to improve a model. Retention concerns how long information is stored under the applicable service arrangements. Access concerns which people and systems can retrieve it. Record the answer to each question with the documentation and account settings that support it.

A business may have contractual requirements for where information is processed. Ask the service owner to check the applicable agreement and any regional arrangements. A setting visible in a personal account may provide little information about a managed business workspace. Document the specific account and service covered by the assessment.

Review sharing features as well. A conversation link can expose material to additional people depending on the product and its settings. Staff should know how to check the audience before sharing. If a draft contains confidential information, keep it in the approved location and use the business's normal access controls.

## Create a field-level decision

A field-level decision records whether a particular piece of information is necessary and permitted. Start with a sample record in the authorized environment. List each field and identify how it contributes to the task. A field that does not contribute can be excluded from the working copy.

Consider a meeting summary. The date and agreed actions may be necessary. Attendees' personal telephone numbers may be unnecessary. A discussion of employee health may require a separate handling procedure. Remove the unrelated passage before preparing an approved extract and consult the responsible owner if the passage affects the task.

For each remaining field, record the category and the authorization basis used by the business. An approval may depend on the service account or on a particular contract. If a field lacks a decision, mark it for review. Avoid treating a blank approval cell as permission.

A spreadsheet can help staff apply the decision consistently. Use columns for field name, purpose, category, approved destination and handling instruction. Keep the worksheet in an approved internal location. A completed row might specify that a product code can be included in a stock briefing using the managed account.

Check the extract after removing fields. Exported files can retain hidden sheets, comments or document properties. Use an approved method to create a clean copy containing only permitted data. Open that copy independently and inspect it before uploading.

## Understand indirect identification

An identifier can be direct, such as a name, or indirect, such as a combination of details that identifies a person. A small business may have only one customer in a particular town with an unusual order. Removing the name while retaining the town, date and exact order can leave the person recognizable.

Suppose a fictional workshop wants to categorize complaints by product type. The analysis may need a category and a general issue description. It may have no need for the precise visit date or the customer's location. Replace the free-text description with an approved category where that preserves the task's usefulness.

Some tasks cannot be performed adequately after removing identifying details. A staff member handling a specific disputed transaction may need the full history. Keep that work in the authorized system unless the business has approved the service for the relevant information. Use a fictional case to practice the procedure.

Assess the combination of fields, including context supplied in earlier messages. Separate extracts can reveal more when joined. A shared project identifier may connect a product complaint with a customer record. Ask the data owner to review the proposed combination when the risk is unclear.

## Review an uploaded document

A document may contain material outside the visible page. Word processing files can include tracked changes and comments. Spreadsheets can include hidden rows and formulas referencing other sheets. A PDF may contain text behind a visual redaction. Follow the business's approved sanitization procedure and verify the resulting file.

For a small extract, copying approved text into a clean document can reduce accidental inclusion of unrelated material. Check that the copied text preserves the meaning and any relevant date or limitation. Have an authorized reviewer compare the extract with the original.

Avoid placing confidential information in a filename. A document named for a customer dispute can disclose information even when the document body is general. Use a neutral working identifier and keep the mapping in the restricted source system.

If a file has already been uploaded accidentally, record the service and time of submission. Follow the incident process for determining what information was exposed and who needs to know. The availability of a deletion control does not establish the outcome of every retention obligation.

## Review a change of purpose

An approval for drafting public descriptions may not cover analysis of customer behavior. The new task can require different fields and create new outputs. Ask the data owner to assess the proposed use before staff reuse the records.

A sales team might want to group customers by purchasing patterns. Even when names are removed, detailed histories can remain sensitive. Determine whether aggregate figures would answer the business question. If the task requires individual records, obtain the appropriate authorization and safeguards.

Check who will receive the output. A summary intended for a restricted team may contain details unsuitable for a public presentation. Review the result for identifiers and sensitive inferences before distributing it. An assistant may repeat a source detail that the user did not expect to appear.

Record changes in purpose alongside the original approval. Include the new data fields, intended audience and proposed retention period. Identify the person responsible for the decision and any conditions placed on the use.

## Review service changes

A service can add a connector or change the way a workspace handles sharing. Review the applicable documentation and the actual administrative settings when a change affects approved work. Record the date and the settings inspected.

For a managed workspace, ask the administrator to confirm the controls that apply to members. A screenshot from a personal account may show different options. Keep evidence in the approved administrative location and remove account identifiers from general training material.

Test the procedure using fictional records after changing a setting. Check the intended sharing behavior and confirm that an ordinary user cannot access material outside the approved scope. Record the configuration tested and any limitations of the test.

If a required control is unavailable, suspend the affected use while the owner evaluates an approved alternative. Staff can continue work in the established business system. Document the decision and communicate the updated scope to affected employees.

## Maintain the decision register

Review the register when staff roles, contracts or services change. Assign an owner to each approval and set a review date appropriate to the information involved. Keep the previous decision available according to the records policy.

A register should make expired approvals visible. An employee preparing a new task needs to know whether the decision still applies. Provide a contact for renewing an approval and a manual route for urgent work.

Sample completed tasks to check that the approved fields and account were used. Investigate discrepancies with the responsible owner. A repeated mistake may indicate that the procedure is difficult to follow or that staff cannot find the current decision.

Update training examples when the procedure changes. Ask staff to explain which fields they would include in a fictional extract and why. Use their responses to identify unclear rules and revise the guidance with the data owner.

## Assess a proposed vendor

Ask the service owner to collect the applicable terms, privacy documentation and security information. Record the product name and account type because the same vendor may offer several services. Identify the business owner who can accept the proposed use and any questions requiring specialist review.

Review what happens when a staff member uploads a file. Determine whether the file becomes available to other workspace members, whether an administrator can access it and which settings govern sharing. Check whether the product offers connected services that can retrieve additional records. Document the permissions requested by each proposed connection.

Ask how the business can remove access when an employee leaves. Review the account management procedure and identify the person responsible for removing the account. For shared workspaces, check whether documents or conversations remain accessible to other members after removal.

Record the vendor's stated retention arrangements and the contractual conditions relevant to the business. If the documentation leaves an important question unanswered, seek clarification through the vendor's established business contact. Keep the proposed use pending until the owner can make an informed decision.

A service assessment should include the limits of the evidence. Public documentation describes product behavior but may not establish the configuration of a particular workspace. Have the administrator confirm the settings applicable to the intended account. Record the date and retain the evidence in the approved location.

## Exercise the policy

Give staff a fictional request to summarize a supplier complaint. The example contains a public product description, a private contact address and a contract reference. Ask the staff member to identify the purpose of the summary and the fields necessary to produce it.

The expected decision may be to use the public description and a general issue category while retaining the contract reference in the restricted source system. The actual decision depends on the business's approved policy. Have the employee locate the relevant approval and identify the owner to contact if it does not cover the task.

Record where staff hesitated. A rule that requires employees to infer whether an account is approved should be clarified with the account name and the responsible administrator. Repeat the exercise after the policy changes and check that staff can locate the current decision.

## See also

- [Auditing AI account data controls](Auditing-AI-account-data-controls.md)
- [Designing approval gates](Approval-gates-for-AI-workflows.md)

## References

Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1

OpenAI. (n.d.-a). *Data controls in ChatGPT*. https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt

OpenAI. (n.d.-b). *Managing data, sharing, and privacy in ChatGPT Business*. https://help.openai.com/en/articles/8798634-managing-data-sharing-and-privacy-in-chatgpt-business
