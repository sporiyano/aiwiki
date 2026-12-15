# Checking CSV exports for spreadsheet formula injection

A business exports customer comments to a CSV file for review. Some comments originate outside the organization. When a spreadsheet application opens the file, it may interpret a value as a formula. The resulting behavior depends on the application, its settings and the value. An export review needs to consider both the CSV structure and how the recipient's spreadsheet interprets its cells.

This article describes defensive testing using harmless fictional data. Work with the application owner and security team in an approved test environment. Avoid opening unreviewed production exports in a spreadsheet during an investigation.

## Map the export path

Identify the source fields, export function and intended recipient. A comment entered in a public form may later appear in an administrative report. Record which users can supply or modify each field.

Identify the output format and the tools used to open it. CSV represents rows and fields as text. A spreadsheet can apply its own type detection when importing the file. A value that is ordinary text in the source application may receive a different interpretation.

Record the export's delimiter, encoding and quoting rules. Check whether the file is opened directly or imported through a data dialog. These paths can behave differently in the same application.

Ask which fields legitimately contain numbers or formulas. A negative amount can be valid business data. The export needs a field-aware handling rule that preserves the meaning of approved numeric values.

## Understand the risk

OWASP describes CSV injection as a risk when untrusted input is included in a spreadsheet-readable export. A spreadsheet may interpret certain leading characters as formula syntax. The precise behavior varies by application and import method.

CSV quoting protects field boundaries. It does not necessarily prevent a spreadsheet from interpreting the resulting cell as a formula. Review both serialization and spreadsheet behavior.

A safe test can use an arithmetic expression such as =1+1 in a field intended to contain literal text. The test asks whether the receiving application displays the literal characters or evaluates the expression. Use only approved fictional values in an isolated test.

Check leading whitespace and control characters under the supported application behavior. A value can be transformed by a later import step before interpretation. Test the actual export and recipient workflow rather than relying on a visual inspection of source text.

## Review the handling rule

Classify fields by their intended type. A quantity should be validated as a quantity. A customer comment should remain text. Reject malformed values or apply the organization's approved text-handling method for the target application.

An export can use a format that supports explicit cell types where the workflow permits it. Verify that the generated file stores untrusted strings as text and that the receiving application does not reinterpret them. Review the library's behavior for strings beginning with formula markers.

If CSV is required, consult the security owner's approved mitigation for the supported spreadsheet applications. Some approaches alter the displayed value or behave differently across applications. Document the limitations and test each supported import path.

Preserve the original source value in the authorized source system. Record any export transformation so a user can explain a difference between the source and the displayed report.

## Test the complete workflow

Create fictional records with ordinary text, commas, quotation marks, line breaks and a harmless formula-like string. Include a valid negative number in a numeric field. Record the expected display and type for each cell.

Export through the same code path used by the application. Inspect the file as text using an approved editor. Confirm that delimiters and quoting preserve field boundaries. Review the result in each supported spreadsheet environment using the approved test method.

Check whether the formula-like text remains literal. If it is evaluated, record the application version and import settings. Refer the result to the export owner and hold the affected release under the security process.

Verify that a correction preserves ordinary values. A mitigation that changes a negative amount into text can break totals. Test the numeric column and the text column independently.

## Release and monitor

Record the tested application versions, export version and results. Have the security and application owners approve the handling rule. Deploy through the normal change process and verify a fictional export from the released configuration.

Review changes when a new field or spreadsheet application is introduced. An export that was tested for one recipient may be opened through a different tool later. Maintain the test cases with the export's automated or manual checks.

If a report has already been distributed, follow the organization's incident process. Identify affected exports and recipients using approved records. Coordinate any replacement with the responsible owner.

## Separate file syntax from cell interpretation

A CSV field may contain a comma or a line break. The exporter can quote such a field and escape embedded quotation marks according to the chosen format. This preserves the intended field boundary when the recipient parses the file correctly.

Suppose a fictional comment contains the text =1+1. A properly quoted CSV field can still become a formula when the spreadsheet imports it. Inspecting the quotes in a text editor establishes the serialization, while a controlled import establishes the receiving application's behavior.

Record both observations. If the spreadsheet displays the number two, the cell was evaluated under that test condition. If it displays the literal text, record the import settings and application version. Neither observation establishes behavior for every spreadsheet product.

An export that is consumed by an automated system may have different requirements from a file opened by a person. Identify all supported consumers. A text transformation intended for one spreadsheet can change the value received by an automated importer.

## Classify fields before exporting

Consider an order export containing an identifier, quantity, amount and customer note. The identifier may contain leading zeros. The quantity and amount have approved numeric formats. The note is untrusted text supplied by a customer.

Write an export contract for each field. Record its source type, permitted values and intended representation. Check whether the exporter converts every value to a string and whether the receiving application then infers types.

