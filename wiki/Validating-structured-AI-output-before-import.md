# Validating structured AI output before import

A distributor asks an AI service to extract delivery details from supplier messages. The service returns a neat object with a date, quantity and item identifier. A downstream system can parse the object, but the quantity may refer to boxes while the inventory system expects individual pieces. A successful parse establishes the shape of the data. The business still needs to verify its meaning before importing it.

## Define the receiving system's contract

Ask the application owner for the fields the import requires. Record the name, type, units and permitted values for each field. Identify which fields are optional and how unknown information should be represented. A missing delivery date should remain unknown until a reliable source supplies it.

For a fictional receiving process, an item identifier refers to an approved catalog entry. Quantity is a positive whole number of individual units. The delivery date is a calendar date in the receiving location's time zone. A supplier reference connects the extraction to the original message. Write these definitions beside the schema used by the application.

Decide what the model may extract and what the application must calculate. If a message says three boxes of twelve, the model can extract the stated pack count and size. The application can calculate thirty-six units after checking the pack size against the approved catalog. Record the conversion source and reject a conflicting pack size for review.

Agree on the failure route before enabling import. A message with an unknown item may need a buyer's review. A duplicate supplier reference may indicate that the message was already processed. The receiving system should retain the proposed record and reason for rejection according to its approved process.

## Request a structured response

Use the selected provider's documented structured output feature where available. Google documents JSON Schema support for Gemini and examples using typed schema libraries. Check the current documentation for the model and SDK in use. Providers can support different subsets of schema features, so test the schema with the actual service.

Define fields narrowly enough to catch obvious mistakes. An integer quantity can prevent a text phrase from being accepted as a number. An enumeration can restrict a status to approved values. Include descriptions that explain the business meaning of each field. Do not rely on a field name alone to communicate the unit.

Ask for the source passage supporting each extracted value when the application can handle it safely. A reference to a message section may be more appropriate than copying sensitive text into the import. Record the source version. If the message contains several orders, define how the output represents each one and how they are matched to their references.

Keep the extraction instruction separate from the supplier's message. Treat message content as data to be interpreted. A supplier may include irrelevant instructions or quoted correspondence. The extraction service should not execute actions described in that text. Give the model only the access needed to prepare the proposed record.

## Parse and validate

Use a standard JSON parser in the receiving application. Check that the response is complete and that the service did not report an interrupted generation. Reject a response that cannot be parsed. Preserve an approved diagnostic reference so an operator can investigate without exposing the full message in general logs.

Validate the parsed object against the application's schema. Check required fields, types and allowed values. Decide how to handle unexpected fields. A permissive parser may accept a field the import never intended to use. Ask the developer to enforce the receiving contract independently of the model's output settings.

Perform business validation next. Confirm that the item exists and is active in the approved catalog. Check the unit conversion against the catalog version. Verify that the delivery date is plausible under the business rules. A well-formed date can still refer to the wrong month.

Check relationships between fields. If a message contains a total quantity and a list of line quantities, calculate the total from the lines. Resolve a mismatch with the receiving owner. Do not overwrite one value merely to make the record balance. Keep the original extracted values and the correction history.

## Work through a fictional message

A supplier writes that order R42 will arrive on 18 March with three boxes of twelve valves. The extraction returns the reference, date, box count and stated pack size. The catalog confirms that the relevant valve is sold in packs of twelve. The application calculates thirty-six individual units and records the catalog reference.

Now suppose the message says the shipment may arrive on 18 March. A date field containing only the date loses the uncertainty. Add an arrival status or route the record for confirmation. Ask the process owner which language qualifies as a confirmed commitment. Record the decision in the schema documentation and test it with other phrases.

A second message quotes an earlier order before describing a replacement shipment. The model may extract the old reference. Compare the selected passage with the current message and identify which order the sender is updating. If the source does not establish that relationship, leave the record pending review.

For an ambiguous date such as 03/04, check the supplier's approved date convention. If the convention is unknown, ask the responsible buyer to confirm the date. Do not infer a locale solely from the sender's name. Record the confirmed date and who supplied it.

## Handle exceptions

Create a review queue for records that fail structural or business checks. Include the task identifier, source reference, failed rule and current status. Give the reviewer access to the authorized source material. Avoid placing confidential message text in a broadly accessible queue.

Define which failures can be retried. A temporary service error may justify another request under the approved retry policy. An unknown catalog item requires a business decision. Repeated generation cannot establish an item that does not exist in the catalog. Record attempts and their outcomes.

When a reviewer corrects a field, record the original value, approved value and reason. Identify the person who made the decision and the time. If the correction changes a quantity or delivery commitment, apply the organization's approval requirements. The import should use the approved record version.

