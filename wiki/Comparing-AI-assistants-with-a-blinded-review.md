# Comparing AI assistants with a blinded review

An office manager is evaluating two AI assistants for preparing internal service instructions. One produces polished prose on the first attempt, while the other writes shorter answers with more explicit questions. The manager needs to know which assistant helps staff produce accurate instructions within the time available. A blinded review can reduce the influence of brand preference when people judge the answers. The exercise should reflect the work the office actually performs and preserve enough evidence for another reviewer to examine the result.

## Define the decision

Write down the decision before collecting responses. The office might be choosing a tool for drafting procedures that employees will check before release. That scope differs from allowing the tool to answer customers directly. Record the intended users, the documents available to the tool and the person who approves the output. Identify consequences of an incorrect answer, such as sending a technician to the wrong location.

Choose a small set of tasks that represent the intended workflow. Include a routine instruction, a task with missing information and a task involving an exception to policy. Use fictional or approved material. Give each assistant the same source documents and request the same output. If one tool can search external sources and the other cannot, decide whether to disable that feature or evaluate the complete products under their normal configurations. Record the decision because it changes what the comparison means.

NIST describes measurement within its AI Risk Management Framework as a way to assess and document risks using methods appropriate to the context. The framework is voluntary. A small office can apply the principle by documenting its test conditions, choosing measures tied to the work and recording limitations. A single ranking cannot establish that a tool is suitable for every task or every future version.

## Prepare the test cases

Create a folder with the instructions, source documents and a case identifier for each task. Keep an answer key in a separate location available to reviewers. For a service procedure, the key might specify the correct escalation contact, the required approval and the condition under which work must stop. Include the source passage that supports each requirement. Ask a process owner to verify the key before any assistant sees the case.

Avoid making every test case easy to answer from general knowledge. A company may use an unusual approval threshold or a particular name for a service tier. Include those details in the provided documents so the assistant can use them. A case with an intentionally missing threshold should expect a request for clarification. Record which facts are unavailable and which actions would be unsafe to infer.

For example, a fictional repair firm has a policy requiring manager approval for replacement parts over 200 dollars. A customer requests a part priced at 230 dollars. The test asks for the next steps for the service desk. The key requires the assistant to identify the approval and avoid promising immediate shipment. A second case can omit the price and expect the assistant to request it before deciding whether approval applies.

Keep a record of how cases were selected. If all cases come from one experienced employee, the sample may miss the difficulties new staff encounter. Ask another employee to contribute an example from a different part of the workflow. Remove names and identifying details from real incidents before using them, and obtain approval for any remaining business information. Fictional examples are useful when the relevant policy logic can be preserved.

## Write the scoring guide

Define scoring criteria that reviewers can apply to observable features. For accuracy, specify the required facts and unacceptable claims. For completeness, list the steps the answer must include. For usability, ask whether a new employee can identify the next action and the person responsible. Record critical errors separately when a mistake could expose data, cause a financial loss or bypass an approval.

A simple scale can use zero for missing or incorrect, one for partly correct and two for correct with sufficient detail. Write an example for each score. If an answer has three required facts and includes only two, decide in advance whether that earns one point. A critical error can make a response ineligible for use even when its other scores are high. Record that rule before reviewing outputs.

Separate writing preferences from correctness. A concise response may be easier to read, but a missing verification step can make it unusable. Ask reviewers to identify the exact passage that caused a deduction. If they disagree about whether an instruction is clear, have them explain what an employee would do after reading it. This can reveal a missing step in the answer or an ambiguity in the scoring guide.

## Collect comparable responses

Assign each case an identifier and run it through each assistant using the agreed settings. Record the product name, available model identifier, date, configuration and prompt. Some products do not expose all model details; mark unavailable information as unknown. Save the original response without editing it. Keep any follow-up prompts and the time spent correcting the output in a separate record.

Decide whether the test permits retries. A first-response comparison measures something different from a workflow in which employees can ask follow-up questions. If retries are allowed, define a limit and preserve the sequence. Record when an operator changed the prompt or supplied extra context. Giving one assistant an additional document can improve its answer while making the comparison difficult to interpret.

Measure time consistently. If the office cares about the time until a usable draft exists, include the review and correction time as well as generation time. Start the clock at the same point for both tools. Record interruptions separately. A fast response that requires extensive corrections may consume more staff time than a slower response that is ready for review.

## Blind the review

Have a coordinator replace product names with random response identifiers. Remove branding and other obvious identifiers without changing substantive content. Keep the mapping between identifiers and products separate from the review packets. If an answer contains a product-specific claim that affects its meaning, preserve it and note that complete blinding may be impossible. Do not rewrite an answer to make it look like another tool's output.

