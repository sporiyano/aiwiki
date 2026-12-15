# Reviewing webhook deliveries in a business integration

An online shop can notify its bookkeeping service when an order changes by sending a webhook. The sender makes an HTTP request to a configured endpoint, and the receiving service decides how to process the event. A delayed or repeated delivery can leave the books inconsistent with the shop if the receiver assumes every request is new and arrives in order. A review should establish what was delivered, which business action was taken and whether the two systems agree.

This example uses a fictional shop and a GitHub-style delivery mechanism to explain general review principles. The exact headers and recovery options depend on the sender. Consult its documentation before changing a receiver. Work with the integration owner in an approved test environment and use fictional orders for demonstrations.

## Map the event to the business action

Record the sender, receiver, endpoint owner and event types that the integration subscribes to. Identify the business record associated with each event. A notification about an order being paid might trigger a receipt, while a later refund event may require a separate accounting entry.

Ask whether the notification contains a complete record or a description of a change. A change event may require the receiver to fetch current state using an authorized API. Record the source of truth for each field. If the receiver maintains a copy of the order, establish how the copy is reconciled when an event is missed.

Distinguish the event identifier, delivery identifier and business record identifier. A sender may use different identifiers for a business event and an attempt to deliver it. Check the sender's documentation for the behavior on redelivery. An order identifier alone cannot distinguish two legitimate changes to the same order.

## Review authentication and transport

Confirm that the endpoint uses the transport and certificate configuration required by the sender. Record the owner of the endpoint and the approved method for managing its secret. Keep secrets in the organization's secret management system. Review access permissions with the integration owner and avoid placing secret values in screenshots or tickets.

GitHub documents a signature over the request body using a shared secret. A receiver should verify the signature according to the sender's specification before processing the payload. Verification must use the original request bytes when the specification requires them. Parsing and reserializing JSON can change whitespace or key order and therefore change the bytes.

For a controlled test, ask the owner to send a valid test delivery and confirm the receiver accepts it. Then use the approved test harness to submit a payload with an invalid signature. Confirm that the application rejects it without performing the business action. Record the result and the test environment without retaining the secret.

A valid signature establishes that the request matches the configured secret. The receiver still needs to validate the event type, schema and target record. An authenticated event for an unexpected repository or account should not automatically cause an action in the shop's accounting system.

## Separate receipt from processing

The receiver may acknowledge a request before the entire business operation finishes. When the sender expects a prompt response, the integration can validate the request and place a durable work item in a queue. Confirm that the work item is stored successfully before returning a success response under the integration's design.

A successful HTTP response does not establish that the downstream action completed. Record a processing status for each accepted delivery. Useful states include received, pending, completed and failed, with a reason for a failure. The integration owner should be able to locate a work item using an identifier that also appears in the delivery record.

For example, the shop sends a paid event at 10:00. The receiver accepts it and records the delivery identifier. The worker creates a bookkeeping entry at 10:01. The review should be able to connect the original delivery to the accounting entry and show when each step occurred.

If the worker fails after creating the entry but before recording completion, a retry may create a duplicate. Review how the downstream operation recognizes an existing entry. A stable business operation key or a supported idempotency mechanism can help the receiver detect a repeated action. Confirm the actual behavior with the downstream system's owner.

## Examine repeated deliveries

A sender can redeliver an event after an operator requests recovery. Some senders also retry automatically, while others require an explicit recovery process. Check the sender's documented behavior and configured limits. Do not assume that a failed delivery will eventually retry without intervention.

In a test environment, deliver the same event twice using the sender's supported mechanism. The receiver should record enough information to explain both attempts. Check that the bookkeeping system contains one entry for the paid operation. Verify that the second attempt has an understandable outcome such as already processed.

Suppose the first attempt timed out after the receiver stored the event. The sender may report failure even though processing later succeeds. Before requesting a redelivery, inspect the receiver and downstream records. If the status remains uncertain, use the integration's documented reconciliation procedure and involve the owner of the affected business record.

A duplicate check that only examines completed items can fail when two workers process the same event concurrently. Ask the integration owner how the system prevents simultaneous claims. Test concurrent delivery only in an authorized test environment using fictional records. Record whether the unique constraint or downstream operation prevented duplicate effects.

## Handle events that arrive out of order

A paid event and a refund event may reach the receiver in an unexpected sequence. Applying changes in arrival order can leave a refunded order marked as paid. Review whether the sender provides a version, sequence or timestamp with reliable ordering semantics.

If a version is available, compare it with the version already stored for that record. Document what happens to an older event. Some integrations can fetch current state from the source system and update the local copy. Check rate limits and permissions before adding a source lookup to every delivery.

A timestamp alone may be insufficient when clocks differ or several changes share the same timestamp. Ask the source owner how conflicting events should be resolved. Preserve the original event reference and record the decision so an operator can reconstruct the sequence.

## Investigate a failed delivery

