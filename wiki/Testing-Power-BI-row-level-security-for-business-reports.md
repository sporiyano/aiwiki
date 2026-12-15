# Testing Power BI row-level security for business reports

A company gives regional managers access to a shared sales report. Each manager should see only the rows assigned to their region. An AI-generated report summary can expose information if the underlying permissions are wrong. The review begins with the semantic model's security rules and the identities that use the report. This procedure covers testing the rules and recording the actual access results.

## Define the access policy

Ask the data owner which people may see each set of records. Record the business rule in terms of identities and data attributes. For a regional report, the policy may grant access through a maintained assignment table. Include users who belong to several regions and users who have no assignment.

Identify the data that the report contains. Sales totals, customer details and employee information may have different access requirements. Ask whether a single semantic model is appropriate for all of them. Row filtering does not by itself define which columns or separate data sources a user can access.

Record the intended workspace roles. Microsoft documents that Power BI row-level security restricts users with Viewer permissions and does not apply to workspace Admin, Member or Contributor roles. A person who needs restricted report access should not receive an elevated workspace role merely for convenience.

Ask the workspace owner to review the role assignments. Record who approved each role and when. Include group membership and any external sharing arrangement. Check the current Microsoft documentation for the model type and deployment in use.

## Inspect the model

Identify the semantic model and the reports that depend on it. Record the workspace, model version and data refresh time. A report may use a shared model published elsewhere. Confirm which model actually supplies the data before testing its rules.

Microsoft describes defining roles and filter expressions, publishing the model, assigning members and validating the result. Ask the authorized model developer to show the role definitions. Record the relevant expressions and the tables to which they apply in the approved review location.

Review the relationships between tables. A filter on a region assignment table must affect the intended sales rows under the model's relationship rules. Ask the developer to trace the filter path. An apparently correct expression on one table can leave another table unrestricted when relationships do not propagate the filter as intended.

Check blank or unmatched keys. A sales row may refer to a region absent from the assignment table. Ask the data owner whether such rows should be withheld or handled through another approved rule. Test the actual behavior with fictional records. Record any unresolved treatment before release.

## Prepare a test matrix

Create a test identity for each relevant access pattern through the approved account process. Use fictional sales rows with recognizable region labels and amounts. Record expected visible rows for each identity before opening the report.

For example, a fictional north manager should see north sales and a south manager should see south sales. A regional director may see both if the policy grants that access. A user with no assignment should receive the approved empty or denied result. Ask the data owner to confirm the expectations.

Include a user assigned to more than one role. Review the documented behavior of combined role membership and test the actual result. Do not assume that adding a restrictive role necessarily reduces access granted through another role.

Keep privileged workspace identities separate from viewer tests. An administrator's ability to see every row may be expected under the workspace role. Record the identity's effective permissions when interpreting the result.

## Test the role definitions

Use the supported Test as role feature in the authorized Power BI environment. Select the role and inspect the report as described in Microsoft's documentation. Compare visible rows and totals with the test matrix. Record the model version, role and time of the check.

Check individual rows as well as totals. Two incorrectly included and excluded rows can produce the same total. Use a test table or approved visual that identifies the fictional records. Verify that a region filter affects every relevant measure and page.

Test an identity-based rule with the intended identity handling. Ask the developer how the service resolves the user's identifier. A display name can differ from the sign-in identifier used by the model. Verify the mapping with approved test accounts and record the result.

The Test as role feature has documented limitations. Microsoft identifies experiences that cannot all be validated through that feature, including certain AI-related capabilities. Review the current limitations and plan separate authorized checks for the features used by the report.

## Verify actual viewer access

Ask the workspace owner to provision an approved viewer test account. Open the published report with that account through the normal sign-in process. Confirm its workspace role and model role membership. Compare the visible data with the test matrix.

Check the report's filters and drill-through pages. A viewer may navigate to a detailed page that uses another table. Verify that the underlying rows remain restricted. Record which pages and interactions were tested.

Review permitted export and sharing features with the administrator. An exported file may contain data according to the user's permissions and the feature's configuration. Check the approved test path with fictional records. Record which controls govern the export and where the resulting file may be stored.

If the organization uses a report embedded in another application, test the approved embedding configuration separately. Ask the application owner how the effective identity is supplied. A successful test in the Power BI service does not establish the behavior of every embedded path.

## Investigate an unexpected result

If a viewer sees another region's records, record the affected test identity, model version and visible row identifiers. Notify the data and workspace owners through the approved incident route. Preserve evidence in the restricted location and avoid copying real sensitive rows into a general ticket.

Check effective workspace permissions first. A test account with Contributor access may not be subject to the intended row restriction. Ask the administrator to correct the test setup through the approved role process and repeat the test. Record the original result and the reason for the changed setup.

