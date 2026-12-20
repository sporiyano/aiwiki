# Designing human approval gates for routine AI workflows

An approval gate is a control that stops a workflow until an authorized person approves a specific action. A small business might use one before sending a customer message, changing a price or updating an account. The person reviewing the proposal needs to know what will happen, which records support the action and what can be done if the result is wrong.

An AI assistant can prepare material for a reviewer while the business keeps control of its accounts and records. The practical design depends on where the assistant runs. A chat window used to draft text has a different set of permissions from an application connected to an email service. In the second situation, an approval procedure must account for the connection itself, including whether it can send a message without another person opening the draft.

| Quick facts | Details |
|---|---|
| Category | Automation |
| Audience | Small business owners and staff |
| Difficulty | Beginner |
| Cost | Depends on the business applications already in use |
| Last reviewed | 2026-12-15 |

## Define the boundary

Start by describing a task in terms of the records it reads and the changes it can make. A stock notification process might read a product availability report and prepare a message for someone who requested a notification. The business should identify the source of the recipient address and the source of the product count. An assistant should receive only the information authorized for the selected service.

A gate is the point where a person makes a decision about a proposed action. The proposal needs enough detail to identify its destination and effects. For an email, that means the recipient, subject, body and attachments. For a record update, it means the record identifier, existing value, proposed value and reason for the change. A vague message asking whether the assistant may continue leaves the reviewer without the information needed to decide.

| Stage | Input | Output |
|---|---|---|
| Intake | Approved records | A limited working copy |
| Draft | Working copy and instructions | Proposed action |
| Review | Proposal and supporting records | Decision or correction |
| Execution | Approved proposal | Result from the business application |
| Reconciliation | Result and destination record | Confirmed outcome or investigation |

The National Institute of Standards and Technology describes risk management practices for generative AI, including evaluating outputs and establishing organizational procedures (Autio et al., 2024). A business can apply that approach by identifying failures that matter in its own operations. A misspelled greeting may be easy to correct. Sending a customer another person's invoice requires a different response because information has already reached the wrong recipient.

## Assign authority

Write down who can approve each action. A shop supervisor may approve an ordinary notification while only the owner can authorize a refund above a defined amount. The business should set its own limits using existing financial and service policies. If the proposed action exceeds a reviewer's authority, the workflow should route it to an appropriate person and retain the pending state.

An approval should refer to a particular version of the proposal. Imagine that a reviewer approves a message to a customer about a replacement part. If the assistant subsequently changes the delivery address, the earlier decision no longer covers the proposed message. The application should show the changed material and obtain a fresh decision. A timestamp alone cannot establish which text the reviewer saw.

Keep the reviewer identity in the business system where practical. Shared accounts make it difficult to determine who authorized an action. A small team can use named accounts and a simple record of decisions. The record should identify the proposal, reviewer, decision and time. Include a reason for rejection when it helps staff correct the underlying problem.

## Set up a manual process

A manual process provides a useful starting point when the business has no integration that can enforce approval. Use an approved AI account to prepare a draft from sanitized information. Keep the business application that performs the final action separate from the drafting session. The reviewer checks the source and enters the approved material in the destination application.

1. Choose one task and name its owner. Record the source system, destination and expected result.
2. Make a sample working copy with fictional or appropriately authorized information. Remove fields that the task does not need.
3. Write instructions that specify the output and require missing information to be flagged.
4. Ask the reviewer to compare the draft with the source records and the relevant policy.
5. Have the authorized person perform the action in the destination application.
6. Confirm the result and record any difference between the approved proposal and the actual action.

A useful drafting instruction might say that the assistant should prepare a notification using the supplied product description and availability status. It should leave the status unresolved if the inventory record has no current count. The reviewer should check that the message contains no delivery promise unless the shipping system confirms it.

The drafting instruction helps shape the output. It does not establish an access boundary. If the assistant has credentials for the mail service, it may be able to act through that service. Review the actual permissions and remove unnecessary connections before relying on a manual procedure.

