# Keeping an AI knowledge base aligned with policy versions

A support team uses a search-assisted assistant to answer questions about returns. The knowledge base contains an old policy and its replacement. Both discuss the same subject, so a search can retrieve either. An answer can cite a real document and still apply a rule that was not effective for the customer's transaction.

This procedure uses a fictional support policy. Work with the document owners and the approved retrieval environment. Record which source versions are indexed and which versions the assistant is allowed to use. The business owner determines the policy's effective dates and transition rules.

## Inventory the source documents

Identify the authoritative location for each policy. Record its owner, document identifier, version, approval date and effective period. A working draft and an approved policy may have similar titles. Exclude drafts from the production collection under the team's publishing process.

Distinguish approval date from effective date. A policy approved in November may take effect in January. The assistant needs the relevant business date when selecting the applicable rule.

Record the document's scope. A policy may apply only to one region, product line or customer agreement. Capture those conditions as approved metadata where the retrieval system supports it.

Identify superseded versions and the cases in which they still apply. A return requested today may concern a purchase made under an earlier policy. Retain historical versions in an approved location and document the selection rule.

## Review indexing

The retrieval system converts source material into a searchable representation. Some systems split documents into passages and index them for semantic search. A passage can lose context when a condition appears in a preceding heading or following paragraph.

Inspect the indexed text for a representative policy. Check that headings, tables and footnotes remain associated with the rules they qualify. A threshold in a table can be misread if the extracted text loses the column labels.

Record the source identifier and version with each searchable item where supported. Verify that a retrieved passage can be traced back to the approved document. Check how the system represents effective dates and scope metadata.

OpenAI's retrieval documentation describes semantic search over indexed files and the use of vector stores. The exact filtering and indexing options depend on the service configuration. Review the documentation for the deployed interface before relying on a filter.

## Test version selection

Create fictional questions with transaction dates on either side of a policy change. For each question, record the expected policy version and relevant section. Include a case with no transaction date and a case outside the policy's region.

Run the approved retrieval test. Inspect the returned passages and their source references before reviewing the generated answer. If the wrong version appears, determine whether the index contains stale content or the selection rule is incomplete.

A question about a purchase made before the change may require the older rule. Confirm the transition with the policy owner. If the date is missing, the assistant may need to ask for it or route the question to a person.

Check that the answer follows the retrieved rule and cites the applicable source. A citation to the right document does not establish that the answer interpreted the exception correctly.

## Release an updated policy

Prepare the approved document and metadata in a controlled staging collection. Record the version and the intended effective time. Verify that ingestion completed and inspect representative passages.

Run the version-selection cases against the staged collection. Review answers for the old and new periods. Include an exception that remains unchanged across versions.

Coordinate the release with the policy owner. Use the team's approved process to activate the new version and preserve the historical access needed for earlier transactions. Record the deployment reference and verify the production retrieval path.

Maintain a rollback or fallback procedure for an indexing failure. If the collection is incomplete, route affected questions to the approved manual process. Record the last verified collection version.

## Model the policy timeline

Consider a fictional retailer with a 30-day return period for purchases before January and a 45-day period for purchases from January onward. The policy owner has approved that transition rule. The relevant date is the purchase date, not the date the customer asks the question.

Create a record for each version with its effective interval and scope. Use an inclusive start and an exclusive end if that is the approved convention. Record the time zone or date convention when the boundary depends on a timestamp.

For a purchase on December 31, select the earlier version. For a purchase on January 1, select the newer version. Verify the rule for a customer with several purchases. The assistant needs the date of the particular transaction being discussed.

If the policy changes in the middle of a day, confirm how the source system represents the effective time. A date without a time may be insufficient to choose a version. Route an ambiguous case to the approved review path.

Record exceptions separately when they have different effective periods. A special product policy may override the general return rule. Ask the owner to define precedence and test a transaction that qualifies for both.

## Separate access from applicability

A document can be applicable to a transaction and still be restricted to a particular team. Apply the user's authorization before returning source passages. A request that names a restricted policy does not establish permission to read it.

Check the access rules for the index and the source repository. A retrieval service may hold copied text after a source permission changes. Determine how the system propagates changes and what happens while an update is pending.

Use authorized test identities to verify that a user can retrieve permitted policies and cannot retrieve restricted material. Record the expected and observed source references. Review answer citations as well as the retrieved passages.

If a document is withdrawn for an access reason, follow the organization's removal and incident procedures. Verify that the relevant index and caches no longer expose the content to the affected audience. Record the actual scope of the check.

Keep permission tests separate from date-selection tests. A valid historical policy may remain available to an authorized reviewer while being inappropriate for an ordinary customer response.

## Inspect retrieval evidence

