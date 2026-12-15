# Testing sampling settings in text generation

A business drafts product instructions with a language model. The developer changes a sampling setting to make responses more consistent. The next response sounds similar to the previous one, but a later response omits a required warning. Sampling controls influence token selection. They do not replace checks on the content. This article explains common controls and a practical way to compare configurations.

## Understand the generation process

A language model generates a sequence of tokens. At each step, the model produces scores for possible next tokens based on the available context. A decoding procedure selects a token and adds it to the sequence. The updated sequence becomes part of the context for the next step.

A token can be a word, part of a word or another text unit. The exact representation depends on the model. A change early in the output can affect later choices because the generated text becomes part of the input for subsequent steps.

The service may expose controls over sampling. Google documents temperature, top-P, top-K and seed in its parameter guidance. Check the selected model's documentation for supported settings and ranges. A parameter available for one model may be unavailable or behave differently in another.

Record the model identifier and service version where available. A moving alias can change the underlying model without a change to the application prompt. If the service does not expose a fixed version, record that limitation in the test record.

## Temperature and candidate selection

Temperature changes how strongly the sampling distribution favors higher-scoring tokens. Lower values generally concentrate selection on more likely candidates. Higher values can increase variation. The practical effect depends on the model and the other controls used by the service.

Imagine a simplified next-token choice with three candidates. One is much more likely than the others. A lower temperature can make the leading candidate more dominant. This example concerns a single step. A complete response involves many steps, so a small difference can lead to a substantially different sentence later.

A low temperature does not verify facts. If the model assigns a high score to an incorrect continuation, concentrating the distribution can make that continuation more likely. Check the source material and output under the business's normal review process.

Do not assume that a setting of zero guarantees identical responses. Service implementations and other sources of variation can matter. Test repeated requests under the documented conditions and record the observed variation.

## Understand top-P and top-K

Top-P limits candidates by their cumulative probability under the model's distribution. The procedure considers high-probability candidates until the selected set reaches the configured cumulative threshold. The exact handling follows the service implementation.

For a simplified distribution with probabilities 0.5, 0.3 and 0.2, a top-P threshold of 0.8 can retain the first two candidates under the usual cumulative rule. Selection among the retained candidates still depends on the decoding method. This is an illustration, not a measurement of a particular model.

Top-K limits selection to a specified number of high-scoring candidates where the service supports it. A value of three restricts the candidate set to the three highest-ranked tokens at that step. Other filtering and temperature settings can affect the final selection.

The controls interact. Changing temperature can change the distribution used by a subsequent selection step. Consult the provider's documentation for the order of operations and supported combinations. Avoid assuming that a parameter name establishes identical behavior across services.

## Understand seeds

A seed can help reproduce a sampling sequence under supported conditions. Google's documentation describes best-effort behavior and warns that deterministic output is not guaranteed. Record the seed and all other relevant settings for a test.

A repeated response can still vary if the model, service implementation or request context changes. Compare the complete request when investigating a difference. Include system instructions, retrieved passages and tool results that may have been added by the application.

A seed is useful for controlled comparisons where supported. It does not eliminate the need to test repeated outputs. A release decision should account for the variation observed under the actual operating configuration.

## Design a controlled experiment

Choose a task with an approved source and clear review criteria. For a procedure draft, the criteria may include the correct sequence, required warnings and accurate approval conditions. Ask the process owner to verify the expected behavior.

Create a set of representative cases. Include routine requests, missing information and exceptions. Keep a separate set for final evaluation when the team will tune settings using development examples.

Record the baseline configuration. Include the model, prompt, source version, supported sampling controls and output limits. Record any service features that can change the context, such as retrieval or tool use.

Choose one setting to vary in the first comparison. Keep the other controllable inputs constant. If the service recommends changing only one sampling parameter at a time, follow that guidance. Record the values tested and the reason for selecting them.

Run the approved number of repetitions for each case and configuration. Save the responses and completion status. A response truncated by an output limit needs a separate outcome from a complete but incorrect response.

Check usage and time within the approved test budget. Repeated requests can consume service resources. Ask the service owner to approve the scope and record which tests were not run.

## Evaluate content and variation

Review each response against the same criteria. Record factual errors, missing conditions and unsupported additions. Keep stylistic preferences separate from critical requirements. Ask reviewers to identify the source passage supporting each material judgment.

For example, a policy requires a supervisor's approval before a replacement is shipped. Three responses from a configuration may state the requirement correctly while a fourth says the replacement can ship immediately. Record the fourth response as a critical failure under the example's rule.

Compare the number of acceptable responses and the number of distinct cases. Repetitions of one case reveal variation for that input. They do not provide the same coverage as additional business situations.

Inspect variation in wording separately from variation in meaning. Two drafts may use different sentences while preserving the same instruction. A near-identical sentence that removes the word not can reverse the instruction.