## Review the proposed action

A reviewer should compare the proposal against independent records. For a notification, open the customer request and check the recipient against the address in the approved account record. Then check the inventory report and its timestamp. A correct count from yesterday may be unsuitable for a message that promises availability today.

Review the substance of the message as well as its wording. An assistant may turn a tentative statement into a promise because the requested tone sounds confident. If a supplier has provided an estimated delivery date, the message should retain the uncertainty. If the business has no estimate, the draft should say that staff will provide an update when one is available.

When a reviewer finds an error, return the proposal for correction or make the correction in the business application. The procedure should specify whether a corrected draft needs another review. For actions involving payment, personal information or contractual commitments, a change to a consequential field should trigger a new decision under the business policy.

## Handle exceptions

An exception is a situation that falls outside the ordinary procedure. Examples include an unavailable source record, a request to change the recipient and a message that offers an unapproved discount. Define what staff should do with each exception. A missing record can be returned to the person responsible for inventory. A discount request can be sent to the person with pricing authority.

Avoid treating silence as approval. A reviewer may be absent, the notification may have failed or the proposal may be waiting in an unfamiliar queue. Give pending items a visible status and an owner. If the task expires, close the proposal or return it for a fresh check of the underlying facts.

A separate exception occurs when the destination application does not clearly report success. An email service may time out after accepting a message. Before sending again, inspect the sent folder or other reliable delivery record. Repeating an action without checking can create duplicate messages or duplicate changes.

## Connect applications carefully

Some business platforms offer approval steps in their workflow settings. Before enabling a connection, inspect the permissions it requests and determine which identity it uses. A connector that can read and send email has greater authority than one that can only create drafts. If the platform cannot separate those permissions, keep sending in the existing mail application until a suitable control is available.

Test the approval mechanism using a nonproduction account or clearly designated test records. Submit a harmless proposal and leave it unapproved. Check that the destination remains unchanged. Then approve the proposal and confirm that the resulting action matches the reviewed version. Repeat the test after changing the workflow configuration or the service account.

A further test changes the proposal after approval. The expected result is a blocked action or a new review request. Test whether an ordinary staff account can bypass the gate by calling another available action. If the platform offers several routes to the same destination, check the permissions on each route before expanding the workflow.

## Prevent an approved action from changing before execution

An approval must refer to the exact operation the person reviewed. If a draft email is approved for one customer and the recipient changes afterward, the earlier decision no longer covers the action. The same applies when a proposed refund amount, attachment, account, or destination changes. The application should retain a protected record of the approved proposal and compare those material fields with the operation immediately before execution.

Ask the vendor whether approvals expire and whether a prior decision can be reused. An open-ended “approve similar actions” setting may let one decision authorize work the reviewer never saw. For a modest customer-notification workflow, a single-use approval and a clear timeout are easier to audit. A failed or uncertain send should be reconciled against the actual destination before the system attempts another send.

A useful test begins with a fictional message addressed to a test mailbox. Approve that version, then change its recipient or content before release. Confirm that the send is blocked or requires a new approval. Next, submit the same approved request twice and check that the system does not execute the side effect twice. Keep the observed results and ask the supplier to correct any bypass before the workflow accesses real customer accounts.

## A shop notification example

Consider a fictional repair shop that sends collection notices when a device is ready. The repair system contains a job number, customer contact details and a status field. The shop has decided that a technician must mark the repair complete before a notice can be prepared. A front desk employee checks the collection instructions and sends the message.

A working record might show job R104, status ready for collection and a collection window ending at five in the afternoon. The drafting assistant receives the status and collection window. The front desk employee retrieves the customer address from the repair system when preparing the final message. This arrangement reduces the amount of customer information supplied to the drafting service.

Suppose the assistant adds a statement that the repair is covered by a new warranty. The source record contains no warranty terms. The employee removes the statement and checks the shop's approved warranty policy if a warranty explanation is needed. The approved notice identifies the job and collection arrangements without making an unsupported commitment.

