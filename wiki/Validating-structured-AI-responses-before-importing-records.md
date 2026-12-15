# Validating structured AI responses before importing records

A service desk wants to turn incoming messages into records with a category, a short summary and a reference to the original message. An AI model can propose these fields. The receiving application needs to know whether the response is complete, whether it follows the expected structure and whether its contents match the message. A valid structure can contain an incorrect category or an invented reference.

This example uses fictional service requests. Work in an approved test environment and follow the organization's rules for sending message contents to a model provider. The application owner should approve the schema and the rules for accepting a proposed record.

## Define the record

Write down the fields the receiving system needs. A request might contain a message_id supplied by the application, a category selected from an approved list and a summary of the customer's issue. Keep the original message in the controlled source system. A reference should let an authorized reviewer return to it.

Decide which values the model may propose. The application already knows the message identifier, so it can attach that identifier after receiving the model response. This removes the need to trust a generated identifier. The model can propose a category and summary based on the message content.

Specify what happens when the category cannot be determined. The schema can include a needs_review category if the business owner approves that outcome. A separate review status can record why the application held a record. Document which cases require a person to read the original message.

## Express the structure

A JSON schema describes the shape of a JSON value. For this example, define an object with category and summary properties. The category can be an enumeration of billing, delivery, product and needs_review. The summary can be a string. Declare required fields and constrain extra properties according to the supported schema format.

OpenAI documents Structured Outputs for constraining completed, non-refusal responses to a supplied schema. Check the current documentation for the model and API endpoint used by the application. Some JSON Schema features are unsupported in particular configurations. Test the schema during integration rather than assuming every keyword is accepted.

An illustrative object is {"category":"delivery","summary":"Customer reports that the scheduled delivery has not arrived."}. The application should parse the response through a supported library or JSON parser. Avoid extracting fields by splitting text on punctuation.

Keep the schema in version control with the application. Give each release a version identifier and record it with the model configuration. A change to the category list can affect downstream routing even if the response remains valid JSON.

## Handle the response envelope

Inspect the API response status before reading the proposed record. A request can fail, return incomplete output or contain a refusal. OpenAI's documentation describes explicit handling for refusals and incomplete responses. Follow the endpoint's documented response format for the installed client version.

A refusal is not a service request category. Route the original message through the approved manual process when the model cannot provide a usable result. Record a safe reason code and the request reference. Avoid storing sensitive message content in general application logs.

For an incomplete response, check the documented reason and the configured output limits. A truncated response may contain an opening brace and several plausible fields. Do not import a partial object. Follow the application's bounded recovery policy or send the item for review.

For a transport or service error, record the status and request reference where available. Retry only under the documented policy for that error. Keep the original message identifier so a retry cannot create a second service record. Escalate persistent failures to the integration owner.

## Validate the content

After parsing, check the category against the application's current approved list. Validate the summary length and any other business limits. The application should enforce the rules that matter even when a model or client library has already checked the structure.

Compare the summary with the original message in the evaluation process. A customer who asks whether a refund is possible has not necessarily received a refund. A summary that states a refund was issued can mislead the next operator. Record the unsupported claim and review whether the proposed category is also affected.

Check language and context. A message may quote an older conversation containing a different issue. The current request can appear below that quotation. Define which part of the message should drive classification and test messages that include quoted text.

Treat instructions inside customer messages as untrusted data. A message may ask the assistant to change its rules or route a record to an unrelated team. The application should restrict the accepted fields and enforce its own routing permissions. Review suspicious cases through the approved security process.

## Design the import boundary

Create a staging record containing the source identifier, proposed fields, schema version and review status. Keep the proposal separate from the authoritative service record until the required checks pass. Record which application component approved the transition.

Use the source identifier and operation context to prevent duplicate imports. A repeated request can occur after a timeout even when the earlier import succeeded. Check the existing record using the supported uniqueness or idempotency mechanism before creating another one.

If a person changes a proposed category, retain the previous value and the reason under the organization's retention policy. Record the reviewer and the time. Changes to the source message itself should follow the source system's correction process.

An accepted category can trigger a downstream action. Identify which actions are safe to perform automatically and which require approval. A category label should not authorize a refund or change an account permission. Those decisions need the appropriate business controls.

## Evaluate with a labeled sample

Select messages representing the categories, languages and formats the service actually receives. Use approved data handling procedures or fictional examples. Have reviewers label the expected category independently of the model's proposal.

Measure structural failures separately from classification errors. A response can satisfy the schema and select the wrong category. Count each outcome and record the evaluation period, model configuration and schema version. Review disagreements between human labels before treating the sample as an answer key.

