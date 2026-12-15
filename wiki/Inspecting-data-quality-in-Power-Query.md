# Inspecting data quality in Power Query

A shop can import a sales export into a workbook and obtain a clean looking table even when several rows contain values that cannot be converted to the intended type. A report built from that table may omit those rows or fail during refresh. Power Query provides a way to examine the imported values and the transformations applied to them. A useful review begins with the business meaning of the columns and ends with a repeatable check of the refreshed result.

This article uses fictional order data. Work in a copy of the workbook and obtain permission before changing a shared query. The examples describe the desktop Power Query experience, and the location of commands can vary by host and version. Keep a record of the source extract and the steps you change so another analyst can reproduce the review.

## Establish the expected shape

Ask the owner of the export what one row represents. An order export might contain one row per item, with an order identifier repeated for every item in the same order. Treating that identifier as a unique row key would lead to incorrect duplicate removal. An item identifier or a combination of order and line number may be needed to identify a row.

Write down the expected column names, types and allowed values. For example, OrderID can be text because leading zeros are significant. Quantity can be a whole number when fractional quantities are never sold. OrderDate needs an agreed date convention, and Status needs a list of accepted values. Ask how canceled orders and returns appear in the source.

Record a control total from the source system when one is available. The total might be the number of order lines for the export period. Capture the export time and any filters used to produce the file. A count from a different time window can create an apparent discrepancy even when the import is complete.

## Open the query and inspect the steps

In Excel, open the Data tab and locate the queries and connections for the workbook. Open the relevant query in the editor. Review the source step and confirm that the file or connection points to the expected location. Avoid replacing a shared connection while investigating a copy.

The Applied Steps pane shows the transformation sequence. Select the source and then move through the steps in order. Notice where headers are promoted, columns are renamed and types are assigned. A step that worked with last month's export may fail when the supplier changes a column name.

Check whether the source includes title rows above the actual header. Promoting the wrong row can produce column names that look plausible in a preview while the first data record becomes a header. Compare the first few records against the original file and verify that the first order remains in the output.

If the query combines files from a folder, inspect the folder selection and any file filters. A backup copy in the same folder may be imported twice. Check whether the transformation applied to the sample file is appropriate for every file in the batch. Record the names and dates of the files included in the review.

## Use column profiling deliberately

The View tab offers profiling features such as column quality, distribution and profile. Column quality helps identify valid, empty and error values in the preview. Distribution can help reveal unexpected repeated values. The profile provides more detail for a selected column. These tools support investigation of the data visible to the editor.

Power Query profiles the first 1,000 rows by default. Use the profiling setting at the bottom of the editor to switch to the entire dataset when the source and available resources permit it. Record which setting you used. A clean first thousand rows cannot establish that the remaining records are clean.

For a large remote source, full profiling may take time or issue additional requests. Coordinate with the source owner if the workload could affect operations. Where full profiling is impractical, use approved source-side checks or partition the review by a documented date range. Account for every partition before claiming coverage of the full extract.

Inspect the distribution of Status. Suppose the expected values are Completed, Pending and Canceled. A value spelled Completed followed by a space may appear as a separate category. Verify the source before applying trimming. A transformation that removes spaces from all text can change fields where spacing carries meaning.

## Investigate a type conversion

Suppose Quantity contains 12, 8 and the text NA. Converting the column to a whole number can produce an error for the third row. Select the error to inspect the message and identify the step where it first appears. Keep the original value available in a staging query or a controlled copy of the source.

Ask the owner what NA means. It might indicate a canceled item, an unavailable measurement or a malformed export. Each meaning leads to a different treatment. Replacing the error with zero could cause the report to treat an unknown quantity as an actual sale of zero units.

Where the export uses a regional number format, inspect the decimal and thousands separators. A text value such as 1,250 can have different meanings under different locales. Use the appropriate locale when converting values if the source specification establishes it. Test examples from the actual export, including negative amounts and decimal quantities where permitted.

Keep identifiers as text when their formatting matters. If OrderID 00427 is converted to a number, the leading zeros may be lost. Change the import or earliest relevant type step and compare the resulting identifiers with the source. Correcting a later display format cannot reliably reconstruct the original identifier when lengths vary.

## Quarantine unresolved records

Create a review path for rows that fail agreed checks. A staging query can retain raw fields while a separate output query applies approved transformations. A review query can expose the rejected records and the reason for rejection. Check that the permissions for this output match the sensitivity of the source data.

For example, mark a row for review when its quantity is missing or its status is outside the approved list. Keep a reason that distinguishes a missing value from an unrecognized status. A reviewer can then send the exception to the correct owner. Avoid silently discarding an error merely to make the refresh complete.