If the account is a viewer, inspect role membership and the assignment data. A stale assignment table can retain access after a manager changes regions. Check the source update and the model refresh time. Ask the data owner to confirm the effective assignment.

Review the expression and relationship path with the developer. Test a fictional row that should be excluded. If the rule does not reach the relevant table, record the affected path and have the authorized developer prepare a correction. Review and test the new model version before publishing it.

## Review AI-generated summaries

A generated narrative may describe a report result. Check which data the feature can access and which identity governs that access. Ask the model owner to review the feature's documented security behavior. Do not assume a successful role simulation covers every AI feature.

Use approved test accounts and fictional data to inspect the actual supported experience. Ask a question about an allowed region and another about a restricted region. Check the returned numbers, text and references. Record the specific feature, configuration and observed outcome.

A summary can be factually wrong even when access filtering works. Compare its figures with the authorized report view and the approved measure definition. Record factual errors separately from access failures. Escalate any disclosure of restricted information through the incident process.

## Maintain the release record

Save the policy, test matrix, model version and results in the approved review location. Identify the person who approved the release. Record tests not performed and the reason. Keep sensitive evidence restricted and use fictional row references in general reports.

After a model change, identify roles and relationships affected by the change. Repeat positive and negative tests. Include a user who recently lost access and verify the result after the documented membership and data update intervals. Record the effective time and any remaining uncertainty.

Review access when staff change roles. Ask the administrator to remove obsolete memberships through the approved process. Verify the resulting access with the applicable test procedure. A changed directory entry and a refreshed model can have different effective times.

## Work through a static role

For a fictional model, the Sales table contains a Region column and an Amount column. A simple north-only role can use a DAX table filter such as `Sales[Region] = "North"` on the Sales table. The developer should verify the expression and table context in the installed Power BI version. The example illustrates a static rule for one region.

Prepare three fictional rows with regions North, South and West. Give each a distinct amount. In the role test, verify that the north role includes the North row and excludes the other two. Check the total against the North amount. Record the exact model version and the observed rows.

Create a second role for South and test it separately. Then test the approved combination of memberships. Microsoft documents that role permissions are additive in relevant Power BI configurations. Review the current guidance for the model and confirm the effective result. A user assigned to both roles may see both regions.

A role definition in the desktop file and membership in the service are separate steps. Ask the workspace administrator to verify the published model and its assigned members. Record the service configuration after publication. A successful desktop test does not establish that the correct users were assigned in the service.

## Review a dynamic assignment

A dynamic model can use a table mapping sign-in identities to permitted regions. The developer may use an identity function such as USERPRINCIPALNAME in the approved DAX design. Check the current documentation and test the actual sign-in value used in the service. Record the mapping source and refresh schedule.

For a fictional user assigned to North and West, verify both assignments and the resulting rows. Add a user with no mapping. Check that the model follows the approved no-access rule. Review blank region values and unmatched keys, because a missing relationship can affect the result.

Ask the data owner how assignments are approved and removed. A manager moving from North to South should lose access to North according to the organization's policy. Record when the directory or assignment source changes and when the model refresh completes. Test the effective access after the required update interval.

If the mapping is imported, a source change may not appear until the model refreshes. Inspect the refresh history through the approved administrative process. A failed refresh can leave an older assignment in use. Ask the owner to define the response when access data is stale.

## Trace a filter through relationships

Suppose the assignment table filters a Region dimension, which in turn filters Sales. Ask the model developer to show the relationship directions and active relationships. Verify that the intended security filter propagates through the actual model. The behavior depends on the relationship configuration.

Test a second fact table used by the report, such as Returns. A filter that reaches Sales may not reach Returns under the same design. Compare visible fictional rows in both tables. Ask the developer to correct the model through the approved change process if a protected table remains exposed.

Check measures that combine several tables. A total can include information from a table that was overlooked during the role review. Inspect the measure's source tables and compare its output with an independently calculated result for the test identity. Record the measure and expected value.

A report page can contain hidden fields or drill-through targets. Review every supported navigation path that displays protected data. Hiding a visual is not a substitute for securing the underlying model. Ask the workspace owner which export and model access capabilities the viewer receives.

## Review the publication boundary

Before publishing a revised model, identify all reports that depend on it. A role change can affect several reports even when their visual layouts remain unchanged. Ask the workspace owner to assess the affected audience and approve the release scope.

Use the organization's test workspace where available. Publish the approved candidate under the established process and confirm the model identifier. Test the intended viewer roles after publication. Keep the prior approved version available under the documented rollback procedure.

If the test fails, record whether the issue concerns model rules, role membership or workspace permissions. Correct the responsible component. Repeat the relevant positive and negative checks. A fix to role membership does not establish that a separate relationship defect was corrected.

