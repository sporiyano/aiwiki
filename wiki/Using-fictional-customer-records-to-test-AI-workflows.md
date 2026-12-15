# Using fictional customer records to test AI workflows

A fictional customer record can help a business test a drafting or reporting procedure without placing an actual customer's history in the test material. The record should represent the situations the procedure needs to handle. A useful test set might contain an ordinary order, a missing delivery date and a return that falls outside the standard policy.

Fictional records differ from records derived from real customers. Replacing a name with a code leaves the rest of the record connected to an actual person. A generated dataset based on real records can also reveal information about its source. Decide which approach the business has authorized before preparing material for an external service.

## Choose the purpose of the test

Start with the decision the test will support. A team evaluating a customer response procedure needs to know whether the assistant preserves policy conditions and flags missing evidence. It may not need a realistic distribution of customer ages, locations or purchasing histories.

A reporting test can have a different purpose. If a worksheet summarizes orders by status, the test needs records with the relevant statuses and a known total. It may also need duplicate identifiers and missing values. Define these requirements before constructing the records.

NIST describes de-identification as a set of techniques for limiting disclosure risks while preserving useful analysis. Its guidance emphasizes evaluating the purpose and risks of sharing data (Garfinkel et al., 2023). The publication addresses government datasets. A small business can apply the distinction between data usefulness and disclosure risk when selecting test material.

## Distinguish three kinds of material

A fictional example is written independently for a scenario. A test customer named Customer A can have a made-up order that was never placed. Keep the example sufficiently specific to exercise the procedure without copying a recognizable real incident.

A pseudonymized record comes from an actual record whose direct identifier has been replaced. A code can support an internal comparison, but other details may still identify the person. A separate mapping may also connect the code to the original record. Treat such material according to the business's approved information handling rules.

Synthetic data can be generated to resemble properties of a source dataset. The generation method and the information retained affect disclosure risk. A dataset labeled synthetic still needs assessment before release. Ask the responsible privacy owner to examine the method and intended audience.

| Material | Example | Review question |
|---|---|---|
| Fictional | Invented order with no real customer | Was it derived from a recognizable case? |
| Pseudonymized | Customer code replacing a real name | Can remaining fields identify the person? |
| Synthetic | Generated records modeled on source patterns | What source information could be disclosed? |

## Build a small fictional test set

Write the expected outcome for each test before entering the records. For a policy-based reply, identify the applicable policy version and the facts that establish eligibility. Include one case that requires a person to resolve an exception.

Use neutral identifiers such as TEST-01. Invent product names or use public fictional examples approved for training. Avoid real addresses, telephone numbers, account identifiers and personal histories. Check free-text fields for details copied from support notes.

A fictional return policy might permit standard items within thirty days of delivery, subject to a condition check. Test an item delivered ten days earlier with condition unknown. The expected response explains the need for the condition check and leaves approval pending.

Create a second case with no delivery date. Its expected result identifies the missing date and requests the approved verification step. A third case can describe a customized item excluded from the ordinary process. The expected action is escalation under the fictional policy.

Keep the source policy and expected decisions beside the records. A test without an expected result makes it difficult to distinguish a plausible response from a correct one. Record the date and owner of the test set.

## Prepare the working file

1. Open an approved blank workbook in the business's designated location.
2. Create columns for test identifier, scenario facts, applicable policy, expected result and review outcome.
3. Enter independently invented scenarios covering ordinary work and important exceptions.
4. Inspect the file for hidden sheets, comments, links and document properties before sharing.
5. Confirm the service and account are approved for the intended use.
6. Run the test with the permitted fields and record the resulting draft separately from the expected outcome.

Keep expected answers out of the assistant's input when the purpose is to evaluate whether it can identify the correct action. Supply the policy and case facts. A reviewer compares the output with the expected result afterward.

A test set may include deliberately conflicting facts. For example, the scenario can contain two delivery dates with different source labels. Define whether the procedure should request clarification or use a documented authoritative source. Avoid silently selecting whichever date produces a convenient answer.