Decide how the main report behaves when exceptions exist. A financial report might require all rows to be resolved before distribution. An operational dashboard might show a provisional total with the excluded count. Document the decision and display the relevant warning where the recipient will see it.

Reconcile the counts. If the source has 240 lines and the accepted output has 236, the review output should account for four lines when the rule excludes exactly those rows. Check identifiers to ensure a line cannot appear in both outputs or disappear from both. A matching count alone can conceal an unexpected duplicate.

## Review a changed export

A supplier may introduce a new column or rename an existing one. Compare the current headers with the prior approved extract. Determine whether the new field changes the meaning of an existing measure. A column called Amount may switch from a tax-inclusive amount to a pre-tax amount while retaining the same name.

Review steps that reference missing columns and steps that expand nested tables. A renamed field can break a transformation, while a changed value can flow through without an error. Record the source change and consult the owner before revising the business definition.

Test the modified query against a small fictional dataset that includes ordinary records and the changed cases. Include an unknown status, an empty quantity and an identifier with leading zeros. Compare the actual output with results calculated independently. Preserve the test inputs with the query review record.

## Release and monitor

Refresh the reviewed query in the intended environment. Confirm the connection credentials and privacy settings through the organization's approved process. Do not place passwords or access tokens in the review notes. A refresh that succeeds under one person's account may fail for the person responsible for routine reporting.

Compare source and output counts, totals and exception counts. Review a sample of individual rows against the source. Record the query version, source period, reviewer and outcome. If the result is provisional, identify the owner and the condition that must be met before final release.

For the next refresh, repeat the checks when the source changes or the report definition is revised. Keep a history of exceptions and approved fixes. This gives the team a way to distinguish a recurring source defect from a new transformation problem.

## Build a repeatable check for order lines

Consider a fictional export with the columns OrderID, LineNumber, Quantity, UnitPrice and Status. The owner confirms that OrderID and LineNumber together identify a line. Create a test file with two lines for order 00427 and one line for order 00428. Give the first two lines quantities of two and three and a unit price of ten. Give the third line a quantity of one and a price of twenty. All three have the completed status.

The expected line count is three and the expected extended amount is seventy before any tax or discounts. Calculate the amount as quantity multiplied by unit price for each line. Compare the resulting amounts of twenty, thirty and twenty with the query output. Keep the expected results in a separate review sheet so the calculation under review cannot generate its own answer key.

Add a fourth line with a quantity of NA. Refresh the test query and inspect the conversion error. Determine whether the row remains in the staging query and whether the review output includes the reason. The accepted output should still contain the original three lines if the approved rule sends the fourth line for review. The reconciliation should account for all four source lines.

Add a fifth line that repeats the key of the first line with a different quantity. Decide how the source owner expects duplicate keys to be handled. A duplicate may reflect a corrected line in a later export, and the export may include an update timestamp that determines the current record. Removing duplicates without an approved rule can retain the wrong version.

Group the staging data by the key fields and count the rows in each group. Inspect groups with a count greater than one. If the export includes multiple versions, verify the timestamp and any tie-breaking rule. Test two versions with equal timestamps so the query exposes the ambiguity rather than selecting a record arbitrarily.

When the checks work on the small file, run them against the approved full extract. Capture the source count, accepted count, review count and duplicate count. The duplicate count may describe groups rather than rows, so label the measure clearly. Keep the source period with the figures to support later comparison.

## Review joins before expanding results

A query may merge order lines with a product table to obtain a product name. Check the product key and the intended relationship before expanding the merged column. If each product key is unique, each order line should find at most one product. A duplicated product key can multiply order lines when the matching table is expanded.

For a small test, create two order lines for product P10 and one for P20. Put one P10 record and one P20 record in the product table. A left outer merge from order lines to products should preserve all three order lines when the product keys are unique. Verify the line keys and amounts after expansion.

Now add a second P10 record to the product table. The expanded result can contain five lines because both P10 order lines match two product records. Compare totals before and after expansion. If the extra product record represents another language or a historical version, include the approved language or effective-date rule in the lookup design.

Add a product key that does not exist in the reference table. A left outer merge can retain the order line with missing product details. Decide whether the report can display a review marker for that line. An inner merge can drop unmatched lines, so count those keys separately when completeness matters.

Keep the original key fields in the review output. Check that text normalization has not merged distinct identifiers. Removing punctuation from a product code may create a collision if the supplier uses punctuation to distinguish items. Discuss ambiguous values with the source owner and preserve the original code alongside any approved normalized form.

## Make refresh failures understandable

