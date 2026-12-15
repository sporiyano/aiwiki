# Reviewing row-level access in Power BI

A company may want branch managers to see sales for their own locations while a regional director sees several branches. A report with a branch slicer can make that selection convenient, but the slicer does not establish an access boundary. Power BI row-level security, or RLS, can restrict the rows available to a user through a semantic model. The review needs to establish which identities receive each role and whether the model filters every relevant table.

The following example uses fictional branches and a test workspace. Coordinate changes with the model owner. Access to the workspace and model determines what a reviewer can inspect or modify. Keep production customer records out of demonstrations.

## Define the access rule

Write the rule in business terms before building a filter. A North manager may see North sales. A regional director may see North and West. A user without an assignment should receive no sales rows. Identify whether any measures or dimensions contain information that needs a separate restriction.

Ask who maintains branch assignments. An employee transfer can change access before a report refreshes. Record the effective date of the change and the expected time for it to appear in the model. If access depends on a table imported into the model, the refresh schedule becomes part of the control.

List the identities used for testing. Include a manager assigned to one branch, a director assigned to two, and a user with no assignment. Use authorized test identities or the supported role-testing features. Record the expected branches for each case.

## Inspect the model relationships

A typical sales model has a Branch table and a Sales table linked by a branch key. A security filter on Branch must reach Sales through the model relationships for the intended restriction to apply. Inspect the relationship direction, active status and key uniqueness. A disconnected table does not automatically receive the filter.

Check every fact table used by the report. A separate returns table may have its own relationship to Branch. If that relationship is missing, a manager might see returns from other branches even when sales are filtered correctly. Review the model diagram and test both measures.

Look for imported summary tables. A table containing totals for all branches can expose information independently of detailed sales rows. Determine whether the table supports the intended security design. Review measures that use it and test the results under each role.

Check unknown or blank branch keys. A source record without a valid branch assignment needs an explicit handling rule. Reconcile those records with the source and ask the owner whether they should be corrected or restricted to an authorized review process. Avoid granting broad access to make a report appear complete.

## Define and test roles

In Power BI Desktop, use the model security role management interface to define a role and its table filter. The filter expression evaluates rows of the selected table. For a fixed North role, the Branch table can be filtered to the North key. Use the actual key type and verify the relationship to Sales.

Use View as in Desktop to inspect the report under the role. Check a detail table containing branch keys and a measure for total sales. Compare both with a separately calculated expected result. A visual that hides the branch name can still display an incorrect aggregate.

For a dynamic design, maintain an assignment table mapping user identities to permitted branches. The identity expression must match the format returned by the service for the intended users. Microsoft documents USERPRINCIPALNAME for common dynamic RLS designs. Check the actual identity format in the target environment, particularly for guest users.

Review how the assignment table filters the branch dimension. A relationship configured for ordinary reporting may not propagate security filters in the direction the design requires. Review Microsoft guidance and test the chosen relationship configuration. Avoid changing bidirectional filtering across the model without checking its effect on other calculations.

## Verify service access

Publish the reviewed model through the team's approved process. In the Power BI service, manage role membership for the semantic model. Confirm that the intended users or supported groups belong to the correct roles. Record the workspace and model identifiers with the review.

Use Test as role where available to verify the role's filtering. Microsoft notes that the service test uses the tester's identity when evaluating dynamic RLS expressions. Account for that behavior when interpreting a dynamic test. Where authorized, verify with a representative viewer identity through the organization's normal access process.

Workspace permissions matter. RLS applies to viewers in the service, while users with editing privileges in the workspace can have broader access. Review workspace roles separately from semantic model role membership. A successful test in Desktop cannot establish that a production user has only viewer permissions.

Check users who belong to multiple roles. Role filters can combine to give access to the union of permitted rows. A restrictive role does not cancel a broader role. Review group membership and test the combined effective access for representative users.

## Reconcile a fictional example

Suppose North has sales of 120 and 80 dollars, West has 150 dollars, and South has 90 dollars. The complete total is 440 dollars. A North manager should see 200 dollars. A director assigned North and West should see 350 dollars. An unassigned viewer should see no sales under the stated rule.

Create the four source rows in a test model. Record the expected branch list and totals independently. Test the North role, the director assignment and the unassigned identity. Inspect individual rows and totals. If the North result includes West, examine the filter and relationship before approving the report.

Add a return for West and a sale with an unknown branch. Establish expected access for both with the model owner. Verify the returns table separately and inspect the unknown-key handling. Include the tests in the model's release record.

## Build an assignment test

For a fictional dynamic model, create an Access table with UserName and BranchKey. Assign manager.north@example.test to N, and director.region@example.test to N and W. Leave unassigned@example.test without a row. Keep the identity format consistent with the value returned in the target service.

