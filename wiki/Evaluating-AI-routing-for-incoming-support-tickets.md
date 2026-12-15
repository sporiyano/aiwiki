# Evaluating AI routing for incoming support tickets

A service desk receives requests for billing corrections, access problems and equipment repairs. An AI classifier proposes a queue for each ticket. When a billing dispute is routed to equipment support, a customer waits while the ticket moves between teams. Evaluate routing against the desk's actual responsibilities and the consequences of a mistake before allowing automatic assignment.

## Map the existing queues

Ask the service desk owner to list the queues and the work each one accepts. Record the team responsible, hours of coverage and escalation route. Identify categories that require urgent human attention. A ticket may need an incident responder even when it also mentions an ordinary service request.

Define the unit of classification. The first customer message may be the input for initial routing. A later reply can change the information available. Record whether the system may reroute an existing ticket and who approves that change.

Write a definition for each category with examples and exclusions. A request to reset access may belong to the identity team, while a question about an invoice belongs to billing. When a request spans both, define the primary queue or require a human decision.

Include an unknown or review outcome. A short message saying that something is broken may not establish a category. Record the information a human needs to request before routing. Avoid forcing every ticket into a queue when the source is insufficient.

## Prepare an approved test set

Ask the data owner for permission to use a sample of historical tickets. Remove names, contact details, credentials and unnecessary account information. Keep the original records in the restricted support system. Use fictional examples where actual text cannot be shared.

Record how the sample was selected. Include routine requests, ambiguous messages and cases that required escalation. A sample drawn only from tickets already resolved by one team will not represent the whole intake process.

Ask experienced agents to label the cases using the written category definitions. Have them record uncertainty and the reason for each decision. Resolve disagreements with the process owner. Preserve the original labels and the adjudicated result.

Historical queue assignments can provide context, but they may contain mistakes. Review a sample before using them as the answer key. A ticket that moved between teams may have been initially misrouted. Determine the correct initial route from the information available at intake.

Separate development cases from the evaluation set. If the team adjusts the classifier based on a case, record that use. Reserve fresh cases for the release review. Keep the source and codebook versions with both sets.

## Run the classifier in a test environment

Use the approved model and configuration. Record the prompt, model identifier, category definitions and any available settings. Give the system only the information that would be available at the routing decision. Including a resolution note can make the evaluation unrealistically easy.

Microsoft's custom text classification documentation describes labeling, training and evaluation of user-defined categories. Different services expose different configuration and evaluation options. Check the documentation for the service in use and record whether the system is a trained classifier or a prompted model.

For each case, save the proposed queue, any review flag and the source reference. If the service supplies a score, record its definition. A score is not automatically a calibrated probability that the proposed route is correct.

Compare the proposed queue with the approved label. Record cases routed to human review separately from incorrect automatic assignments. Track how many tickets the system would route automatically and how many would still require an agent.

## Examine errors by queue

A confusion table counts the approved categories against the predicted categories. Rows can represent the approved queue and columns the proposed queue. Check the table's orientation before interpreting it. Include the review outcome where relevant.

For a fictional example, ten tickets belong to billing. The classifier sends eight to billing and two to equipment support. It also sends three equipment tickets to billing. Billing recall is eight out of ten. Billing precision is eight out of eleven proposed billing assignments.

The two measures answer different questions. Recall describes how many approved billing cases the classifier found. Precision describes how many proposed billing assignments were correct. Report the counts with the rates so a small sample is visible.

Examine the two missed billing cases. Did the customer use an unfamiliar term, or did the message contain a second issue? Ask the queue owners to review the definitions. A change to the category guide may be more appropriate than a model change when the human labels are inconsistent.

Review critical misroutes separately. A classifier with a high overall accuracy can still miss an urgent escalation. Ask the incident owner which signals require immediate human review. Test those cases using the approved procedure and record any missed escalation.

## Decide when to require human review

Define a review rule with the service owner. It may consider missing information, unsupported categories or a documented score threshold. If the service provides scores, examine their behavior on the evaluation set before using them to make decisions.

A high score on one category can still be wrong. Compare observed correctness across score ranges where enough examples exist. Record the number of cases in each range. A small range with few examples provides limited evidence for a threshold.

Test the entire routing rule, including the fallback queue. A ticket marked for review must reach a staffed destination. Check the alert or assignment using fictional cases. Record the time between intake and review in the approved pilot.

If a ticket includes sensitive information, follow the organization's data handling rules. Limit the classifier's access to the fields required for routing. Keep its proposed category separate from the authority to close a ticket or grant account access.

## Review the operational impact

Run the proposed routing in a limited approved pilot. Where practical, record suggestions without changing live assignments. Compare them with the decisions made by agents and examine disagreements. This gives the team evidence without immediately moving customer work.

Measure time to the correct queue as well as initial assignment accuracy. A ticket may be assigned correctly and then moved for a legitimate reason. Record the reason for each transfer. Distinguish model errors from changes in the customer's request.