When a configuration improves the average result, inspect the cases that became worse. A new critical error can outweigh several improvements in wording. Ask the release owner to review the tradeoff against the preapproved criteria.

## Diagnose unexpected results

If repeated requests differ, confirm that the complete inputs match. A retrieval system may supply a different passage on the second request. Record source identifiers and versions with each attempt.

Check the service's completion status and output limits. A short response may have stopped before reaching a required section. Review whether the service reported a safety restriction, limit or other termination reason under its documented interface.

Ask the developer to inspect the actual configuration sent to the service. An application default can override a value selected in a user interface. Record the effective setting where the service or application exposes it.

If a model version changed, separate the results by version. A difference across versions cannot be attributed solely to temperature. Repeat the comparison under a stable configuration where the provider supports it.

## Review a practical configuration

For a factual extraction task, prioritize correctness of fields and the handling of missing information. Use a schema and application validation where appropriate. A low-variation setting may be helpful, but the application still needs to check business rules.

For a brainstorming task, variation can be useful. Define the boundaries of acceptable suggestions and review for unsupported claims. A higher-variation setting does not authorize the system to invent customer evidence or make commitments.

Keep the task objective visible in the decision record. A setting chosen for generating alternatives may be unsuitable for a workflow that extracts exact values. Test each task with its own criteria.

## Release and monitor

Ask the authorized owner to review the comparison. Record the selected configuration, the evidence and any unresolved cases. Identify the exact version approved for deployment. Keep the prior approved configuration available under the rollback procedure.

Verify the active settings after deployment using the approved operational interface. Record the check time and the configuration identifier. A test of a candidate configuration does not cover a different deployed value.

Review a sample of production outputs under the organization's data handling rules. Watch for the failure types found in testing. Record the sample method, period and outcomes. Escalate material errors through the established process.

## Work through a simplified temperature example

For an illustrative model, suppose two possible next tokens have probabilities 0.8 and 0.2 before changing temperature. A common temperature transformation raises each probability to the power of one divided by the temperature and then normalizes the results. The actual service may apply additional processing, so use this example to understand the direction of the effect.

At temperature one, the transformation leaves the probabilities unchanged. At temperature one half, square the two values to obtain 0.64 and 0.04. Their sum is 0.68. Dividing each value by the sum gives approximately 0.941 and 0.059. The more likely token now receives a larger share of the probability.

At temperature two, take the square roots of the original probabilities and normalize them. The resulting values are approximately 0.667 and 0.333. The smaller candidate receives more probability than it did in the original distribution.

This calculation assumes positive temperature and the stated transformation. Zero temperature is handled by the service's decoding implementation. Consult the provider's documentation for the selected model. The example does not establish the probability that a complete answer is correct.

A model chooses many tokens to produce a response. A token selected early can change the scores at later steps. Even when a setting reduces local variation, a different early choice can produce a different structure or explanation. Compare complete responses against the task requirements.

## Design a small comparison worksheet

Give each test case a row identifying the source and expected outcome. For each configuration and attempt, record the response reference, completion status and review result. Keep the original output in the approved test location. Add the settings that were actually sent to the service.

Suppose a fictional evaluation uses five cases with four attempts each. Each configuration produces twenty responses. Record the number of critical failures and the number of cases with at least one critical failure. These counts describe different aspects of variation.

If one case fails in all four attempts, the problem may concern the case's content or the workflow's interpretation. If four cases each fail once, the failure is spread across more inputs. Inspect the actual responses before identifying a cause. Keep the individual case results available.

Compare the same case across settings. A configuration that improves one case and worsens another can have the same total pass count. Record the direction of each change. Ask the process owner whether any new failure affects an approval, warning or customer commitment.

When reviewing a seed, compare repeated requests using the same documented value. Record whether the full input and model identifier were stable. If the service does not expose the effective version, state the limitation in the result.

## Avoid changing several variables at once

A developer may change temperature, the prompt and the source context together. If the output improves, the comparison cannot identify which change mattered. Keep a record of each change and use a follow-up experiment when the distinction affects the release decision.

For a controlled comparison, freeze the source snapshot and prompt. Change one supported parameter. Use the same case set and number of attempts. Record the order of runs and any service errors that could affect the results.

If the provider changes the model during the test, mark the affected runs. Ask the service owner whether the comparison can be repeated under a stable version. Preserve the earlier results and document the reason for excluding them from a particular comparison.

## Check completion behavior

An output limit can stop a response before it reaches a required section. A model may also return a response without the requested content for another documented reason. Inspect the service's completion metadata where available. Record the reason separately from a factual review.

Test a case near the expected maximum response length. Compare the resulting sections with the approved requirements. If a longer limit is proposed, review the approved usage budget and repeat the content checks. An increased limit may permit completion without improving the accuracy of the content.

For structured output, verify parsing and business rules after generation. A syntactically complete object can contain an unsupported value. A truncated object may fail parsing entirely. Record these failure types separately in the evaluation.