The assignment table can contain several rows for the same person. Check for duplicate user and branch pairs and review the effective date of each assignment. If historical assignments are retained, the model must distinguish them from current access. A past assignment should not grant current access unless the approved policy explicitly permits it.

In a test copy, inspect the filter expression and relationship configuration with the model owner. Verify that the identity filter restricts the assignment rows and that the permitted branch keys reach the sales table. A relationship that works for a visual selection may require additional security configuration to propagate a security filter.

Create a detail visual that includes the branch key and order identifier. Under the North identity, compare the displayed identifiers with the approved North source rows. Repeat for the director and the unassigned user. Record the identity used, the expected keys and the observed keys for each test.

An empty result can have several causes. The user may have no assignment, the identity format may differ, or a relationship may be inactive. Check the assignment table and the service identity through authorized methods. Avoid adding a broad fallback role to resolve an unexplained empty report.

Test an identity that has been removed from a branch. Refresh the assignment data using the approved process and verify that the former branch is no longer visible. Record the time between the assignment change and the effective restriction. Escalate a delay that exceeds the agreed access removal window.

## Check measures and report interactions

A measure can produce an unexpected result even when a detail table appears correct. Review calculations that remove ordinary report filters, use alternate tables or refer to precomputed totals. Test the measures under the actual security role. Security filters have their own behavior and cannot be assumed from a visual's normal filter settings.

Suppose a chart displays sales by month and a card shows annual sales. Select a month and inspect the chart and card under the North role. Determine whether the card intentionally ignores the month selection. Both visuals must remain within the North access boundary even when they use different reporting periods.

Inspect drillthrough pages, tooltips and other report pages that expose additional details. A hidden page can still be part of the report design. Review any supported export options with the workspace owner and verify that the intended viewer receives only permitted data through the approved path.

Check other reports connected to the same semantic model. A model change can affect several reports. Record the dependent reports and notify their owners through the established change process. Test a representative report for each relevant use of the model.

A separate dataset or copied export can have its own access controls. Review where report data is stored after export and who can access those copies. The model's role definition does not automatically govern a file that has been distributed outside the service.

## Review role membership and exceptions

Obtain the approved list of users and groups for each role. Compare it with current membership in the service. Record the review date and the owner who approved any exceptions. Use group membership where supported and consistent with the organization's identity management process.

A user can belong to more than one group. For example, a North manager might also belong to a regional reporting group during a temporary assignment. Determine the resulting access and the expiration date of the temporary assignment. Verify that removal from the broader group occurs through the established process.

Review who can edit the semantic model and who can administer the workspace. Those permissions can allow access beyond the viewer role. Check whether report consumers have been granted editing access for a task that no longer requires it. Refer changes to the workspace owner.

For a contractor or guest, confirm that the identity recorded in the assignment table matches the identity evaluated in the service. Test through an authorized account. If the identifiers differ, correct the mapping with the identity owner and repeat the role test.

Record any access that could not be verified. A test performed with the model owner's account cannot establish the effective permissions of every viewer. Schedule the remaining checks through the team's approved access review process and keep the scope of the completed review visible.

## Handle a reported exposure

If a user reports seeing another branch's data, record the report reference, time and affected view. Follow the organization's incident process and contact the authorized model owner. Avoid copying unrelated customer records into the incident ticket. Preserve the relevant access and model configuration evidence in the approved location.

Determine whether the exposure came from role membership, workspace permissions, a missing relationship or a different data source. Compare the reported identity's effective access with the intended assignment. Review recent changes to the model and assignment refresh history.

The authorized owner can restrict access through the established incident process while investigating. After a correction, repeat the affected identity test and test an unaffected role. Confirm the relevant report pages and export paths within the approved scope.

Document the affected period and what evidence supports it. If the logs cannot establish when the issue began, record that uncertainty. Retain the correction and test results with the incident record and update the access review checklist.

## Prepare the release record

For each model release, record the model version, workspace, role definitions and assignment source. Include the test identities or approved references to them, expected branches, observed branches and result. Store identity details in the restricted review location.

Confirm that scheduled refresh completed after any assignment change. Check the refresh history for errors and compare the assignment extract with the approved source. A successful report render can still use an older imported assignment table.

Have the model owner review the evidence and approve the release through the normal process. Retain the prior model version and the documented recovery procedure. If the new version fails an access test, follow the organization's rollback or access restriction procedure.

Set a review interval with the access owner. Repeat the tests when relationships, role expressions, assignments or workspace permissions change. Add a test whenever an incident reveals a previously unexamined path to data.

## Inspect the data model with a concrete example

Suppose the model has three tables called Branch, Sales and Returns. Branch contains one row for each branch key. Sales contains many order rows for a branch. Returns contains many return rows for a branch. Draw the relationships and mark which are active. Record the columns used on both sides and the direction in which filters propagate.