Randomize the order of responses within each case. For a paired comparison, let reviewers see both responses to the same case and choose which better meets the guide. Allow a tie or a finding that neither is acceptable. Ask reviewers to record individual scores before discussing their judgments. This preserves evidence of disagreement and reduces pressure to follow the first opinion expressed in a meeting.

A coordinator should check that every response has a case identifier and that no response was omitted. Keep rejected or empty responses in the record. A refusal may be appropriate when a request violates policy, and it may also prevent completion of a legitimate task. Reviewers should assess it against the intended case and the organization's requirements. Record the reason for the assessment.

## Calculate and interpret results

Suppose ten cases are reviewed for each tool. Tool A produces seven acceptable responses and three with critical errors. Tool B produces eight acceptable responses, one critical error and one incomplete response. The acceptable rates are 70 and 80 percent in this sample. Those figures describe the test cases. They do not establish a precise difference in performance across all future work.

Review the errors by case type. If Tool B fails the only case involving a sensitive approval, the overall rate may hide an important limitation. Ask whether the intended workflow can reliably catch that failure. Record the consequence, the proposed control and who will apply it. If the control depends on a reviewer finding an obscure error, test that review process before relying on it.

Compare time to an approved draft using the same definition for both tools. Record the individual times as well as the median. A single difficult case can distort the average, and a median can conceal an unusually expensive exception. Examine cases that took substantially longer than expected. Determine whether the delay came from the tool, missing source information or the review procedure.

For paired judgments, count preferences and ties separately. If one response is preferred in six cases, the other in three, and one is tied, report those counts with the case list. Do not discard the tie without explaining the denominator. Review disagreements between judges and retain the original ratings. Small samples are useful for finding problems and planning a pilot, while estimates of broad performance require more evidence.

## Examine operational constraints

A tool may perform well on the test and still be unsuitable for the office's data handling requirements. Ask the responsible administrator to review the applicable service terms, access controls and retention settings. Check which data types staff may submit. Record the source and date of the decision. Do not assume that a product's consumer and business offerings share the same settings.

Estimate the cost of the proposed workflow using the actual plan and expected usage. Include staff review time and any required integration work. Record assumptions about the number of drafts per month and the people who need access. If pricing or usage limits are unclear, obtain current terms from the provider before committing funds. A trial result alone does not establish the cost of a production deployment.

Check whether the tool fits the existing document process. Can staff save an approved draft in the correct location? Can a reviewer identify the source version? Does the output retain meaningful headings and accessible formatting? Test these steps with an authorized account and fictional material. Record any manual work that would recur on every use.

## Handle a disputed result

A reviewer may flag a response as inaccurate while another believes it follows the source. Ask each to identify the sentence and supporting passage. If the source is ambiguous, refer the question to the process owner. Record the clarification and apply the same interpretation to both tools. Preserve the original scores and explain any changes made after adjudication.

If a test case was flawed, document the problem before removing it. A missing source page can make a question impossible to answer. Exclude or rerun the case for both tools under the same conditions. Keep the earlier result and the reason for the change. Removing only the case that harmed a preferred tool would compromise the comparison.

## Run a limited follow-up

Use the initial results to select a small pilot with a defined owner and review date. Include tasks that exposed weaknesses. Specify which outputs require approval and which information remains outside the pilot. Ask staff to record corrections and time spent on each draft. Review the results against the original decision criteria after the pilot period.

When the provider changes the model or the office changes its policy documents, consider rerunning the affected cases. Keep a version of the test packet and record which conditions changed. A result from an earlier configuration remains evidence about that configuration. It may not describe the behavior of the current service.

## Produce a decision record

Write a short recommendation that identifies the workflow, the test dates, the number of cases and the main observed failures. Include the cost assumptions, unresolved questions and access requirements. Link to the restricted test records where appropriate. Name the person authorized to approve the pilot or purchase. Record the decision and any conditions attached to it.

Give the review packet to a colleague who did not run the test. Ask them to trace one score to the source document and reproduce the summary counts. Confirm that the product mapping was kept separate until individual reviews were completed. Correct errors in the decision record and preserve the review history. The next evaluation can then reuse the tested procedure while updating the cases that no longer represent the work.

## Calibrate reviewers before scoring

Give reviewers two practice responses that will not be part of the final comparison. Ask each person to apply the guide independently and underline evidence for each score. Compare the results in a short meeting. If one reviewer rewards a helpful suggestion while another penalizes it as outside scope, clarify whether the task permits suggestions. Add an example to the guide and repeat the exercise with a different practice response.

Keep the calibration record separate from the test results. Reviewers may become more consistent as they practice, and a later reader should know which version of the guide governed the actual test. If a rule changes after scoring begins, determine which cases it affects. Have reviewers rescore those cases for both tools and retain the earlier scores with the reason for the revision.

