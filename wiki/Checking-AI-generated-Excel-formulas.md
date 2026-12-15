# Checking AI-generated Excel formulas

A bookkeeper asks an assistant to total completed orders for one branch. The assistant returns an Excel formula that produces a number without an error message. The number includes canceled orders because the formula tests the wrong status column. Reviewing a generated formula requires checking its references, conditions and result against the approved source data.

## Define the calculation

Write the business rule in ordinary language. For the branch report, specify which orders count, which date determines the period and whether amounts include returns. Ask the report owner to confirm the definition. Record the source file and version.

Identify the unit of each row. A worksheet may contain one row per order or one row per item. A formula that counts rows gives different results in those two layouts. Check whether an order identifier can appear more than once legitimately.

Make a working copy through the approved process. Remove customer identifiers when they are unnecessary for the calculation. Use a fictional dataset if the AI service is not approved for the business data.

Record the expected result for a small sample before asking for a formula. This provides an independent check. Include at least one row that should be excluded and one that falls on a boundary.

## Prepare the request

Describe the workbook structure and the exact column headings. Tell the assistant which sheet contains the source and where the result should appear. Include the Excel version or supported environment when function availability matters.

Ask for the formula and an explanation of its conditions. Request a description of any assumptions. If a required field is missing, ask the assistant to identify the gap rather than inventing a column.

Keep the generated formula in a review area. Do not grant an assistant permission to edit the production workbook merely to obtain a suggested expression. Follow the organization's approval process for changes to reporting files.

Microsoft documents SUMIFS for adding values that meet multiple criteria. Check the current function reference for the supported syntax. Its sum range is followed by pairs of criteria ranges and criteria.

## Inspect a SUMIFS example

Suppose a fictional worksheet has branch names in column A, status in column B and amounts in column C. Rows two through six contain the data. The report should sum amounts for North branch orders with the status Completed.

The proposed formula is `=SUMIFS(C2:C6,A2:A6,"North",B2:B6,"Completed")`. The first range contains the amounts to add. The next range and criterion select the branch. The final range and criterion select the status.

Check that the ranges cover the same rows. If the sum range begins at row two while a criteria range begins at row three, the references do not represent the intended records. Inspect every range against the source headings.

Calculate a small result by hand. Suppose North has completed orders of twenty and thirty dollars and a canceled order of forty. South has a completed order of fifty. The approved North total is fifty dollars. The canceled and South rows should not contribute.

Compare the formula result with the manual total. Change one fictional status and calculate the expected result again. The test should reveal whether the status criterion actually controls inclusion.

## Check dates and text

A report period needs an explicit start and end convention. For a date column, a monthly sum can use a start date and an exclusive start of the next month. Ask the report owner to confirm the workbook's date representation and time zone where timestamps are involved.

Excel can store dates as numbers displayed in a date format. A text value that looks like a date may behave differently in a comparison. Inspect the underlying values using the approved workbook tools. Correct source data through the established process.

Text criteria can contain spaces or unexpected characters. A status with a trailing space may fail an exact comparison. Check the source entry and the approved normalization rule. Avoid changing original records simply to make a formula match.

Check the function documentation for wildcard behavior. A criterion containing an asterisk can match multiple text values. If the business requires a literal character, use the documented method for that case. Test a value that would match the wildcard but should be excluded.

## Review lookup formulas

A lookup can connect an order to a reference table. Microsoft documents XLOOKUP for searching a range and returning a corresponding value. Check availability in the Excel version used by the recipients of the workbook.

Identify the lookup key and confirm that the reference table has the expected uniqueness. Two rows with the same item identifier may represent a data problem. Ask the owner how duplicates should be handled before accepting a returned value.

Check the match behavior. A product identifier generally needs the approved exact matching rule. An approximate match can be appropriate for a defined range table when the inputs and ordering meet the documented requirements. Test the boundaries.

For a missing key, decide how the workbook should show the exception. A blank or zero can conceal an unmatched record. Use the approved error or review status and keep a count of unresolved lookups.

Test a key that exists, one that does not and one with a similar spelling. Compare the result with the source table. Record the matched row and any correction needed.

## Review references when copying

A formula copied down a column can change relative references. Inspect the first, middle and last copied cells. Check that references intended to remain fixed use the appropriate absolute reference form.

For example, a formula may refer to a tax rate stored in one approved cell. If the reference moves when copied, later rows can use unrelated values. Confirm the approved rate and the reference before reviewing the output.

Check named ranges and table references. A generated formula may refer to a name that does not exist in the workbook. Ask the workbook owner to verify its definition and scope. A name can be valid while pointing to the wrong sheet.

If the workbook uses an Excel table, inspect how the formula behaves when a new row is added in a test copy. Confirm that the calculation includes the intended row. Record the table and formula version used for the test.

## Handle errors and missing values

