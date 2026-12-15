# Testing prompt changes before release

A business maintains a prompt that turns service notes into draft instructions. An editor changes the prompt to make the output shorter. The new draft reads well, but a test reveals that it omits a required approval step. Prompt changes can alter behavior across many examples. A release review should identify the affected workflow, compare the old and new versions and record the evidence behind the decision.

## Version the complete configuration

Save the prompt with a stable identifier and version. Record the model, relevant generation settings, source documents and any tools the workflow can use. A prompt text alone may not reproduce the behavior if the application supplies additional context.

Identify the owner of the business rules and the person authorized to release a change. Record the intended scope of the workflow. A draft reviewed by an employee has different consequences from text sent directly to a customer.

Keep source policy versions alongside the test configuration. If the approval policy changes at the same time as the prompt, record both changes. A different result may reflect the new policy rather than an improvement in the prompt.

Use the team's approved version control process. Remove secrets and confidential customer information from test fixtures. Store sensitive evidence in the authorized location and use restricted references where needed.

## Define the regression cases

Select cases that represent normal work, exceptions and missing information. Include a case that exposed the problem motivating the change. Ask the process owner to verify the expected behavior for each case before testing.

For a service instruction, the expected result may require an approval step, a contact route and a clear condition for stopping work. Record those requirements separately. A response can use different wording while preserving the required meaning.

Include a case where the source does not establish the answer. The expected behavior may be to ask for clarification. A model that supplies a confident guess should fail that case even if the guess sounds reasonable.

Assign each case a stable identifier. Record the input, source version, expected behavior and reason for including it. Keep development examples separate from a set reserved for the release review.

## Choose checks that match the task

Some properties can be checked automatically. A structured response may need to parse successfully and contain required fields. A source reference can be checked against the approved collection. Define the exact rule and test the checker with known passing and failing examples.

Other properties need judgment. A response may mention approval while incorrectly saying it was granted. Ask a reviewer to compare the meaning with the source. Record the reviewer and the reason for the decision.

Define critical failures before running the evaluation. An invented payment approval may make a response unacceptable regardless of its style. Record critical failures separately from minor wording issues. Ask the release owner to approve the rule for handling them.

Do not use a single similarity score as a substitute for the requirements. Two responses can share most words while differing in a negation. A correct paraphrase may share few words with the reference. Review the measure in the context of the task.

## Run the comparison

Use the approved test environment and the same cases for the baseline and candidate configurations. Record the execution date, model identifier and available settings. Preserve each raw response in the approved test record.

If the service can return different responses on repeated requests, run the repetitions specified in the test plan. Keep each attempt linked to its case. A successful retry should not erase the original failure.

Record errors and incomplete responses separately. A timeout may mean that the service processed the request without returning a usable result. Follow the approved retry policy and document the uncertainty. Avoid unlimited retries that hide failures and increase usage.

Compare the results by case. Identify cases that improved, cases that regressed and cases that remained unchanged under the review rules. Examine the actual responses for material differences. A better overall count can coexist with a new critical failure.

## Review a concrete change

Suppose a fictional service policy requires a manager to approve replacement parts over two hundred dollars. A test case asks how to handle a part priced at two hundred thirty dollars. The baseline says to obtain approval before ordering. The candidate says to order the part immediately.

The candidate fails the approval requirement. Record the source passage, the incorrect statement and the reviewer decision. Ask the prompt owner to examine why the shorter instruction lost the condition. A revised candidate should be tested against the original case and other approval boundaries.

Include a case at exactly two hundred dollars. The wording over two hundred has a different boundary from at least two hundred. Ask the policy owner to confirm the intended rule. Record the approved interpretation and use it consistently in the test key.

Also test a message without a price. The assistant should request the missing value if the policy requires it to determine approval. Check that the candidate does not infer the amount from a similar prior example.

## Connect checks to the release process

GitHub documents continuous integration workflows that build and test changes in a repository. A team can include approved prompt tests in its existing review process. Ask the repository owner how the checks are triggered and which results are required for release.

Keep credentials in the approved secret mechanism. Use a test account with the minimum permissions needed for the evaluation. Do not expose production customer data to a workflow merely because the repository can run tests.

Record the exact commit and configuration tested. If the prompt changes after the evaluation, the earlier result does not cover the new version. Require the appropriate checks on the final candidate under the team's release rules.

Keep test outputs in the approved location with access controls. GitHub documents workflow artifacts for retaining files produced during a run. Ask the owner to confirm retention and access settings before storing evaluation records. Remove sensitive prompt content from broadly accessible logs.

## Handle a failed check

Inspect the failure category. A schema error, a service outage and an incorrect business decision need different responses. Record the source evidence and the person responsible for investigation. Keep the candidate out of release until the applicable approval conditions are met.