Start with the sender's delivery record and note the event type, attempt time, response status and delivery identifier. Compare these with the receiver's request logs. A missing request in the application log can indicate an issue before the application, such as routing or a rejected connection. Check the approved infrastructure logs with their owner.

If the receiver recorded the request, identify the stage that failed. A signature mismatch, invalid schema and downstream timeout require different investigations. Review recent configuration or deployment changes. Keep payloads and personal data in approved locations and use redacted excerpts in a ticket.

After the owner corrects the cause, verify the receiver using a test delivery. Determine whether the original business event still needs recovery. Check for an existing downstream action before requesting redelivery. Record the recovery attempt and reconcile the business record against the source.

## Build a delivery review record

For a weekly review, collect counts of received, rejected, pending, completed and failed deliveries over the same time window. Define whether the figures count attempts or distinct events. A dashboard that mixes the two can make a healthy retry pattern look like extra business activity.

For a fictional day, suppose there are 101 attempts for 100 events. One event was delivered twice and processed once. The event count should reconcile with the completed and unresolved event counts. Check that the repeated attempt is linked to the original event and that no duplicate bookkeeping entry exists.

Set an owner for pending work that exceeds the agreed processing window. Record the oldest pending item and the reason for any exception. If the queue grows, compare incoming event volume with completed work and inspect the failing stage before changing worker capacity.

## Verify the integration after a change

Maintain a small set of test cases with expected outcomes. Include a valid event, invalid signature, repeated delivery, missing required field and an event that arrives after a newer change. Use a separate test account and fictional order identifiers. Keep the expected business state alongside the test input.

When a schema changes, compare the sender's documented fields with the receiver's validation rules. Test an optional field being absent and a required field being absent. A receiver that accepts an unfamiliar event without checking its meaning can apply an incorrect action.

Record the receiver version and the test results. Ask the integration owner to approve the release through the normal deployment process. After release, check the first authorized deliveries and compare their resulting records with the source. Use the established rollback or incident process if the integration produces incorrect changes.

## Walk through a recovery decision

A fictional receiver records delivery D17 for order O42. It acknowledges the request and places a work item in its queue. The worker creates accounting entry A91, then loses its connection before marking the work item complete. The sender sees a successful request, while the receiver shows a pending item. Neither status alone establishes whether the accounting action happened.

Look up O42 in the accounting system through the approved interface. Compare the entry's operation type, amount and currency with the source order. If A91 matches the paid operation, record its identifier against D17 and use the documented reconciliation action to resolve the pending item. If no matching entry exists, determine whether the original worker can still complete before retrying.

Suppose two workers both inspect the ledger before either creates an entry. Both could see no match and proceed. A check followed by a separate write leaves a race. The integration owner should examine whether the downstream system supports an idempotency key or a uniqueness constraint on the operation. The key must identify the specific paid operation, since a later refund is a legitimate separate operation.

In a test, arrange for the first worker to stop after the downstream write. Resume processing through the supported recovery path. Verify the final number of paid entries and check the receiver's status history. Repeat with two simultaneous attempts if the test environment supports controlled concurrency. Record the result and any behavior that remains unverified.

## Design a useful operator view

An operator needs to find deliveries by time, event type and business identifier. Show the last processing stage and a safe description of any error. Restrict access to payload details because order events may include contact information. The view should identify the owner who can authorize recovery.

Separate rejected requests from accepted work that failed later. A rejected signature should never enter the business queue. An accepted item can fail while calling a downstream service. These cases require different response procedures and should appear in separate categories in the review.

For each accepted work item, record a received time, processing start and completion time where available. Calculate queue waiting time separately from processing time. A growing queue delay with stable processing time may indicate a capacity problem. A rise in processing time may point to a slow downstream dependency.

Use a consistent time zone in the operator view and include the offset in exported records. When comparing sender and receiver logs, account for clock differences. An apparent negative delay can reflect mismatched clocks. Ask the infrastructure owner to check time synchronization if the discrepancy affects investigation.

## Define retry limits

For an integration that supports retries, record which failures qualify and how attempts are spaced. A temporary downstream timeout may justify a later attempt. An invalid required field usually needs correction at the source or receiver. Repeating the same invalid payload can consume capacity and obscure other work.

Set a maximum age or attempt count according to the business process and sender requirements. When work exceeds that limit, move it to the documented review path. Preserve the event reference and failure reason. An operator should know whether a correction or reconciliation is required before resuming processing.

Check how a recovery action affects the existing work item. Some systems create a new attempt linked to the original event. Others resume the same record. The review log should preserve both the history and the final outcome so that a repeated attempt remains traceable.

If an outage affects a whole period, compare source events with receiver records for that interval. Identify missing business operations by their stable identifiers. Review downstream records before reprocessing them. A count of failed attempts is insufficient because some operations may have completed during a timeout.

## Check schema changes with the sender