## Interpret the result for the intended workflow

A team drafting internal alternatives may value variation that would complicate an extraction task. Define the desired behavior before selecting a setting. Ask the owner whether the task requires exact fields, several distinct ideas or a consistent explanation of an approved rule.

For an extraction workflow, test missing and conflicting values. The output should follow the approved exception process when the source does not establish a field. A consistent invented value remains a failure.

For creative drafting, assess whether the alternatives remain within the approved facts and constraints. Check that variation does not introduce a false claim. Record the reviewer criteria and the source version used for the comparison.

Keep the test report tied to its date and configuration. A setting that performed well on one model may not transfer to a replacement. Repeat the relevant cases after a model change and document any unsupported parameter.

## Review the test evidence

Ask a colleague to reproduce the comparison for one case using the recorded input and supported settings. The wording may differ. Have the reviewer apply the same content criteria and record the result. Investigate differences in the source or configuration before drawing a conclusion about sampling.

Record the selected setting and the reason for the decision. Include the remaining failure modes and the human checks required in the approved workflow. Keep the prior configuration and the rollback owner in the release record.

At the next review, examine whether the observed production failures match those seen in testing. Record the period and sample selection. If a new failure type appears, add an approved regression case and investigate the source and application behavior.

## Interpret a top-P example

Suppose the candidate probabilities are 0.45, 0.30, 0.15 and 0.10. Under a simple cumulative selection rule, a top-P value of 0.70 includes the first two candidates because their sum is 0.75. The final candidate set may exceed the threshold when the next token is needed to reach it.

The retained probabilities are renormalized for sampling under the illustrative rule. The first candidate then has probability 0.45 divided by 0.75, or 0.60. A different threshold can include another candidate. Check the provider's documented handling of the boundary and any other filters.

A top-K setting of two in the same example retains the two highest-ranked candidates before any additional filtering. Top-P can retain a different number of candidates at another generation step. The distribution changes with the context.

These controls apply to token selection. They do not directly set the number of distinct answers a user will receive. Test complete responses on representative tasks and evaluate their meaning. An application can also constrain output with a schema or other supported controls that affect the available choices.

## Read a comparison report

A report may state that one configuration had fewer errors. Check the number of attempts, cases and critical failures. If the configurations received different source passages, the result cannot isolate the effect of sampling. Ask for the recorded request context.

Consider a fictional test with ten cases and three attempts per case. Configuration A has two failed responses in one case. Configuration B has two failed responses in two different cases. Both have twenty-eight passing responses, but the pattern of failures differs. Examine the case types before deciding which result matters more.

Repeated outputs from one case share the same input. They provide evidence about variation for that case. A broader set of independent business situations is needed to examine coverage. Record which limitations apply to the report.

If a setting produces longer answers, the review workload may increase. Measure the time needed to approve a draft under the same procedure. Include errors that require clarification. Compare the total work with the approved budget and record the assumptions.

## Preserve the effective request

For an API integration, record the supported configuration fields sent by the application. A user interface may display a default that differs from the service's default. Ask the developer to confirm the effective values where the service exposes them.

Keep credentials out of diagnostic records. Use approved references to sensitive source material. Record the service's response identifier when available so an authorized operator can investigate a failed request.

A model may return a different result after a service update even when the application settings are unchanged. Record the observed model identifier and date. Recheck the approved cases when a material change is reported.

For a reproducible handoff, include a sample request with fictional content, the expected review criteria and the settings. Ask the next reviewer to record actual results without assuming they must match the original wording. Compare decisions about correctness and required conditions.

## Decide when to retest

Schedule another review when the source policy, model or application changes. Include a case that previously exposed a critical error. Record the new configuration and compare its behavior with the prior results under the same criteria.

If a setting is no longer supported, ask the service owner to approve a replacement configuration. Test it before changing the active workflow. Keep the prior decision and identify any cases that could not be reproduced.

For a test involving several requests, preserve the order of attempts and the request identifiers. A failed network request can make the number of completed generations uncertain. Reconcile the service's reported usage where available and mark missing results as unknown. Do not count an unobserved response as a pass.

When selecting a configuration, ask the reviewer to explain which observed result supports the choice. Record any requirement that remains untested and the owner responsible for checking it. Keep the decision tied to the evaluated task and source version.

Preserve the test configuration with the approved result for later comparison.

For a comparison involving a multilingual workflow, include approved examples in each supported language. Ask qualified reviewers to assess meaning in the target language. A setting that produces consistent English wording may behave differently on another set of inputs. Record the number of cases and the review outcome for each language. Keep unsupported language cases outside the approved scope until the responsible owner has reviewed the evidence.

## See also

- [Testing prompt changes before release](Testing-prompt-changes-before-release.md)

## References

- Google Cloud. (n.d.). [Experiment with parameter values](https://docs.cloud.google.com/gemini/platform/models/prompts/adjust-parameter-values). Gemini platform documentation.