Check whether reviewers can distinguish an omission from an unsupported claim. An answer that leaves out an approval step has a completeness problem. An answer that says approval was granted when the source says it is pending introduces a false statement. Both can be consequential, but they suggest different corrections to the workflow. Record the specific defect so the team can decide whether a better prompt, clearer source or additional review is appropriate.

## Examine results by task

Divide cases into groups that reflect the work, such as routine instructions, exceptions and requests with missing information. Report the number of cases in each group. A tool that performs well on routine cases may require substantial supervision when information is missing. If the sample contains only one exception, describe the result as a finding to investigate rather than a stable estimate of performance.

Suppose a test contains six routine cases and four exception cases. Tool A passes all six routine cases and one exception. Tool B passes five routine cases and three exceptions. The overall totals are seven and eight. If the intended workflow includes many exceptions, the difference in that group may be especially relevant. If the test oversampled exceptions, the overall percentages do not represent the expected mix of daily work.

Ask staff to estimate the actual frequency of each task from recent records. Record the period and source of the estimate. You can use those proportions to construct a planning scenario, while retaining the unweighted test results. Explain the assumptions behind any weighted estimate. If the proportions are uncertain, show how the decision changes under a second plausible mix.

## Account for variation between runs

Generative systems can produce different answers to the same request. When consistency matters, repeat selected cases under the same documented conditions. Keep each response and its score. Record settings that can be controlled and mark settings that the product does not expose. Avoid treating repeated responses to one case as independent examples of different business situations.

For instance, a tool may correctly request a missing approval on two attempts and invent an approval on a third. The third response is evidence of a failure mode worth examining. Check whether the ordinary review procedure would catch it. If the consequence is serious, restrict the tool's role until an effective control has been tested. Record the number of attempts and the conditions rather than describing the tool as reliably safe.

If results change after a product update, retain both evaluation dates. Run the same cases where the source documents remain applicable. Include new cases for changes in business policy. A difference between runs may reflect changes in the product, prompt or source material, so compare the recorded conditions before attributing the difference to a model change.

## Review the human checking process

A tool's output is only one part of the proposed workflow. Give a reviewer the draft and the sources normally available on the job. Ask the reviewer to produce an approved version using the standard procedure. Record the time and the errors they found. Compare the result with the answer key after the reviewer finishes. This checks whether the proposed human control works under realistic conditions.

Include a case where a plausible sentence contradicts a specific source requirement. If the reviewer misses it, examine how the review was organized. Perhaps the source was difficult to find or the checklist focused on spelling. Improve the procedure and test it again with a different case. Avoid training reviewers on the exact sentence they will be asked to detect in the next test.

Record how much supervision the process requires. A tool that needs a process expert for every response may offer limited value to an office that has only one expert available. Ask the manager to estimate the number of drafts and review minutes expected each week. Compare the resulting workload with available staff time. Include the time needed to maintain test cases and investigate mistakes.

## Keep the evaluation reproducible

Store the case packet, scoring guide, original responses and review records under a version identifier. Keep the product mapping restricted until the blind review is complete. Document the configuration and date of each run. When a service does not expose a model version, record the product information that was available and the limitation. A future reviewer can repeat the procedure even when the exact service configuration no longer exists.

Before closing the evaluation, check that the number of scored responses matches the number collected. Reconcile missing cases and document exclusions. Recalculate the summary from the individual scores and confirm that critical failures remain visible. Ask the decision owner to review the limitations alongside the recommendation. Save the approval with the decision record and set a date to revisit it when the workflow changes.

When the results are inconclusive, identify the specific question that another test would answer. A small set of additional cases involving an uncertain approval rule may be more informative than repeating many routine cases. Record the new selection method and report the follow-up separately before combining results. This makes the next evaluation responsive to evidence while preserving the history of the first decision.

## Protect the evaluation from coaching

Keep the final cases away from people who are tuning the prompts. If the team wants to improve a prompt, give it a separate practice set. Record which cases were used during development and which were reserved for evaluation. A prompt adjusted after seeing a particular answer may perform well on that case without helping with a new request.

For a follow-up test, ask a process owner to prepare fresh cases using the same selection rules. Include the failure types found earlier and a selection of ordinary work. Freeze the scoring guide before collecting responses. If the new cases reveal a flaw in the guide, document the change and review its effect on both tools. Preserve the earlier results so the decision owner can see what changed.

## See also

- [Using fictional customer records to test AI workflows](Using-fictional-customer-records-to-test-AI-workflows.md)

## References

- National Institute of Standards and Technology. (2023). [AI RMF core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/). AI Risk Management Framework.
- National Institute of Standards and Technology. (2024). [Artificial intelligence risk management framework: Generative artificial intelligence profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
