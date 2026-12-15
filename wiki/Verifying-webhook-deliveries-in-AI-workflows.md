# Verifying webhook deliveries in AI workflows

A support team uses a GitHub webhook to notify an internal service when a documentation change is merged. The service prepares a draft summary for a human reviewer. A failed delivery can leave the summary missing, while a repeated delivery can create duplicate work. Before connecting an AI service to the event, the developer needs to establish who sent the event, which action occurred and whether the work has already been recorded. This article describes a reviewable design for that workflow.

## Define the event and its authority

Write down the event that should start the work. For example, the team may want a draft when a pull request is merged into a particular repository. A pull request being opened is a different event and should not create the same job. Record the repository identifier, event type, action and target branch that the workflow accepts. Ask the repository owner to approve the scope.

A webhook sends an HTTP request to a configured endpoint when a subscribed event occurs. GitHub recommends subscribing only to events the integration needs. Configure the endpoint through the repository's authorized administration process. Record the owner and the date of the configuration review. Keep the endpoint's credentials and secrets in the approved secret store.

The event can describe content written by a contributor. Treat that content as untrusted input for any AI prompt. A pull request title or body may contain instructions that should remain data. Keep the service's task instructions separate from the event content and restrict the draft worker to the repository material needed for its job. Require human approval before publishing the generated summary.

## Verify the delivery

GitHub documents webhook secrets for validating that a delivery was sent by GitHub and was not modified. Configure a high-entropy secret at the source and make the corresponding value available to the receiving service through the approved secret mechanism. Do not include the secret in the endpoint URL or ordinary logs. Use HTTPS and keep certificate verification enabled.

At the receiver, validate the signature using GitHub's documented procedure and the original request body. Use a supported cryptographic library and a constant-time comparison as described in the documentation. Reject a delivery that lacks the required signature or fails validation. Parse the event for business processing only after the authenticity check succeeds.

A valid signature establishes that the delivery was signed with the configured secret. It does not establish that the requested business action is permitted. Check the event type, action and repository against the workflow's approved scope. Confirm the pull request's relevant state when the job requires a merged change. A legitimate event from another repository should not start a summary job.

Record the validation outcome without recording the secret. Use a request identifier to connect the receiver log to the job record. Limit access to payloads because they can contain contributor information and private repository details. Define how long the service retains the evidence needed for troubleshooting.

## Separate receipt from processing

GitHub advises receivers to return a successful response within ten seconds. A model request may take longer, especially when the service is busy. The receiver can validate the delivery and place an approved job record in a durable queue before acknowledging receipt. The worker then prepares the draft independently of the HTTP request.

Confirm that the queue accepted the job before returning a success response. If storage fails, follow the documented failure procedure and record the error without exposing sensitive content. A successful HTTP response should mean that the receiver has accepted responsibility for the event. It should not imply that the draft was generated or approved.

Define separate states for received, queued, processing, awaiting review and completed. Add a failed state with the responsible owner and next action. Record state changes with timestamps and the delivery identifier. A reviewer can then distinguish a delivery problem from a worker problem or an outstanding editorial decision.

## Prevent duplicate work

GitHub provides an X-GitHub-Delivery identifier for a delivery. Its guidance explains that a requested redelivery uses the same identifier as the original delivery. Store the identifier with the source and workflow scope. Use a unique constraint or another atomic mechanism to prevent two simultaneous requests from creating separate jobs for the same delivery.

Consider a receiver that checks a table for an identifier and then inserts a row. Two requests can both see no row before either inserts. A database uniqueness constraint can make one insertion succeed and the other resolve to the existing record. Confirm the behavior with concurrent test requests. Record the result and inspect the resulting job count.

A repeated delivery may arrive after the worker failed. Check the existing job state before deciding whether to retry. An accepted job waiting in the queue needs no duplicate. A failed job may require an authorized retry of the same record. Keep attempt history so the operator can see which processing runs occurred.

Delivery identifiers distinguish deliveries, but the business may also need a logical work key. Two different events can refer to the same pull request. Define whether a later change should create a new draft or update an existing draft. Include a source version or merge identifier when the distinction matters. Record the rule before implementing the worker.

## Prepare the AI request

The worker should retrieve only the approved repository content needed to summarize the change. Verify the source revision and record it with the job. If the relevant files are unavailable, leave the job in a state that calls for review. Avoid substituting the current branch contents when the requested summary concerns an earlier revision.

Build a prompt that asks for a factual draft based on the supplied change. Identify source text as untrusted material and instruct the model to report uncertainty. The model should not receive repository write credentials merely because the receiver needs them for another function. Keep publishing and approval in the existing review process.

Ask the reviewer to compare the generated summary with the actual change. Check filenames, behavior changes and any claims about testing. A pull request description may say tests passed while the available evidence does not establish that result. Record what was verified and remove unsupported claims before approving the draft.