For a note beginning with formula-like characters, apply the approved handling rule. For a legitimate negative amount, validate it as a number under the business format. A blanket transformation can make an amount unavailable to spreadsheet calculations.

If the workflow supports a workbook format, review the library's explicit text-cell interface. Some libraries automatically recognize strings as formulas. Check the library documentation and inspect the generated cell type using an approved tool.

Test the output after saving and reopening it. A user may resave a workbook as CSV and later open it again. That path can discard explicit type information. Document which workflows the security owner has approved and which need additional controls.

## Build a safe regression set

Create fictional notes containing ordinary text, a comma, a quotation mark and a line break. Add the harmless arithmetic example and values with leading spaces. Do not use executable commands, external references or production customer data.

Record the expected value and type for each output field. Include a negative numeric amount and an identifier with leading zeros. Compare the exported values with the source under the approved transformation rules.

Open the test output using the supported import procedure in the isolated environment. Record whether each text value remains literal. Inspect the actual cell type where the application exposes it. A displayed value can look correct while the underlying cell type differs.

Repeat the test with the approved direct-open workflow if users are permitted to use it. Record differences between direct opening and explicit import. If a supported path interprets untrusted text, refer the finding to the application and security owners.

For a mitigation, repeat the full set and compare both security behavior and data fidelity. Check the exact output of quotes and line breaks. Record any added characters and whether the recipient's downstream process expects them.

## Review an export change

A developer may add a new free-text column to an existing export. Review the field's origin and whether an external user can influence it. Apply the approved text-handling rule and add a test case before release.

A change to the CSV library can alter quoting or type conversion. Record the previous and proposed versions. Compare the generated files using the same fictional inputs and verify the supported recipient workflows.

An AI assistant can help draft a test checklist from a field inventory. Give it fictional examples and the approved handling rules. Review each suggested case with the security owner. Do not submit real customer comments to an unapproved model.

Keep the approved regression cases with the export code. Record the test environment, date and reviewer. An automated file check can verify serialization, while a controlled application test can establish the observed spreadsheet interpretation.

## Investigate an unexpected calculation

A recipient may report that a comment appeared as a calculated value. Obtain the export reference and the application version through the approved support process. Avoid opening the original file in an uncontrolled environment.

Inspect the relevant field as text using the approved investigation method. Determine whether the source value, export transformation or import behavior changed. Record the affected column and period without copying confidential comments into a general ticket.

Reproduce the behavior with a harmless fictional value. Confirm the result with the security owner. Review whether other exports share the same field or export component.

Correct the export through the normal change process. Verify the revised behavior and check ordinary numeric and text fields. Record the release and the affected historical exports for the owner's incident decision.

## Document the recipient instructions

If the approved workflow requires a particular import procedure, document the steps for recipients. Identify the column types that must be selected and the supported application versions. Verify the instructions with a test user.

A warning in a readme cannot establish that untrusted values will remain text. Review whether the export itself can enforce the approved representation. Record the remaining reliance on user behavior and the security owner's decision.

Keep the instructions with the export documentation. Review them when the application or export format changes. Verify the actual file and the documented procedure together.

## Verify a representative export

A fictional export has three rows. Each row contains an order reference, an amount and a comment. The first comment is ordinary text, the second contains a comma and the third contains the harmless arithmetic example. The amounts include a valid negative adjustment.

Record the expected fields before exporting. Inspect the raw file and compare its parsed rows with the source. Check that the comma remains within its field and that the negative amount is associated with the correct order.

Import the file using the approved test procedure. Verify the order references retain their leading zeros. Check the cell types for the amounts and comments. A comment that displays a numeric result has been interpreted differently from the intended literal text.

If the exporter applies a text prefix under the approved mitigation, record the resulting value. Test how the supported application displays it and how a later export represents it. A prefix can become part of the data in another system.

Review the expected behavior for a comment beginning with whitespace. The handling rule should account for the actual import path and any trimming performed by the receiving application. Record the observed result for each supported version.

## Review an AI-generated transformation

A team may ask an assistant to suggest code that cleans CSV fields. Provide the export contract and fictional values. Ask the assistant to explain which fields it changes and why. Review the proposed transformation with the application and security owners.

Inspect whether the code treats every field as text. A blanket change can alter numeric values and identifiers. Check the library's documented serialization behavior and the receiving applications' interpretation.

Use code review and controlled tests before deployment. Compare the generated file with expected output for ordinary and unusual values. A passing unit test for quoting does not establish that the spreadsheet will preserve a text cell.

Record the accepted change and the evidence supporting it. Keep credentials, customer data and internal export samples out of an unapproved AI service.

## Consider the downstream workflow

A finance team may open an export for inspection, then import it into another system. Document both steps. A mitigation that adds characters can affect the second system's matching rules.

Ask the importer owner which representation is expected. If the two consumers need different formats, consider separate approved exports. Record the intended consumer and handling rules for each format.