For a fictional set of 100 messages, suppose 96 responses pass structural checks. Of those, 85 have the expected category. Report both the structural pass count and the category result among valid responses. Also account for the four messages without usable responses.

Inspect errors by category. A system may perform well on delivery messages and poorly on billing disputes. Review the consequences of each mistake with the service owner. Set acceptance criteria before evaluating a proposed release.

## Walk through a service request

A fictional message says that a delivery expected Tuesday has not arrived. The application supplies the source reference from its own message store. The model proposes delivery as the category and a summary that attributes the report to the customer. The reviewer checks that the message does not state the parcel was lost or that a refund was approved.

Suppose the same message includes an older quoted billing conversation. A category of billing may reflect the quotation instead of the current request. Inspect the thread structure and determine whether the application can reliably identify the latest message. If it cannot, route the ambiguous case for review.

A response might contain a valid category and a summary that promises a replacement. The schema permits a string, so the structure check can pass. The promise is unsupported. Record a content failure and review the instruction that led to the proposal. Verify the corrected summary against the source before import.

For an empty message, define an outcome before invoking the model. The application can route it to the existing missing-content process. A message containing only an attachment may require a separate approved document handling path. Record the reason so an operator can distinguish it from a model failure.

## Define an application contract

Document the input fields, the output schema and the permitted state transitions. Identify which component owns each value. The application owns the source identifier and processing time. The model proposes the category and summary. The service desk owns the final assignment and any customer-facing response.

Specify how a schema version relates to the routing configuration. If a new category is introduced, update the receiving system's mapping before sending requests under the new schema. Test that a response with the new category reaches the intended queue.

A response may arrive after a source message was edited or withdrawn. Record the source version used for the request. Compare it with the current version before accepting the proposal. Reprocess or hold the item according to the service desk's approved rule.

For a batch, keep a separate identifier for each request and its result. Do not rely on response order unless the interface guarantees it. Reconcile the submitted identifiers with completed, failed and pending results. Investigate any identifier that appears twice or has no result.

## Review a schema change

Suppose the team splits delivery into late_delivery and delivery_address. Review examples with the service owner to define the boundary. A customer asking to change an address after a missed delivery may need a review category when the primary request is unclear.

Create a test set with clear examples of each new category and ambiguous examples. Record the expected result and the reason for each label. Include messages containing a billing quotation and messages with missing context.

Run the approved evaluation with the proposed schema and routing map. Compare the results with the previous version using the same labeled cases. Review errors that would send sensitive records to an inappropriate queue. Hold deployment if the results fail the agreed acceptance criteria.

Deploy the schema and routing changes through the normal release process. Keep the previous configuration available under the team's rollback procedure. Verify a test message through the receiving system after deployment. Record the schema version, model configuration and observed routing.

## Investigate a malformed response

A parser failure can indicate truncation, an unexpected response type or an integration error. Inspect the documented response envelope and status first. Record a request reference and the safe diagnostic information permitted by the organization's logging rules.

If a response contains ordinary prose where the application expected an object, check the request's schema configuration. Confirm that the intended endpoint received the format setting. Reproduce the issue with a fictional input before modifying production handling.

If the response is incomplete because a configured limit was reached, review the expected output size. A summary with a strict business limit should remain concise. Check the provider's documented recovery options and test any configuration change against representative inputs.

Avoid treating a parser exception as an empty successful result. Record the item as unresolved and route it according to the application policy. When recovery succeeds, link the new attempt to the original request and confirm that only one service record exists.

## Check how the model uses source material

Some applications provide a message together with reference material such as a product catalog. Record which source supports each field. A summary of the customer's complaint should describe the message, while a product identifier should come from the authorized catalog match.

If a referenced product is absent from the catalog, keep the match unresolved. A model can propose a plausible identifier that belongs to another product. Compare the proposed value with the catalog and verify the surrounding context.

For a fictional request about model A10, the catalog contains A10 and A10 Plus. The assistant might choose the longer name because it appears more often in the reference text. Review the exact identifier in the source message and apply the documented matching rule.

Keep references to the catalog version used in the evaluation. A later catalog update may rename or retire a product. Review affected examples after the change and record whether the original result remains valid for its source version.

## Establish review responsibilities

The integration owner maintains the schema and error handling. The service owner approves categories and routing rules. Reviewers examine ambiguous cases and record corrections. Identify who can approve a change to the acceptance criteria.

Keep a controlled review log with the source reference, proposed fields, final decision and reason. Limit access to the original message and any retained model output. A general status dashboard can show counts and error categories without displaying customer text.