## Evaluate the output

Check each test identifier and confirm that the assistant addressed every case. A response can contain the correct number of paragraphs while assigning one case's facts to another. Compare the specific facts and required action for each identifier.

Record an outcome such as accepted, corrected or failed. Describe the actual difference when a response fails. A missing condition and an invented refund promise require different corrections to the procedure.

A reusable request can ask the assistant to draft a reply using the supplied fictional policy and case facts. Require it to identify unresolved conditions and avoid promising an approval. Keep the expected results with the reviewer so the test does not merely repeat the supplied answer.

When a test fails, inspect the source first. An ambiguous fictional policy can make the expected result uncertain. Ask the policy owner to clarify the rule and update the test version. Preserve the earlier result so the change can be explained.

## Avoid copying identifiable incidents

A fictional story can remain recognizable if it reproduces a distinctive real event. Removing the customer's name may leave an unusual combination of location, date, product and complaint. Change the scenario independently or use a different example.

Suppose a business received a complaint about a rare custom order at its only rural branch. A test case retaining the branch, date and custom item could point to the customer. A safer training scenario can exercise the same policy condition using an invented product and a general timing rule.

Review attachments and metadata. A screenshot may include a browser tab with a customer name. A document can retain comments or tracked changes. Prepare a clean test file rather than assuming that visible redaction removes the underlying information.

If a realistic test truly requires source-derived records, ask the privacy owner to assess the proposed method and destination. Establish who may access the data, how long it will be retained and whether it can be submitted to the selected service. Keep the test pending while authorization is unresolved.

## Evaluate a dataset generated from real records

A generated dataset may preserve statistical patterns useful for evaluating a report. The business should identify which patterns are required. A test of an order-status summary may need counts and relationships between dates, but it may not need the actual distribution of customer locations.

Ask the data owner how the dataset was produced. Record the source, method, intended use and restrictions. Examine whether rare combinations or copied text could expose information about an individual. A qualified reviewer should assess risks that the business cannot evaluate internally.

Compare the generated records with the test requirements. A dataset that contains no partial deliveries cannot test a procedure's handling of partial deliveries. Add an independently fictional case where appropriate and label its origin in the test record.

Check logical relationships. An order marked delivered should have a delivery confirmation under the fictional rule. A return date preceding the order date can expose a generation error. Decide whether the inconsistency is an intentional negative test or a defect to correct.

## Separate test records from live operations

Keep test identifiers and files in a designated environment. A generated customer must not enter the live mailing list or trigger a payment workflow. Check connected application permissions before running the test.

If a tool can send messages, disable that capability for a drafting test or use an approved isolated test environment. A prompt asking the assistant not to send a message does not enforce the boundary. Confirm the actual destination and permissions with the system owner.

Record the test environment and date. A successful test using a disconnected chat window does not establish how a connected workflow behaves. Test the relevant configuration under the business's approved procedure.

When transferring a test to another service, review the service's data handling arrangements and applicable account controls. Fictional material may still contain confidential business procedures. Limit the working copy to what the test requires.

## Review the limits of the test

A small set can establish whether the procedure handles the cases examined. It cannot establish accuracy for every customer situation. Record the kinds of cases included and the situations that remain untested.

Consider a procedure that handles ordinary returns correctly but fails when a customer reports two items with different delivery dates. Add a case representing that condition. Define whether the response should treat each item separately under the applicable policy.

When measuring results, count outcomes by case type. A high overall acceptance rate can conceal failure on an important exception. Report the number of cases examined and the nature of failures alongside any percentage.

Compare the revised procedure against the same cases and a fresh set. Reusing only the cases that motivated a change can hide new problems. Keep a record of the prompt version, source policy and reviewer decisions.

## Maintain the test set

Assign an owner to review cases when policies, products or service settings change. Record the effective date of a policy change and identify which expected results need revision. Preserve earlier test versions according to the records procedure.

