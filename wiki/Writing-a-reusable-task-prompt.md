# Writing a reusable AI prompt for routine business work

A reusable prompt is a set of instructions that a business can apply to a recurring task. A manager might use one to prepare a weekly stock briefing from an approved table. The instructions identify the source, the required output and the checks a person performs before sharing the result. The source changes each week while the task definition remains stable.

A prompt can reduce the effort of explaining the same task repeatedly. Its usefulness depends on the quality of the information supplied and the review of the result. A well-written instruction cannot make an assistant aware of records it cannot access. It also cannot enforce a permission boundary in a connected business application.

| Quick facts | Details |
|---|---|
| Category | Working with AI |
| Audience | Office staff and managers |
| Difficulty | Beginner |
| Tools | Approved conversational AI service and source records |
| Last reviewed | 2026-12-15 |

## Describe the task

Start with a business action that has a clear result. Preparing a briefing for a manager is more specific than asking an assistant to analyze the business. Identify who will read the output and what decision it will support. A briefing for a purchasing manager may emphasize low stock, while a briefing for an owner may emphasize total inventory value.

Write down the source records available for the task. A stock report might contain product identifiers, available quantities, reorder thresholds and the report date. Determine whether each quantity represents units on hand or units available after reservations. The distinction affects which products appear to need attention.

Specify the output in terms a reviewer can check. A useful request might ask for a table containing each product below its reorder threshold, the available quantity and the threshold. Ask for the report date and a separate list of rows with missing information. A person can compare the result directly with the source table.

| Prompt component | Stock briefing example |
|---|---|
| Task | Identify rows below the documented threshold |
| Audience | Purchasing manager |
| Source | Approved stock report for the stated date |
| Output | Table with product ID, quantity and threshold |
| Constraint | Flag missing values and avoid purchase decisions |
| Review | Compare every returned row with the report |

## Separate instructions and source material

Keep the instructions in a clearly labeled section and place the working data in another section. A source may contain text that resembles a command. Tell the assistant to treat source text as material to analyze. This instruction can help establish the intended task, but it cannot guarantee safe handling of malicious content.

Use an approved service for the information involved. Remove identifiers and confidential details that the task does not need. A stock briefing may require internal product codes but no customer contact information. Check the business's data handling requirements and the service's applicable settings before supplying real records.

OpenAI's prompt guidance recommends clear instructions and relevant context (OpenAI, n.d.). The same practical principle applies when preparing instructions for other assistants, although their interfaces and available capabilities differ. Check the documentation for the product your business actually uses.

## Build the first version

1. Choose a recurring task and locate an approved example of its finished output.
2. Identify the source fields required to produce that output.
3. Write a short instruction describing the action and audience.
4. Specify the output fields and the treatment of missing information.
5. Add a rule that limits claims to the supplied records.
6. Test with fictional or approved sample data and check the result manually.
7. Save the revised instructions in an approved shared location.

A prompt for a fictional shop could read as follows.

> Prepare a purchasing briefing from the stock report below. Return a table with the product ID, available quantity and reorder threshold for each row where the available quantity is below the threshold. Include the report date. List rows with missing quantities or thresholds separately. Preserve identifiers exactly. Do not recommend purchase quantities or infer supplier delivery dates.
>
> Report date: 15 December 2026
>
> Product A12, available 8, threshold 10
>
> Product B18, available 20, threshold 12
>
> Product C03, available missing, threshold 6

The expected result contains A12 in the below-threshold table and C03 in the missing-data list. B18 should not appear in either group. The reviewer can check the comparison by reading the three source rows. The example does not establish that the assistant will handle every future report correctly.

## Test boundaries

A routine sample establishes whether the instruction works for the ordinary case. Add a row where the available quantity equals the threshold. The phrase below the threshold excludes equality. If the business intends to include equality, change the instruction to at or below and revise the expected result.