An error value can indicate an invalid reference, a missing match or an arithmetic problem. Inspect the underlying cause. Replacing every error with zero can conceal a missing source value and produce a misleading total.

For a rate, verify the denominator. A division by zero requires a defined reporting outcome. Ask the owner whether the result should be unavailable, excluded or handled in another approved way. Test a zero denominator and a missing denominator separately.

Check numeric text and currency symbols. A value imported as text may not participate in a calculation as expected. Review the source import and approved conversion. Preserve the original value when a correction is made.

Ask the assistant to explain any error-handling function it proposes. Verify that it addresses the intended exception. A broad wrapper can hide a broken reference along with an expected missing value.

## Build a regression sheet

Keep a small test sheet with fictional source rows, expected results and the formulas under review. Include a normal case, an excluded status, a missing key and a period boundary. Calculate expected results independently.

After changing the formula, compare each test result with the key. Record the workbook version and the reviewer. A matching grand total can conceal errors in individual groups, so inspect branch or period subtotals as well.

Test an inserted row and a changed category. Confirm that the formula's range and criteria behave as intended. Check the supported Excel environments when the workbook is shared across teams.

Keep the prior approved formula and the reason for the change. If a new formula changes historical results, ask the report owner whether the affected reports require correction. Record the decision and the versions involved.

## Verify the released workbook

Have an authorized reviewer approve the formula and test results. Apply the change through the workbook's normal versioning process. Record the exact cells or table columns changed.

Open the released workbook in the intended environment. Recalculate according to the approved procedure and check a sample of results. Verify that external links and data sources refer to the intended versions.

If a recipient reports a different result, compare the workbook versions, source data and calculation settings. Ask the owner to resolve differences before distributing a corrected report. Record the public or internal distribution reference and review date.

Maintain the test sheet as the business rule changes. Retire an obsolete case with a reason and add cases for the new rule. Keep the history so a later reviewer can reproduce the earlier calculation.

## Work through a monthly sales calculation

Suppose a shop tracks orders in a table named Orders. Each row represents one order and contains OrderDate, Branch, Status and NetAmount. The manager asks for completed sales at the North branch during November. The proposed formula uses SUMIFS with NetAmount as the sum range, Branch as the first criteria range, Status as the second and OrderDate twice. Each criteria range must cover the same rows as the sum range.

Put the first day of November in B2 and the first day of December in B3. Use the expression =SUMIFS(Orders[NetAmount],Orders[Branch],B4,Orders[Status],"Completed",Orders[OrderDate],">="&B2,Orders[OrderDate],"<"&B3). Enter North in B4. The upper bound excludes December even if the source dates include times. Using a less-than comparison with the next period's start avoids accidentally excluding transactions later on the final day.

Build a small example before connecting the full workbook. Enter a completed North order for 100 on November 1 and another for 60 on November 30 at 17:00. Add a pending North order for 40 on November 12, a completed South order for 90 on November 15 and a completed North order for 70 on December 1. The expected total is 160. Check the source values and calculate the total by hand. If the formula returns 230, inspect the upper bound. If it returns 200, inspect the status criterion.

Excel stores dates as numbers. A date displayed as November 1 might be text imported from another system. Check the underlying values and import process when a record appears to fall inside the period yet does not qualify. Keep the original imported value alongside any corrected date during investigation. A regional date format can turn an ambiguous value into a different day or month.

Confirm the meaning of NetAmount with the report owner. Some systems record returns as negative amounts while others store them in a separate table. A formula that sums completed orders can be correct for gross completed sales and unsuitable for net revenue after returns. Write down the approved business definition and include a return in the test data when the report requires it.

## Review lookups and missing matches

A second common request is to attach a product description to an order. The Orders table holds ProductID and a Products table holds ProductID and Description. An XLOOKUP expression can find the identifier in the product table and return the description from the corresponding row. For example, =XLOOKUP([@ProductID],Products[ProductID],Products[Description],"Review ID") returns a visible message when no match is found.

Before approving the lookup, inspect the identifiers in both tables. An identifier such as 00427 can lose its leading zeros during import. A value stored as a number may fail to match a text identifier. Choose a consistent data type at import and document the rule. Avoid changing every identifier to a number when leading zeros carry meaning.

Check for duplicates in the product table. XLOOKUP can return a match without telling the reviewer that several rows share the same identifier. Use a separate duplicate check or a grouped count in the source system. If descriptions vary by language or effective date, define the additional key fields and select the correct record for the report. A lookup on ProductID alone cannot express that business rule.

Test a known identifier, an absent identifier, a blank identifier and a duplicate in the reference data. Decide whether a blank should remain blank, display a review message or prevent publication. An empty description can be a legitimate source value, so distinguish that case from a missing match. Count unresolved rows and send their identifiers to the data owner using the approved channel.