If a test case is discovered to contain real personal information, stop sharing it. Follow the business's incident procedure and notify the responsible owner through the approved channel. Record the location and exposure details without copying the information into a general log.

Review access to test files and remove obsolete copies according to policy. Keep the approved test set in a location that reviewers can find. Document any limitations on reuse with external services.

A useful test record connects the scenario, expected result, observed output and decision. It also identifies what the test cannot establish. That record gives the next reviewer evidence for deciding whether the procedure needs further testing.

## Work through a reporting test

A fictional repair business wants to check whether an assistant can explain a weekly job register. The register contains a job identifier, intake date, completion date and status. A completed job requires a recorded completion date. A job awaiting a part remains open under the fictional procedure.

Create five independent records. TEST-01 has a completed status and a completion date within the reporting week. TEST-02 is open and has no completion date. TEST-03 is awaiting a part. TEST-04 says completed but lacks a completion date. TEST-05 repeats an identifier already present in the sheet.

The reporting owner should establish how duplicates and incomplete records are handled. For this example, assume the owner excludes unresolved records from verified completion counts and reports them separately. The first three records then establish one completed job and two open jobs. The last two require investigation.

| Test record | Evidence | Expected handling |
|---|---|---|
| TEST-01 | Completion date in period | Count as completed |
| TEST-02 | Open, no completion date | Count as open |
| TEST-03 | Waiting for part | Count as open |
| TEST-04 | Completed, date missing | Hold for review |
| TEST-05 | Repeated identifier | Investigate duplicate |

Ask the assistant to describe the verified counts and list unresolved records. Supply the reporting period and the approved handling rule. Check that it does not describe all five rows as distinct jobs. The duplicate may refer to an existing job and cannot establish an additional one.

A draft that counts TEST-04 as completed has relied on the status without checking the required date. Revise the request to state the evidence requirement. Repeat the test and inspect every result. If the draft continues to miscount, use the spreadsheet calculation as the reporting source and restrict the assistant to describing verified totals.

Change one condition at a time when investigating a failure. For example, add the missing date to a copy of TEST-04 while leaving the other records unchanged. The expected result changes only if the date falls in the reporting period and the source rule permits the record. Document the changed test version.

## Test a customer response without real correspondence

A fictional retailer wants to evaluate replies to questions about collecting an order. Its approved example policy permits collection after the order is marked ready. A separate procedure covers orders that require identification at collection.

Prepare a fictional policy excerpt with its version and effective date. Give each case a neutral identifier. One order is ready and requires ordinary collection. Another is still being prepared. A third is ready but has an unresolved identity-check instruction.

The expected response for the first case explains the documented collection procedure. The second should avoid promising that collection is available. The third should preserve the required check and refer any uncertainty to staff. These outcomes depend on the fictional policy and should be replaced with the business's actual approved rules before use.

Ask the assistant for a response and a separate list of facts used. A reviewer checks the statements against the case facts and policy. If the response invents opening hours, remove the claim and determine whether the approved hours belong in the source packet.

A test can distinguish missing information from incorrect information. If the policy does not specify collection hours, the assistant should not supply a likely schedule. If the policy provides hours for a different location, the reviewer should identify the location mismatch.

Keep the test conversation separate from other tasks. An assistant may use context from an earlier exchange, depending on the service and settings. Start a clean test session where the product supports it and record relevant settings. Check whether the same result can be reproduced with the documented inputs.

## Assess resemblance and disclosure risk

An independently invented record can still resemble a real person by coincidence. Review the combination of attributes and avoid adding unnecessary detail. A test for a missing order date rarely needs a precise home address or an unusual personal history.

For source-derived datasets, ask the privacy owner which attributes could be combined with outside information. A date, location and rare purchase can identify a person even after names are removed. The relevant risk depends on who receives the data and what other information they can obtain.