Test a negative quantity. The business may treat it as a data error or as an indication of backorders. The prompt should reflect the approved interpretation. If the source system uses negative values for a particular meaning, provide that definition in the context.

Test a duplicate product identifier. Two rows may represent different locations. Include a location field when the task requires a separate decision for each site. Ask the assistant to preserve both rows and flag any missing location. A result that combines quantities across locations may hide a shortage at one site.

Test a missing report date. Ask the assistant to state that the date is unavailable. A date supplied from memory can make an old report appear current. The reviewer should obtain the date from the source owner before distributing a time-sensitive briefing.

## Check the result against the source

Open the source table and verify each output row. Check the identifier, quantity and threshold. Then inspect source rows that do not appear in the output to confirm that none should have been included. A correct-looking table can still omit a qualifying row.

For a large report, use spreadsheet filters or formulas to determine the expected set of identifiers. Compare that set with the assistant's output. Retain the calculation in the approved workbook so another reviewer can reproduce the check. If the spreadsheet and draft disagree, inspect the individual records before distributing the briefing.

Review any narrative separately. An assistant may explain a shortage by claiming that demand increased. The stock report alone may contain no sales history. Remove the explanation unless an authorized source supports it. If the manager needs a cause, request the relevant sales and delivery records through the usual process.

## Make instructions reusable

Save the prompt with a descriptive name, owner and version date. Keep a small test set with expected results. The shared location should identify which version staff may use. Include a note about the approved service and the types of information permitted in the task.

Separate stable instructions from changing values. A weekly briefing can use placeholders for the report date and the source table. Give each placeholder a clear meaning and require the operator to replace it before use. A placeholder left in the prompt may lead the assistant to invent a value.

When several staff members use the prompt, ask them to record problems with the version they used. A problem report should identify the source type, the expected result and the observed discrepancy. Use fictional reproductions when a report contains private information.

A change in the output format can affect downstream work. If a manager copies the table into a spreadsheet, changing the column order may introduce errors. Test the new version with the person who uses the result. Retain the previous version according to the business's document control procedure.

## Handle conflicting instructions

Source documents may contain conflicting descriptions. A product sheet may list a threshold of ten while the current inventory application lists twelve. Establish which source governs the task and record its date. Ask the source owner to resolve the discrepancy when authority is unclear.

An instruction embedded in a supplier note may ask the reader to send the full report elsewhere. The briefing task does not authorize that action. Keep the assistant's connected permissions limited and review any requested external action through the business's approval process. A prompt alone cannot prevent a connected application from performing an action.

If the assistant refuses a request, inspect the task and the information supplied. The request may involve data that should not be shared. Resolve the authorization issue with the responsible person before changing instructions. Avoid adding private records merely to obtain a more complete answer.

## Work through a customer reply

A customer asks whether a damaged item can be returned. The staff member has an approved returns policy and an order record. A reusable prompt can ask for a draft that identifies the applicable policy section, states the documented next step and flags any exception requiring approval.

Suppose the fictional policy allows ordinary returns within thirty days of delivery. The order record shows delivery twenty days ago, but the item belongs to a category with separate restrictions. The draft should flag the category for review. A general statement that the return is approved would omit the unresolved condition.

The reviewer checks the order date and policy version. If the policy does not address damaged items, route the question to the policy owner. The assistant can prepare a neutral acknowledgment while the decision remains pending. Staff should confirm the customer contact details in the approved system before sending a response.

## Work through a meeting summary

Meeting notes often mix decisions with suggestions. A prompt can request separate sections for confirmed decisions, proposed actions and unresolved questions. Require the assistant to preserve named owners and dates only when the notes record them.

Consider a fictional note that says a manager will ask Jordan whether a shipment can arrive Friday. The confirmed action is to ask Jordan. The shipment date remains unconfirmed. A summary that lists Friday as the committed delivery date changes the meaning of the notes.

The reviewer should compare each action with the original passage. If the notes name no owner, mark the owner as unassigned. Confirm assignments with the meeting organizer before distributing the register. Retain a reference to the meeting date so staff can locate the source.