Ask the sender's owner how event versions are announced. Keep the supported event types and required fields in the integration documentation. When a new field appears, determine whether it changes the interpretation of existing values. A new currency field, for example, can alter how an amount must be recorded.

Test a payload with a new optional field and one with a missing required field. Confirm that the receiver handles each according to the approved contract. Keep a fixture for the previous supported version while it remains in use. Record the date on which an older version will cease to be accepted.

For a paid order, compare the amount and currency against the source record. For a refund, verify the original payment reference and the amount being refunded. A valid JSON structure cannot establish that these business fields are consistent. Send inconsistent records to the designated review path.

## Close the review

Write down the period reviewed, the sender and receiver versions, and the number of distinct events. Reconcile completed operations with the source and list unresolved identifiers in the controlled record. Identify who owns each exception and when the next review is due.

If a test could not be performed, record the reason and leave its result unverified. A successful delivery test establishes the path for that case only. Preserve the evidence for repeated, delayed and failed deliveries separately so the next reviewer can see which recovery behaviors were demonstrated.

## Review a refund sequence

Suppose order O42 is paid for 120 dollars and later receives a partial refund of 30 dollars. The source contains a payment operation and a refund operation with separate identifiers. A receiver that deduplicates on the order identifier could discard the refund. A receiver that treats every delivery as a new operation could record the refund twice.

Write down the expected accounting entries before testing. The payment contributes 120 dollars and the refund reduces the amount by 30 dollars. The net amount is 90 dollars before any other adjustments. Check the currency and the reference from the refund to the original payment.

Deliver the refund before the payment in the test environment. Determine whether the receiver can retrieve the original payment or needs to defer the refund until its dependency exists. Verify that the deferred work becomes visible to an operator. The appropriate behavior depends on the accounting system's supported operations.

Repeat the refund delivery and inspect the ledger. Confirm that only one refund entry exists for the refund operation. Compare the resulting balance with the independently calculated amount. Record the source event identifiers, receiver outcomes and ledger references in the test record.

## Review access and retention

Identify who can change the webhook destination, rotate the secret and request redelivery. These privileges can affect business records. Review the permissions with the service owner and remove access that is no longer needed through the approved process.

Check how long the sender retains delivery records and how long the receiver keeps its processing history. A recovery window longer than the receiver's deduplication history can create a gap. Document the supported recovery window and the procedure for older events.

When a secret is rotated, follow the sender and receiver's supported transition procedure. Coordinate the change with both owners. Verify an authorized delivery after the change and review rejected requests for unexpected failures. Keep secret values out of the change record.

Review the endpoint's exposure and the data fields it receives. If the receiver only needs an order identifier to fetch current state, assess whether the sender can omit unnecessary personal fields. Coordinate changes to the payload with all affected consumers.

## Reconcile a period of activity

For a weekly close, choose a start and end time with an explicit time zone. Obtain the source operations for that interval and the corresponding accounting entries. Use operation identifiers to match records. Account for late deliveries that belong to the period according to the business rule.

Create separate lists for source operations without a matching entry and entries without a matching source operation. Investigate duplicates on both sides. Compare amounts and currencies for matched records. A balanced total can hide one missing entry and another duplicated entry of the same amount.

Record exceptions with an owner and a due date. If an accounting correction is required, use the approved correction process and preserve the original entry reference. Reconcile again after the correction. Record the results with the close documentation.

An AI assistant can help draft a test plan from a description of these cases. Give it fictional identifiers and the documented event contract. Review each suggested case against the integration's actual capabilities. A generated test plan cannot establish that the receiver behaves correctly until the authorized tests have been performed and recorded.

## Review a missed notification

Suppose the shop reports that an order was paid during a receiver outage. The accounting record is missing. Check the sender's supported delivery history for the event and identify the business operation. Confirm that the receiver has no completed or in-progress work for that operation before following the documented recovery process.

If delivery history has expired, use the approved reconciliation interface to compare source operations with ledger entries. Do not fabricate a signed event or change the source record merely to trigger a notification. Coordinate a correction with the system owner and retain the evidence of the original discrepancy.

After recovery, inspect a later event for the same order. Confirm that the receiver's stored state reflects the source's current version. Record the time the discrepancy was detected, the corrective action and the final reconciliation result. This record helps the next operator identify similar gaps.

## Review monitoring thresholds

Agree on a processing window with the business owner. A receipt notification may be time sensitive while a daily reporting update can tolerate more delay. Record the expected window for each event type and identify who receives an alert when work exceeds it.

Test an alert using the approved monitoring test method. Confirm that the notification identifies the integration and provides a link to the restricted operator view. Record the result without including a customer payload. Review the alert route after ownership changes.

## See also

## References

- GitHub. (n.d.). [Best practices for using webhooks](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks). GitHub Docs.
- GitHub. (n.d.). [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries). GitHub Docs.
- GitHub. (n.d.). [Troubleshooting webhooks](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/troubleshooting-webhooks). GitHub Docs.