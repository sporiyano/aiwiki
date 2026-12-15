# Validating spreadsheet entries before using them in AI summaries

| Quick facts | Details |
|---|---|
| Category | Business Intelligence |
| Audience | Reporting staff and managers |
| Last reviewed | 2026-12-15 |

A spreadsheet used for weekly reporting can contain values that look reasonable and still have the wrong meaning. A staff member might enter a delivery status as “done” while the report expects “delivered.” An assistant asked to summarize the sheet may treat those entries differently. A data validation rule helps keep new entries within a defined set of acceptable values.

Validation checks the shape or permitted range of an entry. It cannot establish that a delivery actually occurred. A reliable reporting process uses entry controls alongside checks against the underlying business records. The distinction matters when an AI assistant turns a table into a confident narrative that a manager might use to make decisions.

## Define the field before restricting it

A field is one piece of information in a record, such as the date of delivery. A row may represent one order, one order line or one delivery. Decide which unit the sheet represents before adding rules. If an order can arrive in several shipments, a single status on the order row may hide a partial delivery.

Write a short definition for each field. For an order-level delivery status, specify which evidence establishes each permitted value. “Pending” might mean that no delivery confirmation has been received. “Delivered” might require a recorded confirmation for all items. “Partial” might mean that some items have arrived. These are fictional definitions that a business should replace with its approved procedure.

Choose values that staff can distinguish. If “closed” can mean either delivered or canceled, it is too ambiguous for a delivery report. Keep cancellation separate and document how canceled orders are treated in sales calculations. A rule that accepts only a short list is useful when the list reflects the business process.

Decide how to represent unknown information. A blank can mean not yet entered, while “unknown” can mean that staff investigated and could not determine the value. If both are allowed, explain their meanings and how each affects the report. Avoid treating a blank quantity as zero when zero is a valid recorded amount.

| Field | Example rule | Evidence still needed |
|---|---|---|
| Order identifier | Required text in the approved format | Match to the order system |
| Delivery status | Pending, Partial, Delivered, Canceled | Confirmation or cancellation record |
| Quantity delivered | Whole number at least zero | Receiving or shipping record |
| Confirmation date | Date within the approved reporting range | Dated confirmation |

## Prepare a safe working copy

Open the authorized workbook and identify its owner. Ask whether the workbook is the official record or an export. Changing a report copy will not necessarily correct the originating system. If staff enter data in another application, ask its owner whether validation belongs there.

Make a designated test copy through the approved storage procedure. Use fictional rows for the initial setup. A copy of a real workbook can include hidden sheets, comments and links to other files. Inspect the copy before sharing it or uploading it to an assistant.

Record the existing column names and data definitions. Check whether the first row contains headers and whether the data includes subtotals. Keep summary rows separate from the entry area so a rule for an order quantity does not reject a descriptive heading.

Review existing values before applying a rule. A new restriction may prevent future invalid entry while leaving older inconsistent entries untouched. Make a list of values that do not match the proposed vocabulary. Ask the data owner how to correct them from source records.

## Set a list rule in Excel

Microsoft documents data validation through the Data tab, with list rules and separate input and error messages (Microsoft, n.d.). The following procedure follows the documented desktop workflow. Menu placement can vary by version and platform. Check the applicable Microsoft instructions if the controls differ.

1. Open the test workbook in Excel and select the cells intended for delivery status, such as D2 through D100.
2. Select Data, then Data Validation. In Settings, choose List under Allow.
3. Enter the approved status values in Source, separated by commas, or select an approved range containing the values. Check that the in-cell dropdown option is enabled.
4. Decide whether blank entries are permitted. Set the blank option consistently with the field definition.
5. Use the Input Message tab to explain the status definitions or point staff to the approved procedure.
6. In Error Alert, choose the style appropriate to the rule. A Stop alert requires correction of an invalid entry through the ordinary entry workflow.
7. Confirm the dialog and test both an allowed value and an invalid value. Save the test copy and reopen it to check that the rule remains in place.

