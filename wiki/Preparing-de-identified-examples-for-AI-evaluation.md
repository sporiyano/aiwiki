# Preparing de-identified examples for AI evaluation

A business wants to evaluate an AI assistant on service messages. The original messages contain names, contact details and descriptions of unusual incidents. The team needs realistic test cases while limiting disclosure of information about customers. Removing a name can reduce exposure, but other details can still identify a person when combined with outside information.

This article describes a controlled preparation and review process. Follow the organization's privacy and data handling requirements. Obtain authorization from the data owner before using production records. Consult the privacy owner about the intended recipient, purpose and acceptable disclosure risk.

## Start with the evaluation task

Define what the test needs to measure. A category classifier may need the issue description and the expected category. It may have no need for the customer's name, account number or exact address.

List the fields in the source and mark which are necessary for the test. Ask whether a fictional case can represent the same business rule. A constructed example can exercise a missing delivery or duplicate charge without copying a real customer's message.

If real records are necessary, document why. Identify the approved environment, authorized reviewers and retention period. Record whether the prepared data will remain internal or be sent to an external provider.

NIST SP 800-188 discusses de-identification techniques and governance in the context of government datasets. Its distinctions between identifiers and other potentially identifying information are useful when planning a review. Apply the organization's own requirements to the business dataset.

## Identify direct and indirect identifiers

Direct identifiers can include a person's name, email address or account number. Search structured fields and free text. A message may contain a phone number inside a quoted conversation or a signature.

Indirect identifiers can include a precise date, location, job role or unusual event. Each field may be ordinary in isolation. A combination can identify a person within a small group. Ask the privacy owner which combinations need review for the intended release.

Inspect attachments and metadata. A document may contain author information, comments or an embedded image of a form. Exported filenames can include customer identifiers. Review the actual output files as well as the visible text.

Record the source fields, proposed transformation and reason. Avoid putting original identifiers in the general review log. Keep any mapping required for authorized work in the restricted location.

## Choose transformations

Remove fields that are unnecessary for the test. Replace a needed identifier with a fictional token when the relationship between records must be preserved. Use a consistent replacement within the approved scope so two messages about the same fictional order remain linked.

A replacement token can still be linked to a person through a retained mapping. Treat that mapping as sensitive and restrict access. The privacy owner should determine how to classify the resulting data and whether the intended use is permitted.

Generalize details when precision is unnecessary. A month may be sufficient for a test that groups messages by month. A broad region may replace a street address when the task concerns regional routing. Verify that the change preserves the feature being evaluated.

Review free text manually where automated detection is uncertain. A rare event or a distinctive quotation may remain recognizable after names are replaced. Consider constructing a new fictional example for that case.

## Verify the prepared dataset

Use an approved inspection process to check structured fields, message text and attachments. Look for original identifiers and unexpected values. Check filenames and export metadata before sharing the package.

Have a reviewer examine representative cases against the transformation rules. Include long threads, unusual locations and records with free-form signatures. Record the sample selection and the types of issues found.

Test whether the prepared cases still support the intended evaluation. If the task depends on the order of events, a date transformation must preserve that order. Ask the evaluation owner to verify the expected labels after transformation.

Keep the original and prepared data in their approved locations. Record the transformation version and reviewer. Do not send the source records to the model provider merely to ask whether they contain sensitive information.

## Approve the intended release

Give the privacy owner the prepared dataset reference, intended recipient, purpose and controls. Record the decision and any conditions. An internal evaluation and a public example can have different disclosure risks.

Review the provider's data handling terms and the organization's approved service configuration. Confirm retention and access arrangements through the responsible owner. Record the approved destination and any restrictions on onward sharing.

After approval, transfer the exact reviewed version through the authorized channel. Verify the destination and record the transfer reference. A later export needs its own check when source fields or transformations change.

When the evaluation ends, follow the approved retention and disposal process. Include derived files and temporary exports in the inventory. Record completion or the reason a copy must be retained.

## Transform a fictional service thread

Consider three fictional messages about an order. The first contains an order number, the second reports a delay and the third asks for a refund. The evaluation concerns whether a classifier distinguishes delivery questions from refund requests.

Replace the order number with a fictional reference shared by the three messages. Remove names and contact details. Keep the order of messages because the classification depends on which request is current. Record the transformation rule and check each resulting message.

Suppose the second message mentions a rare event at a specific workplace on a precise date. The combination may identify the customer to someone familiar with the event. Rewrite the context as a generic delivery delay if that preserves the evaluation objective. Ask the evaluation owner to verify the expected label.

The third message quotes a prior email containing a signature. Remove the signature from the quoted text as well. Inspect the export for metadata and attachment names. A sanitized message body cannot compensate for an identifying filename.

If the original wording is essential to evaluating a language issue, consult the privacy owner about a controlled review environment. Document the permitted access and retention period. Record any restrictions on copying or external model calls.