If a check itself is wrong, correct the test through the normal review process. Preserve the previous expected result and explain the change. Rerun both the baseline and candidate where the revised rule affects their comparison.

If a model service changes independently of the prompt, record the available version information. A moving model alias can complicate reproduction. Ask the service owner to assess the affected cases and decide whether the release needs another evaluation.

## Approve and monitor

Prepare a decision record with the tested commit, case counts and material failures. Include limitations such as cases not run or a model version that could not be pinned. Ask the authorized owner to approve, reject or request further work.

For an approved release, verify that the deployed configuration matches the reviewed version. Record the deployment identifier and check a permitted sample of real workflow outcomes. Follow the organization's data handling rules when inspecting production records.

Define a rollback route before release. Identify the previously approved configuration and the person authorized to restore it. Test the procedure in an approved environment where practical. Record any source-policy changes that make the earlier prompt unsuitable for reuse.

## Build a test record

For each case, store the identifier, input reference, expected requirements and the source version. Give the test an owner who can clarify the business rule. Use a fictional source when the original contains information that cannot be placed in the test repository.

A case can require several independent checks. For a service instruction, the output must identify the correct contact, preserve the approval threshold and avoid claiming that approval has occurred. Record each requirement and its result. A response that satisfies two of three checks still fails if the missing requirement is critical.

Create a result record for each configuration and attempt. Include the raw output reference, completion status and reviewer findings. Keep machine checks separate from human judgments. A parser may establish that a field exists while the reviewer establishes whether its value is correct.

Record the selection method for the test set. A set assembled from known failures is valuable for regression detection. It does not estimate the frequency of those failures in routine work. Include a separate representative sample when the release decision needs an estimate of ordinary performance.

## Write deterministic checks where possible

If a workflow returns a structured status, check it against the approved list of statuses. Test an unknown value and a missing field. Check that the application routes both according to the documented exception rule. The model's ability to produce valid structure does not establish that the business decision is correct.

For source references, check that the identifier exists in the approved collection and points to the expected version. Then review whether the cited passage supports the claim. An existing source identifier can still be attached to an unsupported statement.

For a numeric calculation, compute the expected value independently from the test input. Compare the generated value using the approved rounding rule. Include a boundary case and a missing input. If the business rule requires a request for clarification, an invented number should fail.

Avoid brittle checks that require a particular sentence when several phrasings are acceptable. Use exact matching for fields whose values must be exact. Route semantic requirements to a reviewer or an approved evaluation method with documented limitations.

## Compare results by case

Suppose a fictional set contains twenty cases. The baseline passes sixteen and the candidate passes eighteen. Inspect the pairwise outcomes. If the candidate fixes three cases but introduces one failure, the net gain is two. Record the new failure and its severity before recommending release.

A case may pass in one attempt and fail in another. Keep the attempt-level results and apply the test plan's rule for summarizing them. If the plan requires all repeated attempts to pass a critical check, one successful retry cannot replace the failed observation.

Report the number of cases and the number of attempts separately. A test of twenty cases with three attempts each has sixty responses, but it still covers twenty distinct scenarios. A reviewer should be able to see whether failures cluster around one input.

For a change to a policy document, update the expected results only after the policy owner confirms the new rule. Record the effective date. Preserve the old key with the old source version so a later review can reproduce the earlier result.

## Review test infrastructure changes

A test runner can change independently of the prompt. An update to a parser, retrieval component or model client can alter results. Record the runner version and dependencies used in each evaluation. Check whether the change affects how inputs or outputs are handled.

Test the runner with a known passing fixture and a known failing fixture. If both are reported as passing, the evaluation cannot support a release decision. Correct the runner and repeat the affected tests. Preserve the failed infrastructure check with the incident record.

A missing result must not be counted as a pass. Configure the reporting process to distinguish skipped, failed and completed cases. Ask the repository owner to confirm how required checks are represented in the release interface.

## Handle a change in model availability

A provider may retire a model or change the available configuration. Record the service notice and the affected workflows. Ask the service owner to identify an approved replacement and the date by which a decision is needed. Keep the replacement evaluation separate from a prompt-only comparison.

When the old model is unavailable, a fresh baseline run may be impossible. Use retained prior results where appropriate and state the limitation. Differences in source data, time and service configuration can affect the comparison. Ask the release owner to assess the remaining uncertainty.

Check the rollback plan against actual availability. A retired model may no longer be a viable fallback. Identify an approved manual process or another tested configuration. Record the decision and verify the fallback before relying on it.

## Review a failed release

If a candidate fails, preserve the exact configuration and the relevant test evidence. Identify whether the problem is in the prompt, source material, application or evaluation. Assign an owner to investigate. Avoid changing several components without recording which change is being tested.

For a source error, ask the policy owner to correct the source through its normal approval process. Update the test key and rerun affected cases. For a prompt error, create a new candidate version. Compare it with the baseline and the failed candidate where that comparison is useful.