If the command is unavailable, check whether the sheet is protected or the workbook is in a configuration that restricts changes. Microsoft documents restrictions in these circumstances (Microsoft, n.d.). Ask the workbook owner to make the approved change through the normal access procedure.

A separate list range can be easier to maintain than values typed into the rule. Place the approved vocabulary in a controlled area of the workbook. Record who may change it. If the list expands, check whether the validation reference includes the new entries.

## Test boundaries and existing data

A test should cover ordinary entries and the points where the rule changes its answer. For a quantity restricted to whole numbers from zero through ten, enter zero, ten, eleven and a decimal. Check which values the rule accepts and whether the alert appears as expected.

A status list needs a test of a valid choice, a misspelling and an empty cell. Record whether the result matches the business definition. If an empty cell is permitted during entry, the final reporting check still needs to identify incomplete records.

Test a row beyond the selected range. If the workbook grows past row 100, the original rule may not cover new entries. Have the owner establish a procedure for extending the rule and checking its coverage when the sheet grows.

Check pasted and imported data separately. Spreadsheet entry controls may behave differently across entry methods, and the source system can introduce values without an ordinary typed entry. Inspect the resulting values after the import. A validation rule is one control within a larger review process.

| Test | Expected result | Follow-up if unexpected |
|---|---|---|
| Select Delivered | Accepted | Inspect list source and target cells |
| Type Delivred | Stop alert for a strict rule | Check error alert configuration |
| Leave status blank | Depends on approved rule | Reconcile before final reporting |
| Paste an imported status | Inspect resulting value | Check import and review procedure |

## Prepare a report for an assistant

Create a reporting copy containing the approved fields needed for the summary. An assistant may need counts by status and reporting period. It usually does not need customer names, addresses or payment information for that task. Follow the business's approved data handling process before uploading any records.

Calculate the counts in the spreadsheet. Compare the number of included orders with the source report. If the sheet contains order lines, group by the order identifier before counting orders. Counting rows can overstate the number of orders when an order contains several products.

For a fictional shop, suppose the approved report contains 20 orders. Twelve are delivered, five are pending, two are partial and one is canceled. The counts sum to 20. Define whether the canceled order belongs in any completion-rate calculation. A rate using all orders has a different denominator from one excluding canceled orders.

Ask the assistant to describe only the verified counts and their reporting period. Provide the definition of each status and the denominator for any rate. Request a separate list of unresolved questions. An appropriate draft can report the counts without claiming that staffing or supplier problems caused the pending orders.

Check the response against the worksheet. If the assistant describes partial orders as delivered, correct the statement and inspect the prompt for an unclear definition. If it invents a reason for delays, remove the explanation unless an approved source establishes it.

## Investigate inconsistent records

A valid status can still be wrong. Suppose an order is marked Delivered while the shipment record shows only one of three items delivered. The entry satisfies the list rule, but the underlying record does not establish completion. Review the source and refer the discrepancy to the responsible owner.

Keep corrections in the system that owns the record. If the spreadsheet is an export, request correction through the originating application and refresh the report. A manual edit to the export can create a temporary mismatch that returns at the next refresh.

Record the identifier, observed discrepancy, source reference and decision. Avoid copying customer details into a general issue log. Use a restricted reference when an authorized reviewer needs to inspect the original record.

A duplicate order identifier can also distort counts. Check whether the row represents a duplicate or a separate order line. A rule requiring unique values may be inappropriate for line-level data. Define a key that matches the actual record structure before enforcing uniqueness.

When several records share an identifier unexpectedly, inspect their dates and source locations. A regional system may use the same local number in two locations. A combined location and order identifier may be needed for the report. Confirm the definition with the source owner.

## Review rules after a process change

A new delivery arrangement may introduce a status that the old list cannot represent. Ask the process owner to approve the definition and effective date. Update the list source and check all affected ranges. Test the new value and a rejected value in the test workbook.

Historical records may retain the earlier vocabulary. Decide how the report will map old and new statuses, with the source owner's approval. Preserve the original values when the business needs an audit trail. Document the mapping used for each reporting period.

An assistant can suggest possible mappings for review, but it cannot establish the business's historical definitions. Supply the approved definitions and ask it to identify ambiguous cases. Resolve the cases with the owner before using the mapping in a report.