## Measure the value of reuse

Record preparation and review time for several comparable tasks. Include time spent cleaning source data, correcting drafts and maintaining the prompt. A reusable instruction may save a few minutes while source preparation remains the largest part of the work.

Track errors by type. Missing rows suggest a completeness problem. Incorrect figures suggest a comparison or source problem. Unsupported explanations suggest that the instruction or review did not sufficiently constrain interpretation. Change one part of the procedure at a time where practical so the effect can be evaluated.

A fictional team spends five minutes preparing a prompt from scratch and two minutes filling in a saved version. Across ten tasks the preparation difference is thirty minutes. If maintaining the saved version takes twenty minutes during the same period, the net preparation difference is ten minutes. Review time and quality still need to be compared.

## Maintain the procedure

Review the saved instructions when the task, source format or service changes. A renamed column can alter the meaning of a field. A new product feature may introduce access to connected records. Check the actual permissions and repeat the relevant tests before expanding the procedure.

Keep a manual fallback for time-sensitive work. Staff can prepare the briefing directly from the stock report using the same acceptance criteria. Record failures that interrupt the assisted process and assign an owner to investigate them.

A prompt is ready for routine use when the task is documented, the source is approved, representative cases have been checked and a reviewer can verify the result. Continue checking outputs after adoption because the service and the underlying business records can change.

## Specify the evidence rules

A task may require information from several documents. Identify the source that governs each kind of claim. A product catalog may establish dimensions while an inventory report establishes current availability. Tell the assistant which source to use for each field and require it to identify the source when producing a claim.

A document can contain information that was accurate when it was written. Include the effective date of a policy and the date of the transaction when the task depends on both. Ask the assistant to flag a missing date. A reviewer should determine which policy applies before approving a response.

When evidence conflicts, instruct the assistant to describe the conflict and identify the passages involved. For example, a supplier sheet may list a package of ten while the current catalog lists twelve. The catalog owner needs to resolve the difference. Choosing the more recent document automatically may be inappropriate if the older document governs an existing order.

A source rule should describe what to do when the answer is unavailable. Ask for an explicit statement that the required information is missing and identify the field needed to continue. Staff can then request the information from the responsible person. Avoid asking the assistant to fill gaps with likely values.

## Choose an output format

A format is useful when it matches the next step in the business process. A table can help a reviewer compare product identifiers and quantities. A short paragraph may suit a customer response. A list of open questions can help a manager assign follow-up work.

For a table, define each column and the meaning of a blank cell. If a quantity is unavailable, use a clear missing value that staff can distinguish from zero. A zero may be a valid stock count. An empty source field provides no such evidence.

For a customer response, specify the greeting, substantive answer and approved contact route. Ask for a draft that staff can edit. Include constraints on promises, discounts and delivery dates. The reviewer should confirm those details in the source system before sending the message.

Avoid requiring a fixed number of findings when the source may contain fewer. A request for five problems can encourage unsupported additions when only two are documented. Ask for all supported findings and allow the result to contain none. Define what counts as a finding for the task.

## Test changes systematically

Keep a small set of fictional cases with expected outcomes. Include an ordinary case, missing information, conflicting sources and an out-of-scope request. Record the prompt version and service used for each test. The expected outcome should be written before reviewing the generated response.

A useful test for a customer reply includes an expired policy. Give the assistant a policy with an effective period and an order outside that period. The expected response should flag the need for the applicable policy. If the draft silently applies the expired rule, revise the procedure and test again.

A second case can include a long note with an irrelevant request. The assistant should remain within the authorized task. Check whether the output preserves the requested format and avoids including unrelated confidential details. A successful test offers limited evidence for the configuration and example tested.

Repeat a case when the service produces materially different responses across attempts. Record the variation and inspect whether the acceptance criteria still hold. If staff cannot reliably verify the output, narrow the task or return it to the existing process.