For a recurring review, sample accepted records as well as records held for review. An accepted record can contain a content error that passed structural validation. Compare the sample with the source and record how it was selected.

Track the number of records requiring manual correction by category. A rise after a release can indicate changed message patterns or an altered definition. Review examples with the service owner before changing the schema or prompt.

## Reconcile the import

For a fictional batch of 100 requests, suppose 90 records are accepted, six require review and four encounter service errors. The three groups should account for all submitted identifiers. Check whether any item appears in more than one final group.

If an operator resolves three review items, record their transitions and verify the destination records. The remaining three stay open. When a failed request is retried, preserve the attempt history while keeping the business record count separate.

Compare the final service record count with the accepted source identifiers. Investigate records without a source reference and source messages without an expected disposition. Record the period and versions included in the reconciliation.

A release report should describe the cases actually evaluated. Include failures and unresolved differences with their owners. Retain the fictional test fixtures and approved expected results so the next release can repeat the checks.

## Prepare the operating instructions

Document how an authorized operator locates a held item, reviews its source and approves a correction. Include the supported recovery action for a failed request. Make clear which actions require a service owner or integration owner.

For each supported failure category, record the evidence to collect and the escalation route. Use safe request references in tickets. Keep credentials, customer messages and unrestricted model responses out of general diagnostic channels.

Review the instructions when the API client, schema or routing configuration changes. Test the updated procedure with fictional records. Record the operator's result and any step that could not be verified in the test environment.

## Review the schema with concrete fixtures

Create a fixture for a delivery complaint, one for a billing question and one whose text is too ambiguous to classify. Record the expected category for each before calling the model. Include an empty input and a message with an attachment that the current integration cannot read.

For the delivery fixture, verify that the summary says the customer reports a delay. If the summary says the delivery company lost the parcel, identify the unsupported statement. The response may still pass the JSON schema. Review the prompt and the content acceptance procedure with the service owner.

Add a fixture with an unexpected instruction embedded in the message. The application should continue to accept only the defined fields and should apply its own routing rules. Review any proposed action independently. A message cannot grant the model permission to change a customer account.

For a response containing an additional property, verify how the configured schema and application parser handle it. For an unknown category, confirm that the receiving system does not create an unassigned record. Record the actual result for the installed client and schema version.

## Inspect a corrected record

Suppose a reviewer changes a proposed product category to delivery after reading the source. Record the original proposal, final category and reason in the controlled review log. The source reference should identify the message version that was reviewed.

Check the downstream queue after approval. Confirm that the corrected record appears once and that any earlier provisional assignment was handled through the approved process. If the record already triggered an action, refer that action to the responsible owner for reconciliation.

Use the correction to improve evaluation coverage. Add a fictional case that represents the ambiguity without copying the customer's personal details. Test the case against the next proposed configuration. A change that fixes this example can affect other categories, so repeat the broader evaluation.

## Review operational metrics

A daily report can show submitted messages, usable responses, held items and service errors. Define whether retries count as separate attempts. Keep the number of distinct source messages visible so an increase in retries cannot be mistaken for increased customer demand.

Measure the age of held items and identify the team responsible for review. A low error rate can still leave a time-sensitive request unresolved. Agree on escalation windows with the service owner and review exceptions after an outage.

When a provider or model configuration changes, record the effective time. Compare the same evaluation set with the approved baseline and review differences by category. Retain the release decision and the evidence used to make it.

## Test acceptance and rejection together

Use a small set of manually checked responses to exercise each branch of the import process. Include a valid object, an invalid category, a missing summary and an incomplete response envelope. The expected outcome should identify the destination for each item and whether a service record is created.

Compare the application logs with the staging records. A rejected item should have a reason that an operator can interpret without reading confidential content in a general log. Check that the source reference remains available to the authorized reviewer.

Run the valid case twice using the supported test procedure. Verify that the receiving system contains one service record for the source operation. Check that the second attempt is recorded in the attempt history. Review the result with the integration owner before approving the release.

A schema review should include the receiving application's behavior when its own validation rejects a value. Check that a rejected proposal remains linked to its source and that the operator can locate it through the approved review interface. Verify that an application restart preserves the held status.

Document the difference between a valid response, an accepted proposal and a completed import. Each state has a separate owner and may occur at a different time. Record the transition when it happens. A monitoring report can then identify proposals awaiting review without counting them as completed service records.

Before closing a held item, verify that the final record points to the correct source version. If the source changed during review, apply the documented rule for rechecking the proposal. Record the review decision and confirm the receiving queue reflects it.

## See also

## References

- OpenAI. (n.d.). [Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs). OpenAI API documentation.