Check permissions on the vocabulary and formulas. A staff member who enters orders may not have authority to change the definitions. Use the organization's approved workbook access controls and change procedure. Keep a dated record of approved changes.

## Measure the effect of validation

Compare a period before and after introducing the rule. Count entries requiring correction, missing values and time spent reconciling reports. Record the number of rows processed so changes in volume do not distort the comparison.

In a fictional example, a team corrects 12 status entries among 200 rows before the rule and four among 250 rows afterward. The correction rates are 6 percent and 1.6 percent. Check whether the periods used the same definition of a correction and whether the workload changed.

The rule may have reduced misspellings while leaving incorrect status choices unresolved. Review the kinds of errors that remain. A clearer definition or training may help when staff choose an allowed value that does not match the source.

Keep the test results and approved rule version with the workbook procedure. Review the reporting copy before each release. If the rule stops a legitimate entry, record the case and ask the owner to decide whether the definition or the entry needs correction.

## Set up a dropdown in Google Sheets

Google documents dropdown creation through data validation in Sheets (Google, n.d.). On a computer, open the test spreadsheet, select the intended range and open Data, then Data validation. Add a rule and choose a dropdown criterion. The interface may offer a list of items or a range containing the approved values. Consult the current help page if the menu labels differ.

For a list of items, enter each approved status separately. For a range, first put the vocabulary in a controlled sheet and select its cells as the source. Check the rule's apply-to range before saving. A rule applied to the header or the wrong column can disrupt normal entry.

Review the advanced options for invalid data. Choose the behavior required by the business procedure, then test an invalid entry. If a warning is permitted, staff may be able to retain a value outside the list. A reporting check should identify those values before the summary is produced.

Test a new row in the selected range and another outside it. Record the result in the workbook's change record. If staff routinely add rows, establish who extends the rule or maintains a range that covers the expected growth. Review the range when the sheet is copied to a new reporting period.

An Android user can create a dropdown by selecting the cells, opening More and choosing Data validation. Google's Android instructions describe selecting a list of items or a list from a range (Google, n.d.). Check the applicable device instructions before changing a shared workbook. Coordinate with the workbook owner so a mobile edit does not replace a rule maintained for other users.

## Compare the entry control with the source system

A business may keep orders in a sales application and use a spreadsheet for a weekly briefing. The application controls the original status. A dropdown in the reporting copy can help staff label follow-up work, but it cannot change the source order or validate a delivery confirmation.

Map the fields between the two systems. Record the source field name, the spreadsheet column and the transformation applied. If the source uses code D for delivered, document that mapping. A code P might mean processing in one system and partial in another. Check the owner's definitions before translating either code.

Preserve the original value alongside the mapped value when the reporting procedure requires an audit trail. A reviewer should be able to identify which source record produced a status. Do not overwrite an unrecognized code with the closest familiar category. Add it to an exception list for the source owner.

A fictional report contains the codes D, P and X. The approved mapping defines D as delivered and X as canceled. The documentation available to the reporting team does not define P. The correct first step is to retain P as unresolved. Asking the assistant to guess its meaning could produce a misleading completion rate.

After the source owner confirms the definition, update the mapping with its effective date. Recalculate the report and check whether earlier periods used the same definition. If they did not, explain the difference or obtain an approved historical mapping before making a comparison.

## Prepare a bounded summary request

A useful request supplies verified figures, the reporting period and the meaning of each category. Ask for a short explanation of the observed counts and a separate list of unresolved questions. Do not include individual customer records when aggregate figures are sufficient and approved for the service.

For the fictional 20-order example, give the assistant the counts of 12 delivered, five pending, two partial and one canceled. Specify that all four categories are mutually exclusive in this report. Ask it to preserve the counts and avoid attributing delays to a cause. The expected response should account for all 20 orders and distinguish partial delivery from complete delivery.

If the manager wants a completion rate, first establish the denominator. Twelve delivered divided by 20 total is 60 percent. If the approved definition excludes the canceled order, twelve divided by 19 is approximately 63.2 percent. Record the definition and rounding with the worksheet. A change in denominator can change the reported rate even when the number of deliveries stays constant.