For each test question, capture the retrieved passage references and version metadata under the approved logging policy. Review the text returned to the model. A passage may mention a threshold while omitting the paragraph that limits it to unopened items.

Check whether the source extraction preserved headings and tables. A table with columns for region and return period can lose its labels during conversion. Correct the source representation or indexing configuration through the approved change process.

A semantic search may return several similar passages. Record whether the applicable version appears and where it ranks. If an obsolete version ranks first, inspect the version filter and the source metadata. A better prompt cannot repair missing or incorrect metadata.

Where the system supports filtering, test the actual filter with the deployed service configuration. Use the documented syntax and verify the returned results. Include a case with missing metadata and define whether it is excluded or sent for review.

Compare retrieval quality across a representative set of questions. Include ordinary wording, a product nickname and a question that references a policy exception. Record cases where no suitable source is returned.

## Review the generated answer

A retrieved policy may contain several conditions. Ask the answer reviewer to check each condition against the question. The answer should preserve the relevant date, product scope and exception.

Suppose the source says that a return request must be received within the period. An answer saying the item must arrive within the period changes the requirement. Mark the unsupported interpretation and refer the correction to the content owner.

Verify citations at the section level. A link to the policy's home page can be insufficient when the page contains several versions. Record the version and section that support the statement where the approved citation format permits it.

If sources conflict, identify the conflict and apply the owner's documented precedence rule. When the rule does not resolve it, route the question to a person. Record the sources and the unresolved point.

Review the answer when retrieval returns nothing. The assistant should follow the approved missing-evidence behavior. Test that it does not invent a return period from a similar policy.

## Plan the index update

Create a change record for the new policy. Include the source reference, approved version, effective date and affected products. Identify who owns ingestion and who approves activation.

Stage the document using the approved pipeline. Check processing status and any errors. Inspect extracted passages for missing sections and verify their version metadata.

Run the test questions against the staged collection. Include transactions before and after the effective date and an exception that remains unchanged. Compare source selection and answer content with the expected results.

Coordinate activation with the policy owner. If the policy takes effect later, verify the date rule in the serving configuration. Record the activation time and the deployed collection reference.

Check the production path with authorized test questions after activation. A successful staging test does not establish that the serving application points to the new collection. Record the observed version and the result.

## Handle a stale answer

A customer may report that an answer cites an older policy. Obtain the question reference, transaction date and answer version through the approved support process. Avoid copying unnecessary customer details into the investigation.

Determine whether the older policy actually applied. Compare the transaction with the transition rule. An answer using the earlier version can be correct for an earlier purchase.

If the answer used the wrong version, inspect the retrieval trace and application configuration. Check whether the date was missing, the metadata was wrong or the serving collection was stale. Record the evidence supporting the cause.

Follow the organization's incident or correction process. The policy owner can determine whether affected responses need clarification. Verify the corrected selection with a fictional case and record the result.

## Maintain a version-selection test set

Keep a test record for each policy boundary. Include the question, relevant transaction attributes, expected source version and expected rule. Store approved fictional examples in the project location.

Add cases for missing dates, different regions and overlapping exceptions. Record the reason for the expected outcome. A test should make clear whether the assistant should answer, ask for information or refer the case.

Run the cases after changes to the source, extraction process or retrieval configuration. Compare results with the approved baseline. Investigate a regression before releasing the changed configuration.

Record the test coverage and limitations. A passing set covers the tested cases and does not establish that every possible policy question is correct. Add representative cases when an authorized review finds a new failure mode.

## Review document ownership and change control

A policy owner should identify the authoritative source and approve material changes. The retrieval owner is responsible for the indexed representation. Record who can modify the source, index and serving configuration.

A change can be correct in the source system and absent from the index. Monitor the ingestion status and compare the indexed document version with the source inventory. Record failures and the last successful update.

For an urgent correction, identify the affected questions and the approved temporary response. The owner may choose to disable a source or route requests to a human while the index is repaired. Verify the selected behavior through the authorized test path.

Keep the previous approved version available under the retention policy. A rollback should restore the intended policy selection and access controls together. Test a historical and a current transaction after recovery.

## Reconcile a collection update

Suppose a release contains ten policy documents. The ingestion report shows nine completed and one failed. Identify the failed document and its dependent questions. A collection marked available may still be missing a required source.

Compare the submitted document identifiers with the indexed inventory. Check that each identifier points to the expected version. Review unexpected extra documents, including superseded drafts that should not be available to the serving application.

For the failed document, inspect the supported processing error with the indexing owner. A format problem can require a corrected export. Verify that the corrected export retains the policy's tables and exception notes.

Repeat ingestion through the approved process. Confirm the document's status and inspect its searchable content. Run the relevant question set before enabling the updated collection.