The employee then marks the notice as sent in the repair system. If the message fails, the employee records the error and checks the address through the shop's established contact procedure. A corrected address requires the same identity checks the shop normally uses before changing customer contact information.

## Measure the process

A useful measurement starts with a defined unit. The shop can count notices prepared, notices approved without changes and notices returned for correction. It can also record the time from a ready status to a confirmed notice. These measurements answer different questions. A short interval does not establish that notices were accurate.

For a small trial, compare a set of manually drafted notices with a similar set prepared using AI assistance. Record the time spent preparing and reviewing each notice. Include the time spent correcting mistakes and resolving delivery problems. A faster first draft may offer little benefit if the review takes substantially longer.

Keep a record of the reasons proposals were rejected. If many drafts contain invented collection hours, the workflow may need a reliable source for hours or a rule that excludes them. If reviewers often find stale status information, refresh the repair record immediately before preparing the notice. Use the observed problem to decide which control to change.

## Protect records and review access

Approval records may contain customer information. Store them in an approved location with access limited to the people who need to review or investigate the action. A record can often refer to a protected transaction identifier instead of duplicating the entire customer message. Follow the business retention policy and check any legal obligations with qualified advisers.

Review access when staff change roles. An employee who no longer approves refunds should lose that permission in the application. Removing the person from a written procedure leaves the technical access unchanged. Check connected service accounts as well, because their permissions may persist after an individual employee leaves.

The NIST profile discusses risks associated with information privacy and the reliability of generated content (Autio et al., 2024). The appropriate safeguards depend on the information and the consequences of disclosure. Obtain authorization before sending confidential material to an AI service and review the service's applicable data controls.

## Test the controls before expanding

Prepare a small set of test cases covering ordinary work and predictable failures. Include a missing recipient, a stale source record, an unsupported claim and a rejected proposal. Record the expected outcome before running each case. This makes it possible to identify a workflow that appears successful while bypassing a required review.

Ask a second authorized employee to work through the procedure using the written instructions. Observe where the employee needs information that the instructions do not identify. Update the procedure with the source location or responsible role. If a test reveals that an unapproved action can reach the destination, disable that action until the control has been corrected.

Repeat the tests after a change to the AI service, business application or permission settings. Keep the results with the workflow record. A successful test provides evidence about the configuration tested on that date. It does not establish that every future configuration will behave the same way.

## Review changes to business records

A record update can affect several later processes. Consider a distributor that uses an assistant to prepare changes to a supplier contact list. The proposed change contains the supplier identifier, old contact address and new address. The reviewer opens the supplier record and checks that the identifier refers to the intended company. A matching company name alone is insufficient when the business maintains separate records for regional offices.

The reviewer should verify a new address through an established contact channel when the change could affect invoices or payments. An email requesting a change may itself be fraudulent. The distributor can call a known number from its existing records and document the verification. The assistant should have no permission to change payment instructions as part of a contact cleanup task.

If two employees can edit the record, the value may change while a proposal is waiting. Compare the current value with the value shown at review. When they differ, stop the update and inspect the intervening change. Otherwise, the approved proposal could overwrite a correction that another employee has already made. A business application may support this check through a record version. Where it does not, a reviewer can reopen the record immediately before applying the change.

## Design a review queue

A queue helps staff see which proposals need attention. Give each item a short identifier, a creation time, a responsible role and a link to the supporting records. Display the current status beside the item. A proposal that has been rejected should remain distinguishable from one that has never been reviewed.

Group routine items by the authority needed to approve them. A front desk employee can review collection notices, while a supervisor handles exceptions involving disputed repairs. Avoid assigning every item to the most senior person. When a queue grows, check whether staff have enough time and information to make decisions before changing approval limits.

A queue should also show when the underlying information was collected. A stock notice prepared on Monday may be misleading on Wednesday after another customer purchases the last item. Set a business rule for refreshing information that changes quickly. The rule can require a new inventory check at the point of approval.