## Review linkage across records

A consistent token can preserve useful relationships between messages. It can also allow a recipient to connect records. Review whether the recipient needs those connections and whether the token is used in other datasets.

For a test limited to one conversation, use a token scoped to that conversation where the approved design permits it. If the evaluation measures repeat contacts across conversations, document why a wider linkage is needed. Restrict the mapping and avoid exposing the original identifier.

Check that two different customers do not receive the same replacement token. A collision can combine unrelated histories and change the expected classification. Compare counts and relationships in the prepared dataset using an authorized validation process.

If the team retains a mapping, document who can access it and when it will be removed. Deleting a mapping does not automatically establish that the remaining data cannot identify someone. The privacy owner should assess residual risk.

## Examine combinations of attributes

A dataset may contain age band, region and job role. A rare combination can distinguish one person from the rest of the sample. Review the combinations relevant to the intended recipient and available outside information.

Suppose a test has ten records from a small branch and one describes a unique role. Generalizing the branch or role may reduce the specificity. Verify that the broader categories still support the task. If the task needs the exact role, consider a fictional scenario or a restricted environment.

A frequency check can identify rare combinations in the prepared data. Record which fields were examined and the threshold approved for review. Such a check does not cover every possible source of outside information.

Review free text separately. An unusual phrase can be searchable even when the structured fields have been generalized. Replace unnecessary quotations with newly written examples and have the evaluation owner review the meaning.

## Preserve evaluation validity

A transformation can change the difficulty of a test. Replacing every ambiguous sentence with a clear template can make the prepared set easier than the production workload. Record which features were preserved and which were changed.

Create expected labels after transformation. A message that originally depended on a location may lose its category when the location is removed. Ask the label owner to review the prepared version independently.

Compare the distribution of approved task categories before and after preparation using authorized aggregate counts. Record changes and their causes. Do not expose small groups in a broad report when the privacy owner has restricted them.

Keep a separate set of constructed edge cases for unusual conditions. Label them as fictional and document the rule they test. A constructed case can exercise a rare condition without reproducing a real person's history.

## Review the transfer package

Before transfer, enumerate the files in the package. Inspect tables, documents, filenames and any readme material. Check that the package contains the approved version and excludes working copies.

Record the destination and recipient. Verify the recipient's access through the approved sharing process. If the package is intended for a model provider, check the service configuration and applicable handling terms with the responsible owner.

Use the organization's approved transfer method. Record the transfer reference and the version received. If a correction is needed, withdraw or replace the earlier package through the established process and document the outcome.

Maintain a record of any copies created during review. Temporary files can contain original data even when the final package has been transformed. Follow the approved disposal procedure for those files.

## Choose between synthetic and transformed examples

A synthetic example can be written from a business rule without copying a source record. Describe the rule and create fictional values that exercise it. For example, a delivery question can refer to a fictional order whose promised date has passed.

Review the example for realism with the service owner. If the task requires understanding an ambiguous message, include a plausible ambiguity. An overly regular set of templates may give a misleading impression of model performance.

A generated dataset can also reproduce details from source material when the generation process uses real records. Review how it was created and what inputs the generator received. Ask the privacy owner to assess the intended release. The label synthetic alone does not establish an acceptable risk.

For each case, record whether it was constructed, transformed or retained under an approved exception. Keep this provenance separate from the material provided to an external evaluator when it could reveal sensitive information.

## Review a prepared spreadsheet

Suppose a workbook has a visible sheet of transformed messages and a hidden sheet containing original identifiers. Inspect all sheets, comments, named ranges and external links using the approved document review process. A visible-sheet export can differ from the full workbook.

Check formulas that refer to source data. An output may display a fictional token while the formula or connection retains an original file path. Remove unnecessary connections through the approved preparation process and verify the exported package.

Inspect document properties and embedded objects. A chart can retain underlying data that is more detailed than the displayed values. Ask the document owner to review the exported artifact with the intended recipient's access in mind.

For a CSV export, verify the selected columns and row count. Check quoting and multiline fields so a signature or appended note has not shifted into another column. Review the actual file that will be transferred.

## Assess residual risk

Document the intended audience and what auxiliary information it may possess. An internal colleague can know details about a branch that an outside recipient does not. The risk assessment should consider the context of the release.

A record with a rare job role and an exact event date can be distinctive. Consider broader categories or a constructed example. Ask whether the resulting loss of detail changes the usefulness of the evaluation.

For a small dataset, review unusual cases individually under the approved process. For a larger dataset, combine automated checks with a documented review strategy. Record the scope of the checks and unresolved concerns.

Refer the release decision to the authorized privacy owner. Where the risk cannot be reduced adequately, use a restricted environment or a different evaluation design. Record the decision and the conditions for reconsideration.

## Handle a discovered identifier

