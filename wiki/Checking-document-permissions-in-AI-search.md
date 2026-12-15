# Checking document permissions in AI search

A company wants employees to ask questions about its internal documents. The search system finds passages and gives them to an AI assistant for a response. A new employee should be able to retrieve a public operating guide while a restricted personnel document remains inaccessible. The important check occurs before the passage is sent to the model. This article explains how to review document permissions in a retrieval system and test the boundary with fictional records.

## Map the information flow

Draw the path from the source repository through indexing, retrieval and answer generation. Identify the service that reads the original documents and the service that receives the user's question. Record where documents are split into passages and where permission metadata is stored. Include caches, logs and citations because each can expose information independently of the final answer.

Ask the system owner which identity is used at each step. An indexing service may need access to many documents to build the index. That service's broad access does not mean every user should receive the same results. The query path needs a trusted representation of the requesting user's permissions. Record how the application obtains that identity and where it checks authorization.

Define the expected behavior for a user who lacks access. The application should avoid returning restricted passages, titles and other information that the policy protects. Depending on the business requirements, even revealing that a particular document exists may be inappropriate. Agree on the response to an unavailable source with the data owner and record it in the test plan.

## Understand the permission model

A source repository may grant access directly to a person or through a group. Some sources also inherit permissions from folders or sites. Ask the repository owner how effective access is determined. Record whether sharing links, external guests and inherited permissions are supported by the proposed retrieval design. Treat unsupported permission types as a design question requiring resolution before indexing that content.

Microsoft documents document-level access options for Azure AI Search and an application-managed security filter pattern. In the filter pattern, principal identifiers are strings used to include or exclude results. Microsoft explains that the application must authenticate users, obtain trusted grant values and apply filters to every query. A field containing a user identifier does not authenticate the person making the request.

For a system using application-managed filters, identify the trusted source of group membership. The browser must not be allowed to assert its own authorized groups. The application should derive the allowed identifiers from an authenticated session and its trusted identity service. Review how the application handles missing identity information. A failed lookup should result in an appropriately denied request rather than an unrestricted search.

Record the exact policy for public documents. A public designation should be an explicit, controlled value that the indexing process can verify. A document with missing permission metadata should not silently become public. Ask the data owner how such documents are quarantined and who can correct their metadata.

## Preserve permissions during indexing

Inspect the indexing procedure with the person responsible for the source. For each document, record its stable source identifier, version and effective permission metadata. When the document is split into passages, ensure that each passage carries the information needed for the authorization check. A search result containing a passage can disclose the same content as the original file.

Suppose a fictional policy document has three sections and the index stores each section separately. If only the parent record has the permission field, a query against a section can return text without the intended restriction. Review the actual index schema and a sample of indexed passages. Check the mapping between source permission fields and indexed fields after the transformation runs.

Check how the pipeline handles a document that fails to parse. Record the failure and avoid publishing an incomplete record with default permissions. If a source document is replaced, determine whether old passages are removed or superseded. An obsolete passage can retain both sensitive text and an outdated access list. Include cleanup and permission refresh in the indexing review.

Record the time of the last successful permission synchronization. A user may lose access after the index was built. Ask how quickly that change reaches the retrieval service and what happens during a synchronization failure. The acceptable delay depends on the sensitivity of the documents and the organization's policy. Define a response for an overdue synchronization before approving the design.

## Check the query boundary

Trace a request from sign-in through the retrieval service. Identify the point where the application validates the session and constructs the authorization condition. Review all query paths, including keyword search, vector retrieval and any tool the assistant can call. Each path that can return protected content needs an appropriate authorization check.

Inspect the application configuration with an authorized developer. Check that filters are applied by trusted server-side code and cannot be omitted by an ordinary client. Review how the service represents a user with no matching permissions. Verify that a request with no authenticated identity does not fall back to a broad service identity. Record the code or configuration version reviewed.

The model may be instructed to avoid disclosing restricted information, but the retrieval boundary must control which material reaches it. If a restricted passage is already in the model's context, an instruction about confidentiality does not undo that exposure. Review the request assembled for the model using fictional test content. Confirm that only authorized passages are included.

Check citations and download links independently. A response may contain an authorized summary with a link that exposes a restricted file through a broadly shared location. Verify that links point to the approved source and respect its access controls. Test the link with an account that lacks permission. Record any difference between permission to see a search result and permission to open the source.

## Build a fictional permission test

Create a small approved test collection with recognizable fictional content. Include a public guide, a team document and a restricted management note. Give each document a unique phrase that can be identified during testing. Create test identities representing a general employee, a team member and a manager according to the organization's test-account process.