NIST's discussion of de-identification includes decisions about the sharing model and governance (Garfinkel et al., 2023). A restricted internal test and a publicly downloadable dataset create different exposure conditions. Record the proposed audience and access controls with the assessment.

A dataset generated from real records can include rare patterns that closely resemble source records. Ask the responsible specialist to evaluate the generation method and disclosure risk. Avoid treating a vendor's synthetic label as a guarantee of anonymity.

Where the test needs only a few logical cases, independently invented records can avoid the need to reproduce real statistical distributions. When the question concerns population-level behavior, a small fictional set may be inadequate. Document that limitation and seek an approved evaluation method.

## Record test coverage

A coverage register lists the conditions the test set exercises. For a response workflow, include missing source facts, conflicting dates, an exception policy and an unapproved commitment. Identify the expected response for each condition and the source supporting it.

Map each case to one or more conditions. A case with several problems can reveal interaction between them, but a failure may be difficult to diagnose. Begin with isolated conditions and add combined cases after the basic behavior is understood.

Assign an owner to each expected result. A policy owner can confirm the correct handling of an exception. A reporting owner can verify the expected total. Record unresolved questions instead of treating an assistant's answer as the answer key.

When a test fails, retain the exact input version and observed output in the approved location. Identify whether the source, instructions, permissions or output caused the problem. Change the relevant part and repeat the affected cases.

A passing result applies to the configuration tested. Record the service, relevant settings and date. If the business changes the model or connects another application, review whether the earlier result remains applicable.

## Handle a test that needs realistic distributions

Some reporting questions depend on the distribution of values. A test of a scheduling summary may need busy and quiet periods, cancellations and a range of appointment lengths. A handful of identical records cannot represent those conditions.

Ask the business owner which distributions matter and how they can be estimated safely. An approved aggregate may provide enough information to create independent fictional records. Review whether the aggregate itself could disclose information about a small group.

Document the assumptions used to create the records. If the team assumes that ten fictional appointments last thirty minutes each, the resulting five hours are an example. The figure does not establish the actual workload of the business.

Test edge cases separately from typical cases. A rare appointment longer than the available shift can expose a scheduling error. A test set containing only average durations may miss it.

Record the limitations of the generated data. If the test does not model cancellations or changes in staff availability, state that scope. The business can decide whether further approved testing is necessary before relying on the workflow.

## Review costs and retention

Record the time spent preparing cases, running tests and checking outputs. A reusable test set can reduce repeated preparation, but it needs maintenance when policies change. Compare the effort with the value of identifying errors before deployment.

Check service usage and account limits before submitting a large test set. Use a small representative set for initial checks. A test involving connected applications may also require an isolated environment and separate administrative work.

Store test cases in an approved location. Identify who can edit expected results and who can approve a release. An unnoticed change to the answer key can make a failing procedure appear successful.

Retain the results according to the business's records policy. Remove unnecessary working copies through the approved process. Keep links to restricted evidence where a reviewer needs to investigate an issue without distributing the underlying records.

## Compare two test designs

A business evaluating a search over policy documents can test whether the assistant locates the correct passage. Create a fictional policy with an ordinary rule and an exception. Give the rule a version and effective date. Prepare a question whose answer depends on the exception.

A second test can include an obsolete policy with a conflicting rule. Label the versions and specify which applies to the fictional transaction. The reviewer checks the cited passage and the explanation of applicability.

For each test, record the expected source location and the observed citation. A correct answer with a citation to an unrelated passage remains a failed evidence check. Correct the retrieval or source selection procedure before expanding the test to real documents.

Keep the test record independent of the assistant's output. A reviewer should be able to reproduce the expected decision from the policy and case facts. Where the policy leaves a judgment to staff, the expected result should identify that judgment as unresolved.

## See also

- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)
- [Designing human approval gates](Approval-gates-for-AI-workflows.md)

## References

Garfinkel, S., Guttman, B., Near, J., Dajani, A., & Singer, P. (2023). *De-identifying government datasets: Techniques and governance* (NIST SP 800-188). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-188