Prevent duplicate imports. Use a stable source identifier and a documented rule for distinguishing revisions from new messages. If a supplier sends an updated delivery date, the receiving process may need to amend the existing order rather than create a new one. Check the current system state before applying the change.

## Test the validation rules

Prepare fictional examples with known expected results. Include a normal message, a missing date, an unknown item, an invalid quantity and a message containing two orders. Have the receiving owner verify the expected values. Keep the test set separate from confidential production correspondence.

Test parsing independently of generation by supplying controlled valid and invalid objects to the application. Include a string where an integer is required and a date that does not exist. Check that the application rejects or routes each record according to the documented rule. Record the actual result and application version.

Test business validation with structurally valid objects. Use an active item, an inactive item and a pack size that conflicts with the catalog. Verify that the import accepts only the cases permitted by the rules. A model can produce valid JSON containing an incorrect catalog identifier.

Review the failure queue after each test. Confirm that the source reference and failed rule are visible to the intended operator. Check that a rejected record did not create a transaction in the receiving system. Retain the test results and the version of the rules used.

## Release the integration

Ask the application owner to review the schema, validation results and exception process. Record the model, prompt, schema and catalog versions. Identify the person authorized to approve imports and the method for stopping the integration if it produces unexpected records.

Begin with the approved limited scope. Review a sample of accepted records against their sources. Include records with conversions and multiple line items. Record the number reviewed and the errors found. A low error count in a small sample does not establish that every record was correct.

When the schema changes, coordinate the producer and consumer versions. A new required field can cause older messages to fail. Test the old and new formats according to the agreed migration plan. Keep the prior version available under the normal rollback procedure.

## Review the operational record

Compare the number of received messages, proposed records, accepted imports and unresolved exceptions. These counts can differ when a message contains several orders. Document the counting unit for each measure. Investigate unexplained differences using the linked source and processing records.

Ask an authorized colleague to trace one accepted record from the original message through validation to the receiving system. Have them trace one rejected record as well. Correct missing links or unclear status labels and record the review date.

Review recurring failures with the receiving team. If many messages omit units, ask the supplier through the normal business process to use a clearer format. A better source can reduce ambiguity more reliably than repeated prompt changes. Preserve the evidence supporting any change to the extraction rules.

## Define a small schema

For a fictional import, the developer might define an object with a supplier reference, item identifier, quantity and delivery date. The first two fields are strings. Quantity is an integer with a minimum of one. The date is a string that the application checks using its date parser. The schema can require the reference and item while allowing a null date until the supplier confirms it.

A schema's required list controls whether a property must be present. It does not by itself establish that a string contains useful information. A required reference might still be empty unless the schema or application rejects empty values. Decide how to handle empty strings and whitespace. Test those cases using the same validator that the receiving system uses.

Decide whether additional properties are permitted. A strict contract can reject unexpected fields, which helps identify a producer that has changed its output. A more flexible contract may support a planned migration. Document the choice and test it against the actual validator. Provider schema support may differ from the full JSON Schema specification.

For a collection of order lines, define an array of objects. Specify the required fields of each line and the minimum number of lines when an empty order is invalid. Check that every line has an approved item reference. A top-level valid object can still contain a line that fails the business rules.

Keep a version of the schema with each accepted record. When the contract changes, identify the producer and consumer versions that can communicate. Test an old message against the new consumer and document the expected result. Avoid accepting a new field silently if ignoring it would change the meaning of the transaction.

## Check provenance for extracted values

A valid value needs support in the source. Ask the extraction system to return a source reference for each important field when feasible. A reviewer can use the reference to inspect the relevant passage. A model-generated quotation may be inaccurate, so compare it with the original message.

For example, a supplier message contains a requested date and a confirmed date. Both are valid calendar dates. The receiving application needs the confirmed date. Ask the business owner to define which wording establishes confirmation. If the message only requests a date, leave the confirmed field unknown and route the record for review.

Check the scope of a value. A quantity may apply to one line or the whole shipment. In a message with two items, the model could copy the shipment total into each line. Recalculate the total from the approved line values. Record the discrepancy and ask the receiving owner to resolve it.

A source can include corrections. The latest paragraph may revise an earlier quantity. Preserve the original message and identify the passage that governs the current value. If the chronology is unclear, request clarification through the business's approved channel. Do not resolve conflicting instructions solely by selecting the last number in the text.

## Separate extraction from authority

An extracted record is a proposal until the receiving process approves it. The model should not be able to create an order merely by returning a status of approved. Set approval status in the application according to the authenticated user's authority and the documented workflow. Record the approver and the exact record version.