When a report is refreshed, compare the number of source orders with the number of output rows. A lookup formula should normally preserve one output row per order. If a separate query joins the tables and the output grows, inspect duplicate keys before using totals. Record the source extract date and reference table version so the same result can be reproduced.

## Check references across copied formulas

A formula copied down a worksheet can change its references. If B2 contains the approved start date and each row contains a separate branch, the date reference may need to remain fixed while the branch reference changes. In ordinary cell references, $B$2 fixes both the column and row. B2 changes both when copied across and down. A mixed reference such as $B2 fixes the column only.

Inspect the first, middle and last formulas in a populated range. Select a cell and read its formula in the formula bar. Check that the referenced row corresponds to the same order or branch. Insert a fictional row in a test copy and confirm that the calculation includes it. For a table, inspect the calculated column for exceptions where someone typed a value over the formula.

Check rounding at the point where it occurs. Rounding every line to two decimal places can produce a different total from rounding the final sum. Use the accounting rule approved for the report. Test several small amounts that produce fractions of a cent and compare the result with the system of record. Display formatting alone does not necessarily change the underlying value used by later calculations.

Keep a short review record with the original request, formula version, test inputs and expected results. Include any exception that remains open and identify the person responsible for resolving it. When the report is used again, the reviewer can repeat the same cases after a workbook or source change.

## Trace the report back to its inputs

A workbook can contain formulas that depend on other sheets, named ranges or imported data. Start with the result cell and inspect the formula bar. Identify each input and follow the references to the source sheet. Excel's formula auditing tools can help trace precedents within supported workbook structures. External connections may require a separate review of the query or connection settings.

Suppose a dashboard displays 82 completed orders while the source export contains 85 rows. Check whether the export includes canceled orders, test transactions or records from another branch. Write down the count at each stage of the transformation. If two canceled orders and one test transaction are excluded under the approved rule, the dashboard count can be reconciled without changing the formula.

If the difference remains, compare identifiers rather than relying on totals. Create a test copy with a column that marks each row as included or excluded and records the reason. Filter to excluded rows and compare them with the source system. Check whether any identifier appears more than once. A repeated order can offset a missing order and leave the count unchanged.

For an AI-generated explanation of the dashboard, review the narrative as well as the arithmetic. A model may describe an increase in completed orders as an increase in revenue. Verify the revenue figures separately and revise the statement if the workbook only measures order count. Keep the definitions near the report so the next reviewer understands the limits of each figure.

## Preserve a useful review trail

Store a copy of the approved formula as text in the review record, along with the workbook location and the date of review. Record the input extract or query version, the test cases and the expected values. Use a controlled location when the workbook contains customer or employee information. Fictional test records are usually sufficient for documenting the calculation.

When a later report changes unexpectedly, compare the current formula with the approved version. Check whether the source schema changed, whether the refresh completed and whether a filter was applied. Capture the difference before correcting it. If an upstream field was renamed, coordinate the change with the data owner and rerun the test cases.

A reviewer should be able to reproduce the result without relying on the original chat. Keep the business rule in ordinary language and retain the formula separately. If the prompt included sensitive data, follow the organization's retention rules and store only the permitted record of the interaction. Document the approval and the location of the released workbook so colleagues can find the version they should use.

## Check error handling before distributing the file

A formula wrapped in IFERROR may display an empty string when the underlying expression fails. That can make a broken calculation look like a deliberately blank cell. In a test copy, inspect the inner expression and identify the error. A missing lookup key calls for a different response from a broken reference to a deleted sheet.

For a monthly report, count the rows that contain unresolved errors and compare that count with the review threshold agreed with the owner. If the report requires complete coverage, stop distribution until the owner resolves the exceptions. Keep the error details in the controlled review record. A summary sent to a wider audience can report the number of unresolved rows without exposing customer identifiers.

When an AI assistant suggests a formula, supply the column names and a small fictional dataset that reflects the actual rules. Ask it to explain the criteria and expected result for each case. Verify the proposed result independently. If the assistant suggests a function unavailable in the recipient's Excel version, choose a supported approach and repeat the cases in that environment.

Protect the working copy from accidental changes by using the team's established access controls and version history. Worksheet protection can help prevent accidental edits, but sensitive data needs appropriate file permissions. Share the approved workbook through its controlled location and identify the version in the release note.

For a recurring report, assign an owner to review the test sheet whenever the source system changes. Record the date and outcome of each review so a later analyst can establish which rules were in effect.

## See also

- [Validating spreadsheet entries before using them in AI summaries](Validating-spreadsheet-entries-before-AI-summaries.md)

## References

- Microsoft. (n.d.). [SUMIFS function](https://support.microsoft.com/en-us/excel/functions/sumifs-function). Microsoft Support.
- Microsoft. (n.d.). [XLOOKUP function](https://support.microsoft.com/en-us/office/xlookup-function-b7fd680e-6d10-43e6-84f9-88eae8bf5929). Microsoft Support.