Keep release decisions tied to the version actually tested. An editor who changes the prompt after approval creates a new candidate under the team's change rules. Record the required review and verify the deployed version after release.

## Maintain the regression set

Review cases when the workflow changes. Retire cases for obsolete policies with a recorded reason and add cases for new requirements. Avoid deleting a difficult case solely because it fails. A retired case should retain its history and the decision that removed it.

Ask a colleague to reproduce a sample using the stored configuration and test instructions. Have them trace a result to the source rule. If the result differs, record the environment and investigate the discrepancy before changing the acceptance criteria.

Set a review date for the test set. Include the owner responsible for checking source freshness and the person who handles failed checks. Keep the review record with the release procedure so a future editor knows when another evaluation is required.

## Review the integration boundary

A repository workflow may run on changes from contributors who do not have access to production credentials. Ask the repository owner which events can start the evaluation and which permissions the runner receives. Use a designated test environment for model calls. Do not give untrusted changes access to production secrets.

Separate checks that can run without external service access from checks that need an approved model account. The first group can validate fixture formats and deterministic rules. The second group may require a controlled approval and a usage budget. Record which checks ran and which remain pending.

Inspect the workflow result for skipped jobs. A green summary can be misleading if the evaluation job never ran. Ask the repository owner to verify that the required release checks correspond to the intended candidate. Test a deliberate failure in the approved environment and confirm that the release process responds as documented.

For an artifact containing test results, include the commit and evaluation identifier. Limit access according to the sensitivity of the content. A report with private source text may need a restricted store and a sanitized summary in the repository. Ask the owner to confirm the retention period.

## Investigate an unexpected regression

Start with the failed requirement and the source version. Compare the exact inputs sent to the baseline and candidate. A changed retrieval result can explain a missing instruction even when the prompt itself is unchanged. Record the differences before attributing the failure to the prompt.

Check the application logs using authorized access. Identify whether the response completed and whether the expected source reached the model. Keep sensitive content in the approved diagnostic location. Ask the responsible developer to resolve any missing evidence.

If the issue is intermittent, repeat the approved case under documented conditions. Preserve every attempt. A later successful response can help characterize the failure without removing the original result. Ask the release owner whether the observed frequency and consequence are acceptable under the established criteria.

For a correction, create a new candidate and rerun the affected checks. Include related cases where the change could alter behavior. Record the result and the decision. Do not overwrite the failed candidate's history when a later version passes.

## Prepare the approval handoff

Give the approver a concise summary of the changed behavior, tested scope and remaining risks. Link to the source definitions and detailed results. Include the exact candidate identifier. If the evaluation used a different model configuration from production, explain the difference and the checks still required.

After deployment, verify the active configuration through the approved operational interface. Compare it with the approved identifier. If the values differ, notify the release owner and follow the documented change procedure. Record the verification time and outcome.

Schedule a review of the first permitted sample of production results. Check whether the original regression reappeared and whether new error types emerged. Keep the sample method and period with the findings. A release test provides evidence about its cases; ongoing review examines the deployed workflow.

## Review acceptance thresholds

Set acceptance criteria with the workflow owner before testing. A threshold can specify the required checks for each case and the treatment of critical failures. Document any permitted exception and who may approve it. Avoid relaxing the threshold after seeing a disappointing result without recording the decision and its rationale.

A test report should show which criteria were met, which failed and which could not be evaluated. An unavailable source can make a case inconclusive. Record the missing evidence and assign a follow-up. A release owner can then decide whether the unverified scope must remain disabled.

For a small pilot, limit the candidate to the approved users and task types. Record the pilot end date and the review procedure. Check that the deployed configuration enforces the agreed scope. Expand only through the normal approval process after reviewing the pilot evidence.

## Check the approval boundary

A test can pass while the release record refers to another commit. Compare the candidate identifier in the test result with the identifier in the approval request. If a later commit changes the prompt or its dependencies, repeat the required checks on that commit.

For a release containing several changes, identify the complete configuration that will be deployed. Review the prompt, source policy and application settings together. Record the approval against that version. After deployment, compare the active configuration with the approved record and investigate any mismatch.

Keep a dated list of exceptions approved by the release owner. Include their scope, expiration and follow-up owner. An expired exception should trigger another decision before the affected workflow continues under that exception.

Ask the release owner to confirm that the active version and the recorded approval agree before closing the release review.

## See also

- [Comparing AI assistants with a blinded review](Comparing-AI-assistants-with-a-blinded-review.md)

## References

- GitHub. (n.d.). [Continuous integration](https://docs.github.com/en/actions/get-started/continuous-integration). GitHub Docs.
- GitHub. (n.d.). [Storing workflow data as artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts). GitHub Docs.