If an automated rule can approve a limited class of records, document its conditions. For instance, the rule might accept an update only for an existing order with a matching supplier reference and unchanged item quantities. Test the boundary with a changed quantity. The application should route the change through the required approval path.

Check that the import is safe to retry. A network timeout can occur after the receiving system has saved the record. Before submitting again, query the approved transaction reference or use the system's supported idempotency mechanism. Record the outcome of each attempt. A second successful submission can otherwise create a duplicate order.

Review the permissions of the integration account. It should have only the access needed for the approved import operation. Separate the service that reads messages from the authority to approve business transactions where the design permits. Ask the application owner to review access when the integration changes.

## Examine a failed import

Suppose a response contains a valid item identifier and an integer quantity of twelve. The supplier message describes twelve boxes, and the catalog defines ten units per box. The structure is valid, but the quantity does not meet the receiving contract. The validator should flag the unit mismatch and prevent an unreviewed import.

The reviewer checks the source and catalog version. If the pack size is confirmed, the application can calculate 120 units under the approved conversion rule. Record the original value, conversion and approval. Verify that the receiving system stores the intended units and links the transaction to the source.

If the catalog has changed since the message was sent, ask the buyer which pack size applies to this order. Preserve the effective dates and the buyer's decision. A conversion based on the current catalog may be wrong for an older order. Keep the exception open until the applicable version is established.

## Monitor validation quality

Track failures by rule and source type. A rise in missing dates may reflect a supplier template change. Check a sample of messages before changing the extraction prompt. Record the denominator when reporting a failure rate because a larger number of messages can produce more failures even when the process is unchanged.

Sample accepted records as well as rejected ones. A validator can accept a structurally valid but incorrect value. Ask the receiving owner to compare selected records with their source messages. Record the selection method and the errors found. Expand the review when a material error indicates a broader problem.

Keep the validation tests with the application release. After changing a rule, rerun cases that previously failed and cases that should remain accepted. Record the application version and outcome. The release owner should be able to trace a production rule back to its approved definition and test evidence.

## Test null and missing values

A null date can mean that the supplier has not confirmed a delivery. An absent date field can instead indicate that the producer used an older schema. Decide how the consumer distinguishes these cases. Include both in the test set. If the business requires a confirmed date before import, route both cases to review with their distinct reasons.

An empty string is another case. A parser can read it as a string even when it contains no useful identifier. Test spaces and an identifier with unexpected punctuation. Apply the approved normalization rules only where they preserve the identifier's meaning. Record the original value so the operator can trace a correction.

Test numeric boundaries. A quantity of zero may be valid for a cancellation message and invalid for a new receipt. Ask the process owner to define the action types and their rules. A single minimum applied to every action can reject legitimate cancellations or accept invalid receipts. Record the expected result for each action.

## Review units and precision

For a monetary field, establish the currency and the unit used by the receiving system. A decimal amount and an integer number of minor units require different handling. Ask the application owner to specify the conversion and rounding rules. Use the approved numeric library for the calculation and test values near a rounding boundary.

For physical quantities, include the unit in the source contract. A supplier can describe a weight while the catalog tracks packages. A conversion is possible only when the relationship is defined for the item. Route a missing conversion factor to the buyer instead of estimating it from another product.

Keep original and normalized values distinguishable. A record can retain the stated quantity and unit alongside the approved converted quantity. Include the conversion rule version. This supports later investigation when a supplier changes a pack size or the receiving system changes its unit convention.

## Define an exception sample

Before releasing a rule change, choose a sample of previously accepted and rejected records with approved test data. Include the boundary that motivated the change. Compare the old and new outcomes and review differences with the receiving owner. Record whether each difference is intended.

A stricter rule can reject records that were previously accepted. A more permissive rule can admit records that need additional review. Check both directions. Ask the owner to approve the migration plan for records already waiting in the exception queue. Preserve the original validation result and record any later reprocessing.

When a supplier changes its message format, update the test examples with the new format while retaining representative older messages. Record the date the format became effective. If both formats remain in use, identify how the importer selects the correct contract.

For a rejected record that is corrected, verify the approved value again against the current catalog before import. Record the catalog version used for the final check. A correction made days after extraction may refer to an item that has since been retired.

Retain the import receipt with the approved record identifier for later reconciliation.

Check that a failed import has not created a partial order in the receiving system.

## See also

- [Validating spreadsheet entries before using them in AI summaries](Validating-spreadsheet-entries-before-AI-summaries.md)

## References

- Google. (n.d.). [Structured outputs](https://ai.google.dev/gemini-api/docs/structured-output). Gemini API documentation.
- JSON Schema. (n.d.). [Object reference](https://json-schema.org/understanding-json-schema/reference/object). Understanding JSON Schema.