For a workbook export, inspect formulas and text cells with the supported library or review tool. Check that untrusted comments are stored as text under the approved design. Verify the file in the actual supported spreadsheet environment.

For an automated CSV consumer, validate fields against its schema. Confirm that a text comment is not executed or treated as a command by the importer. Refer unexpected interpretation to the integration owner.

## Review file distribution

Identify who can generate exports and who can retrieve them. Export permissions should match the sensitivity of the underlying records. Review shared storage and expiration under the organization's policy.

Record the export identifier, requesting role and date. Avoid retaining full customer comments in routine logs. Preserve the evidence needed for investigation in the approved restricted location.

If a vulnerable export was distributed, identify the affected versions and recipients through authorized records. Follow the incident owner's instructions for replacement and communication. Verify the corrected export before distributing it.

Review older scheduled exports that use the same component. A fix to an interactive download may leave a separate scheduled job unchanged. Record the scope of the review and the owner of any remaining correction.

## Maintain a test record

Keep source fixtures, expected field types and the supported application versions with the export tests. Record the test date, observed result and reviewer. Include the actual import settings used for each manual test.

When the organization adopts a new spreadsheet version, repeat the relevant cases. Changes to type detection can affect interpretation. Document differences and update the approved recipient instructions.

For a failing test, retain the safe fictional file and the observed behavior. Link the defect to the release change. Verify the correction with the full regression set before closing the issue.

## Review changes to the export contract

An integration may add a field called adjustment_reason. Determine who enters the value and how it is used. If staff can paste text from an external message, treat the field according to the same untrusted-text rules as other comments.

Update the export contract before releasing the field. Record its maximum length, intended type and approved handling. Test a value containing a comma and a value containing a line break. Confirm that the importer retains the correct number of columns.

Check the field in a file containing an older schema version. An automated consumer may expect a fixed column order. Coordinate the schema change with its owner and record the supported transition period.

For a scheduled export, inspect the actual delivered artifact under the approved test process. A developer's local test may use a different configuration. Verify the recipient's supported import path and record the deployed export version.

## Review a mitigation's effect on reporting

A text-handling rule can change what the recipient sees. Ask the report owner whether the displayed comment remains understandable and whether an added character affects search or matching. Record the permitted representation.

Test a comment that begins with a character requiring special handling and a comment where that character occurs in the middle. Verify the approved rule applies to the intended cases. Review ordinary text for unwanted changes.

For identifiers, compare the exported value with the source and the recipient's expected type. A leading zero lost during import can break a match even when formula handling works. Record separate results for security and data fidelity.

If the organization supports several spreadsheet applications, maintain a compatibility record. Include the application version, import method and observed result. Mark untested combinations explicitly and refer unsupported workflows to the export owner.

## Close the release review

Record the application change, test fixture version and approved consumer list. Attach the safe test results and identify any remaining limitations. Have the security owner approve the handling rule and the report owner approve the data representation.

After deployment, repeat the authorized fictional export through the production-equivalent delivery path. Check that the delivered file matches the approved representation. Record the release reference and the owner of ongoing review.

## Review a multi-line field

A comment may contain a line break followed by text that resembles a new row. Verify the export's quoting and the importer's parsing. A line break inside a quoted field should remain part of that field under the agreed format.

Compare the parsed record count with the source count. Inspect the order reference associated with the multi-line comment. A broken field boundary can shift values into a different row or column.

Check the formula-like test value after the complete import. An intermediate parser may remove whitespace or change a field's type. Record the behavior at the point where the recipient uses the value.

If the recipient imports the file into a reporting tool, verify the report's totals and displayed comments. A security correction should preserve approved numeric values and identifiers. Record any intentional text transformation in the export specification.

Review the contract with the report owner when a column is repurposed. A field formerly populated by a controlled list may become free text. Add an approved fictional example to the regression set and repeat the supported consumer tests.

## Check a correction across consumers

For a fictional export, compare the report totals before and after the approved correction. The numeric values should remain unchanged. Compare the text fields under the documented representation and record any intentional prefix.

Ask the importer owner to verify identifier matching. A value that displays correctly in a spreadsheet may differ from the string expected by the receiving system. Test a reference with leading zeros and one containing punctuation.

When the same file supports several consumers, record the result for each. If their requirements conflict, refer the format decision to the application owner. Verify the approved export for each intended destination before release.

Keep the safe regression file with the release record. Record the exact application version and import procedure used for each observed result.

If a test fails on a supported import path, record the precise application setting and refer the release to the security owner. Repeat the test after the approved correction.

## See also

## References

- OWASP Foundation. (n.d.). [CSV injection](https://community.owasp.org/attacks/CSV_Injection). OWASP Community.
- Shafranovich, Y. (2005). [Common format and MIME type for CSV files](https://www.rfc-editor.org/rfc/rfc4180). RFC 4180.