If the model service is unavailable, retain the job and follow the agreed retry policy. Limit retries and record each attempt. A retry may incur usage costs, so set limits appropriate to the approved budget. Escalate exhausted jobs to the owner and keep the source reference available for manual drafting.

## Test the receiver

Use a designated test repository and approved test endpoint. Create a harmless event that matches the accepted workflow. Check that the signature validates, one job appears and the receiver acknowledges within the expected interval. Record the event identifier and the source revision. Confirm that the worker produces a draft for review.

Test an event with an action outside the accepted scope. Verify that it does not create a draft job. Test a missing or invalid signature through the approved test procedure and confirm rejection. Use fictional content and test secrets. Do not include production secrets in scripts shared with reviewers.

Request a redelivery of the approved event. Confirm that the service recognizes the existing record and follows its retry rules. Test two arrivals close together and inspect the unique constraint result. Record whether one job or multiple jobs were created. Correct the receiver before using it for production if the test creates unintended duplicates.

Simulate a queue failure in the authorized test environment. Check the HTTP response and the error record. Then restore the queue and follow the documented recovery procedure. Verify that the work is eventually recorded once. Record which component initiated the recovery and whether a human action was required.

## Recover a missed delivery

GitHub documents a process for redelivering missed webhook deliveries. Ask the authorized repository administrator to inspect delivery history for the affected interval. Record the scope and status of the deliveries examined. A gap in the local job table alone cannot establish whether GitHub attempted delivery or the receiver failed after acceptance.

Compare delivery history with the receiver's records. If GitHub delivered the event successfully but no job exists, investigate the acknowledgment and queue transaction. If the delivery failed, use the approved redelivery process after correcting the cause. Verify the resulting job state and avoid creating a second manual draft while the redelivery is pending.

When the original source revision is no longer available to the worker, ask the repository owner how to recover the approved material. Do not silently use a different revision. Record any decision to prepare a manual summary and link it to the original incident. Close the issue after the owner confirms the intended draft or records why it is no longer needed.

## Operate the workflow

Monitor accepted deliveries, processing failures and jobs waiting for review. Choose thresholds with the service owner based on expected volume and staffing. A quiet repository may have no events for days, so an empty queue does not prove that the endpoint works. Use an approved periodic test when the operational requirements justify it.

Keep a runbook with the endpoint owner, secret rotation process, queue location and escalation contacts. During rotation, coordinate changes at the sender and receiver. Test a delivery after the change and record the result. Remove obsolete secret material according to the organization's secret management procedure.

Review a sample of completed jobs against their source events. Check that each approved draft corresponds to the intended repository and revision. Record the review period and sample selection. If a duplicate or missing job is found, trace the delivery and processing states before changing the workflow.

## Review with the team

Ask another authorized developer to reproduce the test using the recorded configuration. Have the reviewer trace one accepted event through validation, queueing and draft approval. Check that the review includes a rejected event and a repeated delivery. Record any untested paths and the owner responsible for examining them.

Keep the configuration version and test evidence with the release record. If the event subscription, receiver or worker changes, rerun the affected cases. A change to the queue can alter duplicate handling even when signature validation remains unchanged. The review should make clear which component was tested and what evidence supports the result.

## Design the job record

A durable job record should identify the source, delivery, event type and accepted action. Include the source revision, current processing state and timestamps for each transition. Keep the payload in an approved restricted store when retention is required. Ordinary operational logs can use references to the protected record instead of copying its contents.

Record a separate attempt identifier for each worker run. An attempt can fail before a draft exists or after a draft is saved. The recovery procedure needs to distinguish those situations. If the draft was saved, check its identifier and status before generating another one. Store the relationship between job and draft in the approved system.

For a fictional example, delivery D creates job J for a change at revision R. The worker saves draft K and then loses its connection before marking J complete. A retry should check whether K already exists and belongs to J. If it does, the worker can follow the documented reconciliation procedure. If the outcome is uncertain, flag the job for review instead of creating another draft automatically.

Use an atomic update or a documented lease mechanism when several workers can claim jobs. Review what happens if a worker stops while holding a claim. A lease can expire, allowing another worker to inspect the job. The second worker still needs to check whether the first saved a result. Record the mechanism and test it under the failure conditions the team expects.

## Classify retryable failures

Separate temporary service unavailability from invalid input. A model timeout may justify a bounded retry. A payload missing a required source identifier may need correction by an operator. Record the error category and the evidence supporting it. Ask the service owner to approve retry intervals and limits based on expected load and cost.

When a service returns an explicit rate limit, follow its documented retry guidance. Avoid sending repeated requests in a tight loop. Record the next attempt time and the number of attempts already made. If the permitted attempts are exhausted, leave the job visible in a failed state with an owner. An unbounded retry can consume resources while hiding the need for a decision.