## Prepare reviewers

Give reviewers a short checklist based on the actual failure modes of the task. For a collection notice, the checklist might ask whether the job is complete, whether the recipient matches the job record and whether the collection location is correct. Each question should lead to a record that the reviewer can inspect. A checklist item about accuracy without a source location leaves too much room for assumption.

Use practice cases that include a plausible error. A draft may contain the right customer name and the wrong job number. Ask the reviewer to identify the discrepancy and describe the action required. If staff consistently miss the error, improve the presentation of the source and proposed value before expanding the workflow.

Reviewers also need a way to report uncertainty. An employee who cannot determine whether a repair is complete should be able to send the item back to the technician. The system should retain the reason for the return. A supervisor can use these records to find missing status definitions or confusing handoffs.

## Plan for service interruptions

An approval procedure should account for the absence of the AI service. Keep a manual route for essential work, using the same business records and authorization rules. A shop can prepare collection notices from a saved template when its drafting service is unavailable. Staff should check the current repair status before using the template.

If a business application becomes unavailable after approval, keep the proposal pending until staff can establish whether the action occurred. An operator can check the destination record after service returns. Where the result remains uncertain, refer the item to the system owner. A second attempt may cause a duplicate charge, message or record entry.

Document who can suspend an integration when it behaves unexpectedly. That person needs access to the relevant administrative controls and a way to notify affected staff. Record the time of suspension and the last confirmed action. Before restarting, reconcile pending proposals against the destination and test the corrected configuration with a harmless example.

## Review the economics of control

Measure the effort required for review alongside the effort saved in preparation. Suppose a fictional team spends eight minutes drafting a notice manually and five minutes reviewing and correcting an assisted draft. If preparation takes two minutes, the apparent saving is one minute per notice before maintenance and exception handling. The team should also record time spent preparing source information.

A different task may have a longer review period because the consequences of error are greater. A draft supplier agreement can contain subtle changes to payment terms. Reviewing such a draft may require a qualified person and access to the original agreement. The business should decide whether assistance is worthwhile after accounting for that review.

Keep a record of errors that reached the destination and errors caught before execution. A high approval rate can reflect good drafts or superficial review. Examine a sample of approved items against their sources and compare the findings with rejection reasons. If the sample reveals repeated mistakes, revise the procedure and check subsequent work.

## Maintain the approval record

A useful record connects the approved proposal to the resulting action. For a message, the destination system may provide a message identifier. For a record update, the business application may provide a change history. Store the identifier with the decision so an authorized investigator can reconstruct what happened without copying unnecessary personal information into a separate log.

Set a retention period with the people responsible for records management. Different records may have different obligations. A routine draft that was never sent may not need the same retention as a financial approval. Document the applicable policy and restrict access to people who need the records for review or investigation.

When the workflow changes, retain the previous procedure and the date the new one became effective. A reviewer investigating an older action needs to know which authority limits applied at the time. Review the control again when a new service account, destination or category of information is introduced. The change may alter who can see data or what actions the integration can perform.

## Separate preparation from authorization

A business that assigns several roles to one person should still distinguish the decisions. An owner may prepare and approve a routine notice personally. A disputed payment may require another person to check the evidence under the owner's financial controls. Record the applicable rule in the procedure so a substitute employee knows when to refer the item.

Consider a batch of notices prepared together. A reviewer needs to see which individual records will receive a message. If one record has an unresolved address, remove it from the batch and retain it for investigation. Confirm that the final list matches the list approved for sending. Adding a recipient after approval changes the action even when the message body stays the same.

When reviewing a batch, use a sample only for quality measurement where appropriate. The business should define which fields require verification for every recipient. A sample cannot establish that each address belongs to the correct customer. Where the application can validate identifiers against a trusted source, test that validation using mismatched records and document its limits.

## See also

- [Choosing a first AI project](Choose-your-first-AI-business-pilot.md)
- [Deciding what information to share](Deciding-what-business-data-to-share-with-AI.md)

## References

Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1