A report measure might calculate net sales by subtracting returns from sales. In the fictional example, North has 200 dollars in sales and 20 dollars in returns. West has 150 dollars in sales and 10 dollars in returns. The North manager should see net sales of 180 dollars. If the returns table remains unfiltered, the measure could subtract all 30 dollars and show 170 dollars.

Create a test visual for each underlying amount and one for net sales. Compare the expected numbers under the North role. If sales is correct and returns is too large, inspect the relationship to Returns. Confirm that the key values in the returns source match the branch dimension.

Add an adjustment table containing a companywide amount. Decide whether the adjustment is meant to be visible to every manager. A measure that combines branch results with an unrestricted companywide value may disclose information or create a misleading total. Obtain an approved allocation or visibility rule before changing the calculation.

## Evaluate an access change

Suppose a manager transfers from North to West on the first of a month. The assignment source includes the old assignment with an end date and the new assignment with a start date. Determine whether the model evaluates the dates or imports only currently active assignments. Record the time zone and refresh schedule used for the transition.

Test the model before and after the effective date using approved test data. Compare the permitted branch keys with the assignment source. If the old branch remains visible, determine whether the assignment extract is stale or the filter includes historical rows. Record the correction and repeat the test.

A temporary regional assignment may overlap the transfer. Review the approved union of branch access during the overlap and the permissions after it ends. Include the expiration in the review record and verify that the identity no longer receives temporary access when the assignment expires.

## Maintain an access test matrix

Keep a controlled test matrix with one row per scenario. Record the model version, identity or role, expected branch keys, expected totals and observed results. Include single-branch, multiple-branch, unassigned and recently removed cases. Add a case for an unknown branch key and document the approved behavior.

Separate tests of the role expression from tests of service membership. A role expression can correctly filter North while a viewer is assigned to a broader role. Review both sets of evidence before approving the access configuration.

When an access test fails, preserve the failing case in the matrix. Record the responsible owner and the corrective change. Repeat the case after the change and retain the previous result. Use the matrix during later releases so that an apparently unrelated model change receives the same access checks.

## Review changes to report ownership

When responsibility for a workspace changes, review the administrators and other members with editing privileges. Confirm who can modify role definitions and who can assign users. Document the approval for each privileged role through the organization's identity process.

Review any embedded reporting application separately. The application may supply an effective identity when requesting a report. Verify the intended identity mapping and role configuration with its owner using authorized test sessions. Keep application credentials out of the review record.

At the end of the review, record the scope of reports and identities actually tested. Identify any cases awaiting an authorized test account or service access. A completed role test covers the tested model configuration and identity. Recheck the production membership after the approved deployment.

## Examine aggregate disclosure

A branch report may show a company total for comparison. Ask the data owner whether branch managers are permitted to know that figure. A company total beside one branch's value can reveal another branch's value when only two branches exist. Review the intended audience and the granularity of the comparison.

If the comparison is approved, document its source and the role behavior. Test a manager who can see only one branch and inspect the available detail paths. A summary designed for a broad audience should not provide access to restricted transaction rows.

Check the model after adding a new branch. An assignment table containing explicit branch keys should grant access according to the approved assignment process. A broad role may include the new branch automatically. Verify that this behavior matches the role's purpose and record the result.

For a branch added to the business, test the default behavior before assigning users. Create a fictional sale for the new branch and confirm that an existing single-branch manager cannot see it. Assign a test identity through the approved process and verify that access appears after the expected refresh.

A role test should also include a page with no branch slicer selected. The absence of a visual filter must leave the security boundary intact. Review the detail rows and all relevant totals. If a report offers drillthrough, follow a permitted record to its detail page and check that the destination applies the same model security.

Document the expected behavior for a user whose assignment source is unavailable. Ask the model owner whether the service continues to use the last successful import and how stale assignments are detected. Record the operational response when an urgent access removal cannot wait for a normal refresh. Verify that the responsible access administrator knows how to restrict the affected account through the approved process.

Keep the assignment review separate from a report's visual design review. The access owner should approve the mapping between people and branches, while the report owner verifies that measures and pages reflect the intended business definitions. Record both approvals and the evidence supporting them in the release record.

Before closing the review, inspect the source of the assignment list. Confirm that the import uses the approved active assignments and excludes expired records. Compare the number of assigned identities with the access owner's list. Investigate unexpected identities and retain the reconciliation result with the release record.

## See also

## References

- Microsoft. (n.d.). [Row-level security with Power BI](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls). Microsoft Learn.
- Microsoft. (n.d.). [Row-level security guidance in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/guidance/rls-guidance). Microsoft Learn.