Ask a reviewer to calculate the result independently. Compare the draft with the verified worksheet and check the reporting dates. A report covering a partial week cannot establish a full week's result. If a location has not submitted its data, identify the missing coverage rather than treating it as zero activity.

## Diagnose a rule that appears to fail

A rule may be applied to a different range from the one staff are editing. Select an affected cell and inspect its validation settings. Compare the target range and source list with the intended configuration. Record the cell location and observed value before making changes.

A list sourced from another range may contain a trailing space or an outdated label. Inspect the source cells and compare them with the approved vocabulary. Correct the source through the owner's change procedure. Check existing records for the old value before changing the mapping.

If staff can enter an invalid value after a warning, inspect the rule's error behavior. Determine whether the business intended a strict restriction or an advisory message. Coordinate a change with the workbook owner and repeat the test with both valid and invalid entries.

A pasted block can affect the destination differently from individual typed entries. Test the actual import method in the designated copy. Inspect whether the rule remains attached to the cells and whether invalid values entered the reporting range. Add a post-import reconciliation step where the entry control cannot ensure the required result.

A protected sheet can prevent an editor from changing a rule. Ask the authorized owner to review permissions. Avoid removing protection from the live workbook to work around the restriction. Record the approved change and verify the result in the test copy before applying it to production.

## Review a complete reporting handoff

A reporting owner can use a checklist covering source refresh, validation, exceptions, calculations and narrative approval. Assign responsibility for each step. Record the source version and date so a later reviewer can reproduce the briefing.

For a fictional weekly handoff, the operations employee refreshes the order export and checks the number of orders against the source report. The reporting employee resolves unmapped statuses with the source owner. The manager receives the verified totals and approves the narrative after checking each claim.

Keep unresolved exceptions visible. If two orders have no confirmed delivery status, the report should explain how those orders affect its totals. A summary can proceed with an explicit limitation only if the business's reporting procedure permits it.

A change in the source export can shift columns. A validation rule applied to the former status column may then restrict the wrong field. Check the header mapping after a format change and compare a sample of rows against the source application.

When a mistake is discovered after distribution, identify the affected report and recipients through the approved correction process. Reconcile the corrected values, update the narrative and record the version. Review dependent reports that reused the earlier figures.

## Maintain the rule and its evidence

Keep the approved definitions beside the workbook procedure. Record the rule owner, effective date, range, permitted values and tests performed. A future editor should be able to determine why a status is accepted and how to handle an unfamiliar value.

Review rules when the business changes its process. A new return state may require a separate category rather than reuse of canceled. Ask the process owner to define the state and the evidence that establishes it. Update the list and test the reporting mapping before releasing the change.

Consider the effect on historical comparisons. If a new definition splits one old category into two, the historical data may not support the split. Preserve the old classification and identify the limitation in trend reports. Reconstruct earlier values only from records that establish the necessary detail.

A reviewer can sample completed records and compare accepted values with source evidence. Track errors by type, including invalid format, wrong valid choice, missing source and duplicate record. Each type may call for a different correction.

Retain the results of rule tests and the approval decision in the designated location. Restrict access to source records containing personal information. A general reporting checklist can refer to an authorized source identifier without copying private details into an AI request.

Before changing a rule, ask a second reporting employee to enter the boundary cases in the test copy. Compare the outcomes with the field definitions. Record any disagreement about blanks, canceled orders or partial deliveries. Resolve the definition with the process owner before applying the rule to the live workbook.

For a reporting period that is already closed, retain the original extract and the corrected version under the records procedure. Record which version the published briefing uses. A correction to an entry rule does not automatically correct a previously distributed report.

## References

Google. (n.d.). *Create an in-cell dropdown list*. https://support.google.com/docs/answer/186103

Microsoft. (n.d.). *Apply data validation to cells*. https://support.microsoft.com/en-us/excel/get-started/apply-data-validation-to-cells

## See also

- [Checking weekly sales summaries](Checking-weekly-sales-summaries.md)
- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)