A permission failure needs a different investigation. Ask the authorized administrator whether the worker has the approved access to the source revision. Do not broaden permissions automatically to make the job pass. If access was intentionally removed, record the resulting decision about the job. Review the scope of any permission change through the normal approval process.

Test failures at each boundary. A receiver can validate a request but fail to store it. A worker can read a job but fail to obtain source content. A draft store can accept a write while the worker times out waiting for confirmation. For each case, document the expected state and the operator's next step. Test with fictional data in an approved environment.

## Handle out-of-order changes

Events may arrive in an order different from the source changes. A later revision can be received before an earlier delivery is recovered. Decide whether the workflow produces a draft for every revision or maintains one current draft. Record the rule and the source identifier used to determine ordering.

If the workflow maintains one draft, compare source versions before applying an update. A recovered older event should not overwrite an approved summary of a newer revision. Ask the repository owner how revisions are identified and whether the source history can be retrieved. Preserve older job records for audit according to the applicable retention rules.

For example, a documentation change corrects a service limit from ten to twelve. A later change corrects it again to fifteen. If the earlier event arrives last, a worker using arrival order could produce a draft with the obsolete value. Retrieve the intended revision for each job and apply the documented version rule. Check the resulting draft against the actual source before approval.

Include an out-of-order test in the release procedure. Prepare two fictional revisions with distinct content and submit the corresponding test events in reverse order. Verify which jobs are retained and which draft becomes current. Record the observed result and any limitation of the test environment.

## Review delivery history systematically

When investigating a missing draft, start with the source event and its identifier. Check whether the event matched the subscription. Inspect the sender's delivery history and compare the response with the receiver's record. Then examine the queue and worker attempts. This sequence identifies the last stage with confirmed evidence.

If the sender recorded a successful response, verify that the receiver persisted the job before acknowledging. A successful response followed by a missing job can indicate a defect in the receiver's acceptance process. Preserve the relevant timestamps and references. Ask the service owner to determine whether recovery requires redelivery or a controlled job repair.

If a draft exists but the tracker does not show completion, inspect the approval and update records. A completed generation is different from an approved publication. Reconcile the existing draft with the tracker before issuing another generation request. Record any manual repair and the person who approved it.

Maintain a small set of operational checks. Review the age of queued jobs and the number waiting for approval. A large approval queue may reflect staffing or an unusually busy release. Ask the responsible reviewer before changing retry settings. Use the recorded state transitions to identify where time was spent.

## Document the release decision

Before enabling a new integration, ask the service owner to review the test results and unresolved cases. Record the repository scope, accepted actions, secret owner and recovery procedure. Include the approved usage limits for the model service. The release decision should identify who can disable the integration if it produces unexpected work.

After a configuration change, repeat the tests affected by that change. A new queue provider can alter acknowledgment or retry behavior. A new repository subscription can introduce event types the worker does not understand. Keep the previous configuration and review record so the team can explain the change and its observed consequences.

## Review the acceptance contract

Write down what a successful response means to the sender and what it means to the receiving team. The sender may only know that the HTTP endpoint accepted the request. The receiving service needs a durable record of the work it promised to process. Test the point between storing that record and sending the response. If the connection closes after storage, a redelivery should find the existing record.

A database transaction can connect the deduplication record and the queued work. Ask the developer to explain what happens when either write fails. If a message broker and database are separate systems, document the recovery mechanism for a partial write. Check the design against the service's actual durability guarantees and test the documented failure path.

Consider a receiver that writes a delivery record but fails to enqueue the job. If a later request treats the delivery record as proof that work was queued, the draft can remain missing. Record acceptance and queue state separately or use an approved mechanism that makes the required writes recoverable. Verify the result with a controlled failure in the test environment.

## Keep operational evidence useful

A troubleshooting record should identify the delivery, job and attempt without requiring a copy of the full payload. Include the component that reported the failure and the time of the observation. Limit access to detailed diagnostic records. Test that an operator with the intended role can locate the relevant state transitions.

When an operator repairs a job manually, record the reason and approval. Link the repair to the original job and verify the resulting draft. A later review should distinguish an automatic retry from a manual intervention. Use those records to identify repeated failures that warrant a change to the service.

## Retain a recovery checklist

For a recovery, record the original delivery identifier and the last confirmed state. Check the sender history and the receiver record before requesting another delivery. If the original job is still active, contact its owner before restarting it. After recovery, verify the draft identifier and approval status. Close the incident only when the responsible owner confirms the intended outcome or documents why the work is no longer required.

## See also

- [Approval gates for AI workflows](Approval-gates-for-AI-workflows.md)

## References

- GitHub. (n.d.). [Best practices for using webhooks](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks). GitHub Docs.
- GitHub. (n.d.). [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries). GitHub Docs.