## Support staff using the prompt

Place instructions for replacing changing fields beside the saved prompt in the internal procedure. Identify where staff obtain the current source and how they confirm its date. Keep examples fictional where possible so training materials do not expose customer information.

A staff member may accidentally paste an entire workbook when the task requires one table. Provide a method for preparing the approved subset. Check hidden columns and free-text notes before sharing a file. If the service is not approved for the workbook, use an authorized local procedure to prepare the subset.

When staff report a problem, ask for the expected result and the actual difference. A report that says the prompt failed gives the owner little to investigate. A report that identifies an omitted product row can be checked against the source. Remove confidential material from reports sent outside the approved review group.

## Review the source before revising instructions

A recurring error may originate in the business records. Suppose a stock table uses one column for both units and cases. The assistant cannot determine the correct comparison without the unit. Ask the source owner to add a unit field or produce separate reports. Retest the instructions after correcting the source.

Another problem arises when the same identifier refers to different locations. Add the location to the record key and retain it in the output. Check that the combination identifies each row uniquely. A spreadsheet can help detect duplicates before the data reaches the assistant.

If the business changes its definition of available stock, update the documentation and the expected results. Historical reports may still use the previous definition. Record the effective date of the change so reviewers can interpret older outputs correctly.

## Control the handoff

A draft may be copied into another application for review. Identify who owns the draft after the handoff and how corrections are recorded. If the reviewer changes a figure, compare the final version with the source again. Keep approval tied to the version actually released.

For an automated connection, inspect the permissions of the service account. A request to draft a message should not grant unnecessary authority to send it. Where the platform cannot separate those actions, use the established manual review process until an appropriate control is available.

Document the fallback when a service is unavailable. Staff can use an approved template and the same source checks. Record the interruption and any work completed manually so the team can avoid duplicate processing when the service returns.

## Review a prompt library

A business with several saved prompts can maintain an index containing the task, owner, approved source types and current version. Include the date of the last review. Staff should be able to find the approved instruction without searching through old chat conversations. Archive superseded versions where they are clearly marked as retired.

Review the library when a policy owner changes an acceptance rule. A returns procedure may change the period within which an ordinary return can be requested. Update the source reference and test an order near the boundary. Check whether the policy measures the period from purchase, shipment or delivery.

A policy change may apply only to orders placed after its effective date. Include the order date in the approved working copy when it is necessary to determine applicability. Have the reviewer confirm the governing policy. The most recently published policy may not govern an older transaction.

For instructions used by several departments, agree on shared definitions. Finance may describe sales after returns while a marketing report uses gross sales. Name the measure and its source in the prompt. Include units and reporting dates so the resulting briefing can be interpreted correctly.

Ask a colleague to use the saved instructions with a fictional record without coaching. Observe where the colleague needs clarification. If the task depends on an undocumented decision, add the decision rule or identify the role responsible for resolving it.

Keep tests proportionate to the task. A formatting instruction may need a small set of examples. A procedure that prepares customer communications needs checks for incorrect promises, private information and missing policy references. Record why each test matters and what a reviewer should do when it fails.

## Review changes to service behavior

A service update can change output even when the prompt is unchanged. Repeat the representative cases after a material change to the model or application. Compare the result against the same acceptance criteria. Record the date and the configuration available to the business.

When a test fails, preserve the example and identify whether the source, instructions or output changed. Correct the affected part and rerun the related cases. If staff cannot establish the cause, keep the manual procedure available while the owner investigates.

## See also

- [Choosing a first AI project](Choose-your-first-AI-business-pilot.md)
- [Deciding what information to share](Deciding-what-business-data-to-share-with-AI.md)
- [Checking factual claims](Checking-factual-claims-in-AI-drafts.md)

## References

OpenAI. (n.d.). *Prompt engineering best practices for ChatGPT*. https://help.openai.com/en/articles/10032626-prompt-engineering-best-practices-for-chatgpt