Record the release identifier and the source inventory used for reconciliation. Keep any unresolved document outside the approved serving scope and identify the owner of its recovery.

## Verify citations in context

A citation should lead an authorized reader to the passage that supports the answer. Open the cited source and check the section heading, effective period and qualifying text. A link to a general policy index may leave the reader unable to verify a specific claim.

For a fictional answer about an unopened item, inspect whether the cited paragraph applies to unopened items. A nearby paragraph may describe a different period for damaged items. Verify that the answer uses the correct condition.

Check the response for claims beyond the cited evidence. A return policy may state a request period without promising a refund. Remove or correct an unsupported promise through the approved answer review process.

For an answer using several sources, map each material statement to the relevant source. Record any claim that cannot be supported. Ask the policy owner to resolve a conflict between documents.

## Review historical requests

A customer may ask about an order with several deliveries. Determine which transaction date the policy uses. A purchase date and a delivery date can fall on different sides of a policy change.

Record the approved date rule and test a case that crosses the boundary. If the required date is unavailable, follow the documented clarification or referral path. Avoid selecting a version merely because it is the newest.

For an older answer, retain the source version and transaction attributes permitted by the organization's recordkeeping rules. A later policy update should not erase the evidence needed to understand the earlier response.

Check whether historical documents remain accessible to authorized reviewers. Apply the current access policy when retrieving them. Record the source and access scope used in the review.

## Prepare a release handoff

Give the support owner the collection reference, source versions and effective-date rules. Include the test results, unresolved cases and fallback procedure. Identify who can approve a policy correction and who can deploy the index update.

Review the first authorized test responses after release. Compare their citations and selected versions with the approved cases. Record the deployed configuration and any discrepancy.

Schedule the next review according to the frequency of policy changes. Add a case when a new exception is introduced. Preserve the earlier test set with the version it evaluated.

## Design a policy metadata record

For each indexed policy, record a stable policy identifier, revision, approval status, effective start, effective end and scope. Identify which fields the retrieval service can filter directly. Keep the authoritative metadata in the document inventory even if the index supports only a subset.

A service that filters by region and date may still need a separate rule for product exceptions. Document where that rule runs. Test a question whose product belongs to two categories and ask the owner to resolve the expected precedence.

For a policy without an end date, record the approved representation of an open interval. Test that the filter includes it after the start date. A missing start date should follow an explicit review rule.

## Test a mixed collection

Create a staging collection with the current policy, an older policy and an unapproved draft. Give each a distinct identifier. Submit fictional questions for dates before and after the transition.

Inspect the results and confirm that the draft is excluded. Check that the older policy remains available for a permitted historical transaction. Record the source passages and selected rule for each question.

Add a second region with a different return period. Ask a question that names the region and one that omits it. Verify that the application uses the approved clarification behavior when the region is necessary.

A failed test can originate in metadata, filtering, retrieval or answer generation. Compare the source inventory with the indexed item first. Then inspect the request's filter and returned passages. Review the answer only after establishing which evidence reached the model.

## Review index and source permissions together

When an employee loses access to a policy, identify the source permission change and the time it becomes effective in the retrieval service. Check the documented synchronization interval. Follow the organization's access process if the delay exceeds the approved window.

A cached answer may contain text from a document the user can no longer access. Review the application's cache scope and invalidation process with the security owner. Verify the behavior using authorized test identities and fictional documents.

Record which controls were tested and which remain dependent on an external service. Keep the access review linked to the collection version. Repeat relevant checks after a change to the index or authorization integration.

## Close the policy update

Record the final source inventory, collection identifier and effective-date tests. Include any outstanding ingestion failures and the approved temporary handling. Ask the policy owner to confirm the transition rule and the deployment owner to confirm the serving configuration.

For the next update, compare the new source with the current approved version. Identify affected examples and revise their expected results only after the policy owner approves the change. Keep the earlier results with the earlier collection.

For a policy with a product exception, include a question that names an eligible product and one that names an excluded product. Record the expected section for each. Compare the retrieved passage with the full policy to verify that the exception is present.

If the index contains two copies of the same revision, inspect their source identifiers and ingestion history. Remove an unintended duplicate through the approved collection maintenance process. Repeat the retrieval tests and record the resulting source references.

Keep the collection inventory with the release evidence. A later reviewer should be able to match every active policy version to its approval and effective interval.

Record the time of the final production check. Compare the returned source identifier with the deployment inventory and retain the result with the policy owner's approval.

Assign an owner for the next policy review and record the scheduled review date.

## See also

## References

- OpenAI. (n.d.). [Retrieval](https://developers.openai.com/api/docs/guides/retrieval). OpenAI API documentation.
- OpenAI. (n.d.). [File search](https://developers.openai.com/api/docs/guides/tools-file-search). OpenAI API documentation.