Ask agents whether the suggested category helps them. Collect concrete examples of useful and confusing suggestions. Record the number of suggestions reviewed and the period. Avoid treating a few favorable comments as a measure of overall performance.

Check workload across queues. A fallback rule can send many cases to a small team. Estimate the expected review volume from the pilot and ask the team to confirm capacity. Record the assumptions and review them as actual volume becomes available.

## Correct a recurring problem

Suppose requests about a product named Billing Bridge are routed to billing even when they concern device setup. Review the source messages and approved category definitions. Identify the distinguishing terms and ask the process owner to confirm the intended queue.

Add representative examples to the development set. Revise the prompt or training data through the approved process. Test the revised system on fresh cases and on the existing regression set. Check that the change does not misroute ordinary billing requests.

Keep the previous configuration and results. Record which version was approved and when it became active. If the correction changes the routing policy, obtain the required approval from the affected queue owners.

## Verify the release

Before enabling automatic routing, give the service owner the test results, limitations and proposed fallback. Record which categories are approved for automation and which remain human reviewed. Identify who can pause the integration when a material error occurs.

Check the deployed configuration against the approved version. Send authorized fictional tickets through the actual intake path. Verify the destination and the review status. A classifier test alone does not establish that the ticketing integration assigns the correct queue.

Review a sample of accepted and reviewed tickets during the pilot. Record the sampling method and any misroutes. Investigate repeated errors with the queue owners. Expand the approved scope only after the responsible owner reviews the evidence.

## Maintain the routing rules

When a queue changes responsibility, update its definition and effective date. Identify affected test cases and ask the owner to approve new expected results. Preserve earlier versions so past decisions remain understandable.

Retest after a model, prompt or integration change. Include unknown messages and critical escalation examples. Check that the fallback queue remains staffed. Record failures and assign corrective work before the next release decision.

Keep the evaluation record linked to the approved source and configuration. A colleague should be able to reproduce a selected classification and trace its expected route to the written policy. Record which cases were reviewed manually and which were checked automatically.

## Evaluate the review threshold

If a service supplies a confidence score, examine it using approved labeled cases. Group cases by score range and count correct and incorrect assignments. Record how many cases fall in each range. The meaning of the score depends on the service and configuration.

For a fictional sample, suppose a proposed threshold automatically routes sixty tickets and sends forty to review. Of the sixty automatic routes, fifty-seven match the approved queue. The observed accuracy among automatic routes is ninety-five percent. The other forty tickets still require work, and the three errors need examination.

A different threshold might route forty tickets with thirty-nine correct. Compare the consequences and workload with the first rule. One missed urgent ticket may matter more than several ordinary transfers. Ask the service owner to define the acceptable treatment of critical cases.

Do not select a threshold using only the final evaluation set. Use a development sample to propose the rule, then check it on fresh cases. Record the selection method and the limitations of the sample. Repeat the evaluation when the distribution of incoming tickets changes materially.

## Inspect the integration result

A correct predicted category can still lead to the wrong queue if the integration maps it to an obsolete identifier. Compare the classifier's output with the ticketing system's actual assignment. Record the category mapping version and the resulting queue identifier.

Test a renamed queue and a disabled queue. The application should follow the documented fallback when the destination is unavailable. Check that an agent receives the ticket and that the failure is visible to the operator. A generated category must not authorize access to a queue outside the service account's approved scope.

For a ticket with two issues, check whether the approved process creates one task or links several tasks. The classifier should follow the defined primary-route rule. If the process creates linked work, verify that the customer receives the intended acknowledgment and that the source ticket remains traceable.

Test a retry after a simulated timeout. Check whether the ticket already moved before submitting another assignment. Record the original and retry outcomes. A repeated routing operation can trigger duplicate notifications or move a ticket after an agent has accepted it.

## Examine transfer history

For each transfer, record the original queue, destination, time and reason. A customer may provide new information that changes the appropriate team. Label that transfer separately from an initial routing error. Ask agents to use a small set of documented reason codes.

Compare the time from intake to the first correct queue across comparable periods. Record the number of tickets and any changes to staffing or intake channels. A faster transfer may reflect increased staffing as well as improved routing. Review individual cases before attributing the change to the classifier.

When a ticket remains in the fallback queue, inspect the review age. Ask the queue owner whether the workload is within capacity. Record unresolved tickets and the next check time. A safe fallback that nobody monitors can still delay customer service.

## Review classification by language

If the desk accepts several languages, include each supported language in the test plan. Ask qualified reviewers to verify the labels for languages the team cannot assess. A model may recognize a product name while misunderstanding the customer's request.

Report results by language where the sample supports interpretation. Record small sample sizes and avoid claiming that an untested language is supported. Route uncertain cases to the approved human process. Update the supported-language list when the service owner approves new evidence.

## Prepare a routing handoff

Give the next operator the category definitions, approved mapping and current test results. Include the fallback contact and the procedure for pausing automatic assignment. Record the configuration version and effective date.