If a reviewer finds an original email address in a prepared package, stop the planned transfer. Record the affected file and field in the restricted review location. Determine whether the same transformation missed other records.

Correct the preparation rule and regenerate the package from the approved source. Recheck the full affected scope and have the reviewer verify the revised output. Retain the incident or change reference without copying the address into a general ticket.

If the package was already shared, follow the organization's privacy incident process. Notify the authorized owner and preserve transfer evidence. The owner can determine the required containment and notification actions.

## Maintain a reproducible preparation record

Record the source reference, transformation rules, tool version and output reference. Include the counts of input and output records and the reasons for exclusions. Store sensitive mapping details only where the approved process requires them.

Have the evaluation owner confirm that the prepared cases still measure the intended task. Record changes to labels and the reasons for those changes. Keep the privacy approval separate from the evaluation result.

For subsequent releases, compare the source schema and preparation rules with the approved versions. A new free-text field can contain information the earlier process never examined. Review new fields before including them in a transfer.

## Review the evaluation package as a recipient

Ask an authorized reviewer to inspect the prepared package without access to the original mapping. The reviewer should be able to understand the task and identify the expected result. Record any missing context that makes the example ambiguous.

Suppose the test asks whether a message concerns a late delivery. The transformed text says only that an item did not arrive. If the policy distinguishes late deliveries from items never shipped, the example may lack the fact needed to assign a label.

Add a fictional detail that represents the approved test condition. Have the evaluation owner review the label again. Record that the case was constructed from a rule and identify the rule's version.

Check the package's accompanying instructions. A readme can inadvertently contain an original filename or a description of a rare incident. Review it with the same care as the dataset. Include only the information needed to run and interpret the evaluation.

## Compare the release with its approval

Before sharing, compare the package identifier and file list with the approved record. Verify that the recipient, purpose and retention conditions still match. A new recipient or changed purpose can require another review.

For an internal team, confirm that access is limited to the approved group. For an external service, verify the configured account and destination with the service owner. Record the approved transfer reference without exposing credentials.

If a reviewer requests additional fields, document why they are needed. Assess the proposed fields and their combinations with the existing data. Obtain the appropriate approval before sending an expanded package.

After the evaluation, record which copies were retained and which were disposed of under the organization's process. Include copies held by a provider where the agreement requires confirmation. Refer unresolved retention questions to the privacy owner.

## Review a change in the source schema

A new export may include a field called agent_notes. The field can contain information entered for internal use. A preparation script that copies every unrecognized column can include that field without review.

Compare the source schema with the approved field list. Route unexpected fields for review and keep them out of the transfer until the owner decides how to handle them. Test the preparation process with a fictional note containing an identifier.

Verify the generated package and update the transformation version if the approved rules change. Record the test result and repeat the release check. Preserve the prior rules so earlier packages can be interpreted.

## Review the residual disclosure decision

For a proposed public example, consider what someone could learn by combining the example with information already available elsewhere. An incident date and a distinctive description may identify the person involved. Ask the privacy owner whether the example should be rewritten from the business rule.

Record the reason for retaining any detailed attribute. If a test requires exact timing, consider a fictional timeline that preserves the intervals. Check the expected outcome with the evaluation owner after changing the dates.

A release decision should identify the specific package and recipient. A decision for an internal group does not automatically cover a public repository. Keep the approved version reference with the transfer record.

When a test result identifies a rare case, review whether the report itself exposes the underlying details. Share aggregate findings at the level approved for the audience. Keep case-level evidence in the controlled evaluation location.

## Verify the final artifact

Open the exported package using the approved review environment. Compare its file list and record counts with the release record. Inspect a sample of rendered values and verify that no source files were accidentally included.

Record the reviewer, date and output reference. If the package is regenerated, repeat the relevant checks and obtain the required approval for the new version. Retain the previous decision with the version it covered.

## Test a replacement rule

Create fictional source rows that contain a repeated account reference and a free-text signature. Run the preparation process in the approved test environment. Verify that the account reference is consistently replaced within the permitted scope and that the signature is removed.

Add a second account whose original reference resembles the first. Check that the replacement process assigns distinct tokens. Compare the relationships and record counts with the expected test results.

Inspect the exported file after the transformation. A correct intermediate table can still be followed by an export that includes an unwanted column. Check the final package with the same rules used for the release review.

Record the test version and outcome. When the transformation changes, repeat the cases and investigate any difference before preparing another transfer.

Before approving a corrected package, compare its contents with the approved field list and record count. Check that the old package is handled under the retention and withdrawal procedure. Record the new transfer reference and reviewer.

If the prepared data is shared with a second team, review that transfer separately. Verify the new team's purpose and access. Record the decision before granting access to the package.

## See also

## References

- National Institute of Standards and Technology. (2023). [De-identifying government datasets: Techniques and governance](https://csrc.nist.gov/pubs/sp/800/188/final). NIST SP 800-188.