For embedded reports, ask the application owner to verify how effective identity is supplied. Test with approved fictional identities in the embedding environment. Check both the intended user's result and an unauthorized request. Record the application and model versions used.

## Review evidence with the data owner

Give the reviewer the policy, test matrix and observed results. Include the identity role, relevant model version and each tested report path. Mark untested paths as pending. Ask the owner to confirm that the expected rows reflect the approved access policy.

Record any exception and its expiry date. If an elevated role is required for a particular operator, document why and review it on the approved schedule. Remove obsolete memberships through the authorized administrative process. Verify the resulting access after the change takes effect.

Keep factual report testing separate from access testing. A correct regional total does not establish that other rows were inaccessible. Conversely, a properly restricted report can contain an incorrect measure. Record both findings with their respective owners.

## Examine the effective permissions

A user's access can come from several places. Ask the administrator to review direct workspace membership, group membership and semantic model roles. Record the effective combination for the test account. A user who belongs to a group with elevated workspace access may behave differently from a viewer with the same model role.

For a fictional example, a manager belongs to the North model role and to a group that grants workspace Contributor access. Microsoft documents that the workspace role is outside the Viewer restriction. The administrator needs to review the workspace grant before the team can treat the account as a valid North-only test.

Check the report distribution method. Sharing a report through an app can involve a different user experience from opening the workspace. Ask the owner to identify the actual permissions granted to recipients. Test the path employees use and record the role information that applies there.

A role test performed by an administrator is a simulation. An actual viewer test can reveal assignment or sharing problems that the simulation does not cover. Use approved test identities and avoid asking employees to share passwords. Record the authorized operator who performed each check.

## Build a precise expected result

Give the fictional North row an amount of ten, South twenty and West thirty. A North-only viewer should see the North row and a total of ten under the example's simple sum measure. A viewer authorized for North and West should see forty. The unfiltered total of sixty is a useful control for the authorized administrator.

Check the detailed rows as well as the total. A wrong combination can occasionally produce an expected amount. If a measure uses additional filters, document them before comparing the result. The expected value must reflect the measure definition and the role policy.

Test a record with a missing region. Ask the data owner whether it should be visible to any role. Record the approved treatment and verify it in the model. Do not assume that an unmatched relationship automatically excludes the record in every configuration.

## Retest after an assignment change

Change a fictional assignment through the approved source process. Record the effective time and the relevant refresh or membership update. Test before and after the expected update interval where the approved procedure permits it. Record which result was observed at each point.

If the update fails, notify the model owner. Ask whether the report should be restricted while the assignment data is stale. Follow the organization's incident and change procedures. Verify the corrected access after the owner completes the authorized action.

Retain the previous test result and the correction reference. A new passing result establishes the behavior of the revised configuration under the test conditions. The earlier failure remains relevant to understanding the incident and the need for the correction.

## Keep the review repeatable

Maintain a small set of fictional rows and expected role results. Include a user with no assignment and one with multiple assignments. Review the test data when a new region or access rule is introduced. Record the version of the matrix used for each release.

Ask a colleague to reproduce one allowed and one denied case. Have them verify the actual workspace role before interpreting the report. If the results differ, compare model versions, assignments and the time of each test. Record any unresolved difference with an owner and review date.

## Check summaries against the authorized view

For a report narrative, record the filters active when the summary was generated. A viewer may select a month or product group. Compare the narrative's values with the report under those same filters and identity. An accurate total for the whole model can be incorrect for the selected region.

If a summary includes a number absent from the authorized view, inspect the documented feature behavior and the source of the narrative. Ask the administrator whether the feature used another model or cached content. Preserve the evidence in the restricted incident location when disclosure is possible.

A summary may be copied into a shared document. Review the destination audience before sharing it. A person authorized to see a region's data may be writing for readers who lack that permission. Ask the data owner to approve the content and distribution under the applicable policy.

Record the source model and report version with approved summaries. When access or model rules change, review whether stored summaries remain appropriate for their current audience. Follow the organization's retention and incident procedures for previously distributed material.

## Review the test coverage

List the reports, pages, roles and features included in the review. Mark any unsupported simulation separately from an executed viewer test. Ask the workspace owner to schedule the remaining checks before approving the affected use. Keep a record of the actual test identities through authorized references.

For a failed test, record the expected and observed row identifiers separately. That record gives the model owner a reproducible case without exposing real customer data.

Verify the corrected model again with an actual viewer account.

## See also

- [Checking document permissions in AI search](Checking-document-permissions-in-AI-search.md)

## References

- Microsoft. (n.d.). [Row-level security with Power BI](https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security). Microsoft Learn.