Ask the operator to trace one fictional ticket from intake through classification and assignment. Check that the resulting queue matches the approved map. Include a case that requires review. Record the test result before transferring operational responsibility.

## Review the cost of a misroute

Ask queue owners to describe the consequences of common errors. A routine equipment request sent to billing may create a short delay. A report of an account compromise sent to a general queue may need immediate reassignment. Record the approved escalation rule and the time available for response.

Build a small review table with the expected queue, proposed queue, consequence and correction. Use the service desk's priority rules. Avoid assigning a numerical cost without a defensible basis. If the owner has measured transfer time, record the period and method used to estimate it.

For a fictional set of one hundred tickets, a classifier may correctly route ninety. Examine the ten errors. If one concerns an urgent incident, the overall accuracy does not describe whether the proposed automatic scope is acceptable. Ask the owner to review that failure and decide whether the relevant class requires human screening.

A rule can send uncertain tickets to review while automatically routing a limited set of routine categories. Test the entire decision, including any priority checks that override a predicted category. Confirm that the override reaches the authorized team. Record how many tickets were withheld from automation.

## Test changes to the ticket

A customer may update a request after initial classification. Define which version of the message the classifier sees. If the customer adds an urgent detail, the normal process may require a new human review. Record the update time and the rule governing reassignment.

Test a fictional ticket that starts as a billing question and later describes a device failure. Check whether the integration preserves the existing conversation and assigns the appropriate owner. Avoid creating a duplicate ticket when the approved process calls for a transfer.

A ticket can be claimed by an agent while a routing request is in progress. Ask the developer how the integration checks current assignment before applying a suggestion. Test the concurrent case in the approved environment. Record whether the system preserves the agent's work or follows the documented escalation rule.

Review replies containing quoted history. A new message may quote an old issue that was already resolved. The classifier needs the context required to identify the current request. Test whether the application distinguishes current text from quoted material and record any limitation.

## Compare performance across intake channels

Requests can arrive through a form, email or another approved channel. A form may provide a structured product field while email supplies only free text. Record which fields are available to the classifier for each channel. Evaluate channels separately when their inputs differ materially.

Suppose the test set contains eighty form submissions and twenty emails. A high combined accuracy can conceal poor email routing. Report the counts and results for both groups. Ask whether the email cases need additional information or a different review rule.

Check that test cases reflect the language and terminology of actual users. A category name may be clear to agents while customers use a local product nickname. Ask the service owner to verify aliases against the approved catalog. Record aliases and their effective dates in the category guide.

## Close the pilot

At the end of the pilot, reconcile received tickets with suggestions, accepted assignments and unresolved exceptions. A ticket can produce several suggestions, so report the counting unit. Check missing results against the integration record before calculating coverage.

Ask the owner to review the failure sample and the time spent by agents correcting assignments. Record the decision to continue, restrict or stop the approved pilot. Preserve the evidence and the effective date of any rule change. Keep unresolved critical cases visible to the incident owner.

For a later review, compare the same measures using the current category definitions. A change to queue responsibilities can alter the expected label. Update the test key with the owner and preserve the earlier version so historical results remain interpretable.

## Read the confusion table

For each approved queue, sum the entries across its row. This is the number of test tickets belonging to that queue. The diagonal entry counts correct predictions for that queue. Divide the diagonal by the row total to calculate recall under this orientation.

For precision, use the column total of predicted assignments. A queue with no predictions has no defined precision under the ordinary ratio. Report the count and mark the ratio unavailable. The same approach applies to recall when no approved examples of the queue exist.

Check the calculations manually for a small sample. Ask another reviewer to reconstruct one row from the case records. If the table includes human-review outcomes, document how those outcomes affect the metrics. Keep coverage and automatic-route accuracy separate so the reader can see the work still assigned to staff.

Record whether the evaluation sample contains an intentionally high number of rare categories. That can help reveal failures, while the resulting overall rates may differ from ordinary traffic. Use a representative pilot to examine actual workload before relying on the test mix for staffing estimates.

## Confirm the final mapping

Before release, compare every approved category with its destination identifier. Have the queue owners verify the map. Include a category that was renamed and a category retired since the test set was prepared. Record the effective mapping version.

After deployment, send an authorized fictional request for each enabled route. Check the assigned queue and the audit record. Confirm that the fallback receives an unknown request. Record any path that could not be tested and leave its automation disabled under the approved release plan.

Microsoft's documentation currently identifies a retirement date for its custom text classification feature. Check the current notice and supported migration guidance before choosing a service for a new implementation. Keep the category definitions and evaluation cases under the business's control so they can be reused when evaluating a replacement.

Record the notice date.

## See also

- [Validating structured AI output before import](Validating-structured-AI-output-before-import.md)

## References

- Microsoft. (n.d.). [What is custom text classification?](https://learn.microsoft.com/en-us/azure/ai-services/language-service/custom-text-classification/overview). Microsoft Learn.