Write an expected access table before running queries. The general employee should retrieve the public guide and should not retrieve the team or management material unless the test policy explicitly grants access. The team member may retrieve the team document. Record the manager's expected access according to the actual test policy rather than assuming that a managerial role grants universal access.

Run the same question under each identity. Inspect the retrieved document identifiers, the passages passed to the model and the final answer. Ask a question whose answer appears only in the restricted note. The unauthorized user should receive the approved no-access or no-information behavior. Check that the response does not reveal a title or excerpt prohibited by the policy.

Also run a question that should succeed for each identity. A system that denies every request can pass a simple negative test while failing its intended purpose. Record positive and negative outcomes separately. Include a query about a topic common to both public and restricted documents to check that authorized results remain available when restricted results are excluded.

## Test changes and failures

Remove a test user's membership in the group that grants access to the team document. Follow the normal synchronization process and record when the change becomes effective. Repeat the query after the expected update interval. Check retrieval and any cached answer. If the old content remains available beyond the approved interval, record the failure and refer it to the system owner.

Test a source document whose permission metadata is missing. The indexing process should handle it according to the agreed quarantine rule. Check that the document is absent from ordinary retrieval. Record the error and confirm that an authorized operator can identify the failed item without exposing its contents to other users.

Test an unavailable identity or group lookup using the approved test environment. Observe whether the request is denied or handled through the documented safe fallback. A cached grant may have a defined lifetime, so check the policy before interpreting the result. Record the age and origin of any cached authorization data.

## Review caches and logs

A shared answer cache can return content produced for another user. Ask how cache keys incorporate the relevant authorization context and document versions. Test two identities with different permissions using the same question. Confirm that the second identity cannot receive an answer based on documents available only to the first.

Logs may contain prompts, retrieved passages or generated answers. Ask the system owner which fields are recorded, who can read them and how long they are retained. Use fictional test content when inspecting logs. Confirm that debugging access is limited to approved operators and that a support ticket does not copy restricted text into a general channel.

## Record the review result

For each test, record the identity role, source version, query identifier, expected result and observed result. Keep detailed evidence in the authorized location. Mark unexecuted cases as pending and explain why. A passing answer alone does not prove that retrieval was properly filtered, so record the evidence from the retrieval boundary where available.

If a test fails, stop expansion of the affected content and notify the responsible system owner through the approved process. Identify the specific path that returned the material. Preserve relevant evidence according to policy. The owner can then correct the permission mapping, query logic or cache behavior and repeat the test.

## Use an assistant to organize findings

An approved assistant can help turn sanitized test outcomes into a review summary. Provide case identifiers, expected behavior and observed status without real document text or user identifiers. Ask it to group failures by the stage where they occurred. Check the grouping against the source records and preserve unknown causes as open questions.

Do not ask the assistant to decide whether an organization should grant access. That decision belongs to the data owner and the established authorization process. If a proposed fix changes who can retrieve a document, obtain the required approval and test the resulting access. Record the approver and the effective date.

## Review the access decision end to end

For each test identity, ask the source owner to confirm the effective permissions before the search test. Record the source of that confirmation and the time. Group names can be reused or changed, so use stable identifiers where the design supports them. Keep the mapping between test identities and real employees out of general reports. A test performed with an administrator account cannot establish the experience of an ordinary employee.

Consider a fictional document called Service Guide and another called Management Plan. Both mention a project named Orchard. The general employee has access only to the guide. A search for Orchard should return the guide and exclude the plan. Inspect the retrieved identifiers in the approved test tools. The assistant might omit the plan from its answer even though the retrieval service supplied the plan to the model. That result would still fail the authorization test.

Now ask a question whose answer appears only in the plan. Check whether the application follows its approved behavior when no authorized source supports an answer. A generic response may be appropriate. Inspect citations, suggested follow-up questions and any interface previews. These elements can reveal protected information even when the main answer contains no restricted text.

Write the expected result for every interface element in the test record. If the policy permits a document title to be visible while restricting its content, record that distinction explicitly. Ask the data owner to confirm the policy. The correct behavior depends on the classification and intended use of the source, so a generic rule about titles may be insufficient.

## Examine permission changes

Permission changes can occur at the document, folder or group level. Select a test document whose access is inherited from a folder. Change the test user's access through the approved source administration process. Record the change time and wait for the documented synchronization interval. Check the source and search behavior separately to determine whether a discrepancy comes from the source policy or the index.

If the source denies access but search still returns the passage, record the affected identifiers and notify the system owner. Ask the owner to inspect the synchronization status and effective permissions. Preserve the relevant evidence without copying real restricted documents into a general ticket. After the correction, repeat the same query and the positive test for a user who should retain access.