A scheduled refresh can fail because a source file moved, a credential expired or a schema changed. Start with the refresh error and identify the first failing query. Check the source location through the approved connection settings. Avoid copying credentials into tickets or sharing them in a chat with an AI assistant.

If a column was renamed, compare the new export specification with the previous one. Update the earliest relevant step in a working copy and inspect downstream steps. A changed type can affect sorting, grouping and matching even when the refresh completes without an error.

If a source is temporarily unavailable, retain the last successful refresh time with the published report. Tell recipients whether the existing figures are stale. Follow the team's incident process if the report drives decisions that cannot wait for the next scheduled refresh.

Record the resolution in the query's change history. Include the failing step, the source version and the tests used to confirm the repair. A later reviewer should be able to distinguish a source outage from a change in the report's logic.

## Use an AI assistant in the review

Give the assistant a description of the expected schema and a fictional example that includes a known defect. Ask it to identify which steps could change row counts and which checks would reveal a problem. Review its suggestions against the actual query. A plausible explanation may overlook a custom function or a filter applied earlier in the sequence.

For example, ask the assistant to explain why a merge could increase the count. Supply the three-line test and the duplicate product key. Compare its expected count with the count calculated from the matching records. If the explanation assumes unique keys, show the duplicate case and revise the review notes.

Keep customer names, employee identifiers and confidential prices out of prompts unless the organization's approved service and handling rules permit their use. A fabricated dataset can demonstrate the transformation without exposing the underlying records. Save the approved query and test results in the controlled project location.

## Review the published output

Open the report that consumes the query and confirm its filters. A correct staging query can feed a report that excludes a branch or an entire period. Compare the report's displayed totals with the approved query output for the same filters. Check the report's refresh time against the query refresh time.

Choose a few records from the beginning, middle and end of the source extract. Follow each key through the accepted or review path. Include a record with a boundary date and one with an unusual but valid value. Record any exception and identify who owns its resolution.

When the output is approved, retain the source specification and the tests with the query version. Set the review frequency according to how often the source changes and how the report is used. Repeat the checks after a supplier changes the export or a team changes the business definition.

## Document the transformation decisions

An analyst inheriting a query needs to understand why a step exists. Give important steps descriptive names where the editor permits it. A name such as Convert order date using source locale helps distinguish a business decision from an automatically generated type conversion. Record the source specification or owner decision in the accompanying review notes.

Consider a text cleanup step that trims status values. Document whether the source owner approved trimming leading and trailing spaces. Test a value with an internal space to ensure the cleanup preserves its meaning. Keep the original value in the review path when an unrecognized status needs investigation.

A filter deserves the same attention as a calculation. Suppose the report excludes canceled orders. Capture the number of canceled lines separately and confirm that the filter uses the intended status field. An order may have a completed line and a canceled line, so filtering by the overall order status can produce a different result.

Inspect data types after combining files. A sample file may contain only whole numbers while a later file includes fractional quantities. If the transformation converts quantities to whole numbers, compare the result with the source specification. Choose the type that represents the approved unit of measure and rerun the tests.

For an investigation, preserve a copy of the original query definition through the team's versioning procedure. Make changes in a working copy and compare outputs using the same source extract. Record which differences are expected. If the correction changes an earlier report, refer the decision about historical corrections to the report owner.

Maintain the test file alongside the query documentation in the approved project location. Include the expected results for each case and the date the case was introduced. Remove real customer details from examples before sharing them with colleagues who lack access to the source system.

## Interpret the profiling indicators

The profile distinguishes distinct values from unique values. Distinct values are the different values present in the column. Unique values occur exactly once. For a column containing A, A and B, there are two distinct values and one unique value. This distinction matters when testing whether a candidate key repeats.

A column can have a high percentage of valid values and still contain a serious business error. A negative quantity may be a valid number and an invalid sale under the approved rules. Add a business check for the permitted range and inspect the exceptions. Record whether negative quantities represent returns before deciding which rows require review.

A useful review report shows each check, its scope and the number of affected rows. Include the extract date and the query version. If the source is partitioned, record the date range for each partition and reconcile the combined totals. Ask the report owner to approve any temporary exception before distributing figures that omit affected records.

## See also

## References

- Microsoft. (n.d.). [Using the data profiling tools](https://learn.microsoft.com/en-us/power-query/data-profiling-tools). Microsoft Learn.
- Microsoft. (n.d.). [Dealing with errors](https://learn.microsoft.com/en-us/power-query/dealing-with-errors). Microsoft Learn.
- Microsoft. (n.d.). [Common authoring issues in Power Query](https://learn.microsoft.com/en-us/power-query/common-issues). Microsoft Learn.