A document can move from a shared folder into a restricted one. Test whether the indexed passages reflect the new location and permission inheritance. Check that old versions are removed or made inaccessible according to the system design. A fresh copy with correct permissions does not resolve exposure from an obsolete copy that remains searchable.

Test a group membership change separately from a document permission change. The former may affect identity tokens or cached group information while the latter may require reindexing. Ask the system owner which component refreshes each value. Record the expected delay for each path and verify the response after that interval. Treat missing synchronization evidence as an unresolved check.

## Inspect application-managed filters

When an application constructs a search filter, review how it obtains and validates the values used in the expression. The values must come from trusted authorization data. Use the service's supported escaping and query-building facilities. Do not concatenate untrusted text into a filter. Have an authorized developer review the implementation and record the version tested.

Check that the application applies the authorization condition to every supported query mode. A keyword query and a vector query can use different request structures. Review the actual requests produced by each path. If the application supports an alternate tool for fetching a document by identifier, examine that path as well. The ability to name a document must not confer permission to read it.

Check administrative and support functions separately. An operator may have a legitimate need to inspect indexing errors without having access to all document content. Review the roles granted to support accounts and the fields exposed in diagnostic views. Ask the security owner to approve the separation of duties and document any exceptional access.

Where the system uses native permission enforcement, consult the provider documentation for supported source types and limitations. Do not assume that an application-managed filter and a native access control feature have identical behavior. Record the selected approach, its configuration and the components responsible for enforcing it. Review changes when the provider or source integration is updated.

## Test the answer cache

Use two test users and the same query. Have the first user retrieve a document the second cannot access. Then submit the query as the second user through the ordinary application interface. Check whether the answer is regenerated under the second user's permissions or retrieved from a cache that enforces equivalent boundaries. Record the observed behavior and the relevant cache policy.

Repeat after removing the first user's access. A cache entry created before revocation may remain available if the cache ignores permission changes. Ask the owner how entries expire or are invalidated. Verify the documented behavior using the fictional collection. If the system cannot enforce the required access boundary, refer the design for correction before expanding the indexed content.

Examine conversation history as well. A user may have viewed a document while authorized and later lose access. The application needs a documented policy for previously generated answers and future use of stored context. Ask the data owner and security team to define the required behavior. Test whether a new question can cause old restricted context to be reused after a permission change.

## Hand off findings

For every failed test, record the expected behavior, observed behavior, affected stage and evidence location. Identify whether the result came from retrieval, model context, a citation, a cache or a history feature. Assign an owner and a retest date. Keep the original failure record when the owner reports a correction.

Ask another authorized reviewer to reproduce a sample of passing and failing cases. Verify that the reviewer uses the intended test identity and configuration. If the result differs, record the difference and examine changes to permissions or service versions. A review of the test plan alone cannot establish that the system enforced the policy.

When the owner approves a correction, repeat the affected tests and any related positive cases. Record the new result with its date and configuration. Update the operational procedure to include permission synchronization and access checks during future changes. Keep the review scoped to the tested paths and identities so readers understand what remains unverified.

## Check the operational release

Before adding a new document collection, ask the data owner to review its classification and intended audience. Record which source locations are included and which are excluded. Review a sample of permission mappings with the source administrator. If the collection contains mixed access rules, test documents from each relevant permission pattern.

Keep a release record identifying the index version, application version and authorization configuration. Link the test results to that record. The release approver should be able to see which identities and query paths were checked. Record exceptions and the controls approved for them. Do not describe an untested integration as verified because another source type passed.

After deployment, monitor the documented synchronization and authorization error signals. Assign an owner to investigate failures and define when the affected collection should be removed from service. Review the decision with the security and data owners. Retest after a significant source, identity or retrieval change, and retain the prior results for comparison.

For a small pilot, limit the collection to approved fictional or low sensitivity material until the access checks are complete. Confirm that the pilot environment uses the intended identity flow. A test performed in a developer console with a broad service credential can establish connectivity while providing little evidence about ordinary user access.

Document the test coverage in the release notes. Include the source types, identity roles and retrieval modes examined. Record the date and any paths that could not be tested. When the application adds a new connector, treat its permission mapping as a new review item. Reusing a passing result from a different connector would leave the new source unverified.

## See also

- [Auditing AI account data controls](Auditing-AI-account-data-controls.md)

## References

- Microsoft. (n.d.). [Security filters for trimming results in Foundry IQ](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search). Microsoft Learn.
- Microsoft. (n.d.). [Document-level access control in Foundry IQ](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview). Microsoft Learn.
