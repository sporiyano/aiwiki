# Reviewing OCR results from scanned documents

A small distributor receives delivery notes as scanned PDFs. Staff need quantities and order references entered into a receiving system. Optical character recognition, or OCR, can turn the visible characters into text that software can search and process. A recognition result can still contain a wrong digit, a missing line or text attached to the wrong field. Review the extracted values against the image before using them to update business records.

This example uses fictional documents and an approved document processing service. The service may return text, positions and confidence information. The available fields depend on the product and configuration. Check the service documentation and the organization's data handling rules before uploading any document.

## Prepare the source

Identify the document owner and the purpose of the extraction. A receiving clerk may need a delivery reference, product code and quantity from each line. The sender's decorative logo and a handwritten note may be irrelevant to that task. Write down which fields are required and what each represents.

Retain the original file in the approved location. Record its source, receipt date and version or file identifier. A corrected delivery note may arrive after the first scan. Keep the relationship between the versions so the receiving team can identify which one it used.

Inspect the pages visually. Check orientation, cropping, contrast and legibility. A scan can cut off the rightmost quantity column or combine two pages in the wrong order. Ask for a replacement when the required information is missing. Image enhancement cannot recover characters that were never captured.

For a PDF containing a text layer, check whether the text can be selected and whether it matches the visible page. Some PDFs contain an older OCR layer that differs from the image. Record whether the process will use the existing text or run recognition again.

## Review recognition output

Run the approved extraction on a test copy. Save the service version, processing options and document reference with the result. Keep the page number and position for each value when the service provides them. These details let a reviewer return to the original field.

OCR identifies text; a separate extraction stage may decide which text belongs to a field. The characters in a document can be recognized correctly while the quantity is assigned to the wrong product. Inspect field mapping and table structure as well as character accuracy.

Suppose the source shows order reference 00427 and quantity 18. The result contains 00472 and 18. The quantity is correct, but the reference could identify a different order. Compare the reference with the source image and verify it against the authorized order system.

Confidence values are estimates supplied by a model. Their meaning and scale depend on the service. A high score does not prove that a field is correct. Determine review thresholds from representative documents and the consequences of mistakes. For an order reference, the owner may require a human check regardless of score.

Check whether every expected page and table row appears in the result. A service may recognize a header and footer as ordinary text. Repeated page headers can become false table rows if the extraction process does not account for them.

## Validate business rules

Define permitted formats for each field. A product code may contain leading zeros and letters. A quantity may need to be positive and expressed in the unit shown on the document. Avoid converting a code to a number simply because most examples contain digits.

Compare extracted references with the authorized source system. A matching reference is useful evidence, but it may still belong to the wrong delivery. Check the supplier and date where the business rule requires them. Record unmatched and ambiguous references for review.

For totals, calculate the expected amount from the approved line values and compare it with the document. Differences can reflect tax, discounts or rounding. Ask the document owner which components belong in the total before treating a discrepancy as a recognition error.

Keep original extracted values alongside corrections. Record the reviewer, time, reason and source location. A corrected value should remain traceable to the page that supports it. If the page is ambiguous, request confirmation from the document owner.

## Route uncertain documents

Separate documents ready for the next approved step from documents requiring review. The review queue should identify the document, page, field and reason. Give reviewers access only to the documents required for their work.

A missing required field may prevent a receipt from being posted. An optional note may be left blank under the approved rule. Document the difference and test the routing with examples of both. Do not replace an unknown quantity with zero to make the import succeed.

For a document with several valid lines and one unresolved line, establish whether partial processing is allowed. A receiving system may require the whole delivery to remain pending. If partial processing is permitted, record which lines were posted and prevent a later retry from posting them again.

## Test a representative set

Select approved examples covering the suppliers, layouts and scan conditions the team actually receives. Include clear scans, rotated pages, faint print and a multi-page table. Use a separate set of documents to evaluate changes after tuning.

Have a reviewer transcribe the required fields from the images into an answer key. Compare extracted values with that key. Count correct fields and total fields for each field type. Record missing fields and extra rows separately.

A field accuracy figure can conceal an important error. If 99 of 100 fields match but the incorrect field is the order reference, the document may still require review. Report results by field and document as well as the overall count.

## Review a two-page delivery note

Consider a fictional delivery note with reference DN71. The first page contains products A10 and B20, and the second contains C30. Each page repeats the column headings. The source quantities are 12, 4 and 8. The expected result contains three item rows and a total of 24 units when the units are comparable.

The extractor returns four rows because it treats the repeated heading as an item. It also reads the second quantity as 40. Inspect the page positions for both anomalies. Correct the row mapping in a working copy of the extraction configuration and compare the new result with the source.

Check the individual product codes before reconciling the quantity total. A correct total could conceal two errors that cancel each other. For example, a quantity overstated by four and another understated by four leave the same total. The receiving system needs the correct quantity for each product.

For a document with two separate units, such as cartons and individual pieces, avoid adding the values directly. Obtain the approved conversion factor for each product and record the source of that factor. If the factor is missing, route the line for review. A guessed conversion can create an incorrect inventory adjustment.

Suppose a corrected version of DN71 arrives after the first version was processed. Compare the document identifiers and revision information. Identify which fields changed and whether the receiving system already contains the original quantities. Use the approved adjustment process to correct the record and retain the link to both versions.

## Inspect tables and reading order

A scanned table can have wrapped descriptions, merged cells and handwritten annotations. Check how the service represents rows and columns. A description that continues on a second line should remain associated with the original product where the source layout establishes that relationship.

A page footer may contain a page number that resembles a quantity. Use the field position and surrounding labels to verify the mapping. If the layout changes between suppliers, test each layout independently. A configuration tuned for a fixed position may fail when a supplier adds a column.

For a multi-column document, reading order can differ from the visible order. Inspect the extracted text around each boundary. A text stream that joins the bottom of one column to the top of another can attach a note to the wrong order. Retain page coordinates where available to support review.

If the source contains handwriting, check whether the service supports it for the relevant language and document type. Review handwritten corrections against the document owner's approval process. A crossed-out quantity and a handwritten replacement may require confirmation even when both values were recognized.

## Set review thresholds from evidence

A confidence score should be evaluated against actual outcomes for the service and document population. Collect a representative set with reviewer-verified fields. Group results by field type and score range. Count the cases that match the answer key and the cases that do not.

For a fictional sample, suppose 90 order references have scores above a proposed threshold and two are wrong. The threshold would have allowed both errors through if no other checks applied. Consider the cost of a wrong reference and whether a source-system match or human review is necessary.

Keep a separate evaluation set when adjusting the threshold. Reusing every example for tuning can make the final result look better than performance on new documents. Record how the sample was selected and identify suppliers or scan conditions that were absent.

A threshold can change the workload for reviewers. Estimate the number of documents routed to review using the actual sample distribution. Ask the team whether it can handle that volume. If the queue grows, investigate recurring document defects and discuss improved source files with suppliers.

Record the threshold and the reason for its approval. Reassess it when the service version or document layout changes. A threshold that worked for clear printed documents may perform differently on low-resolution scans.

## Review privacy and retention

Check which fields the service receives and where results are stored. Delivery documents may contain names, addresses and contact details. Use an approved service and configuration for the document's classification. Confirm retention and access settings with the responsible owner.

For a demonstration, create a fictional delivery note using invented names and references. Avoid uploading a real document to an unapproved account. If a reviewer needs the original scan, provide access through the controlled document location.

Keep operational logs focused on document references, status and error categories. A full extracted text log can duplicate sensitive material. Follow the organization's retention rules for both original images and extracted values.

Review who can approve corrections. A reviewer may be permitted to correct a transcription while a business owner must approve a change to the underlying order. Record the distinction in the workflow and test that the correction path preserves the approval history.

## Handle failures during processing

A service may return a partial result when a document cannot be fully processed. Compare the reported page count with the source. If a page is missing, determine whether the input was incomplete or processing failed. Keep the document pending until the required fields are accounted for.

When a job is retried, use the document reference and version to identify the existing work. Check whether any receiving records were already created. Coordinate a safe recovery with the receiving system owner before posting the same lines again.

For an unreadable field, record the reason and request a clearer copy through the approved channel. If the supplier confirms the value separately, retain that confirmation under the organization's recordkeeping procedure. Do not infer a quantity from a similar prior delivery.

A corrected extraction should be checked against the original page. Review adjacent fields because changing a table boundary can affect more than the field that first failed. Compare the entire affected row and the document's expected row count.

## Prepare an operational handoff

Document the accepted input formats, required fields, validation rules and review paths. Include the service configuration reference and a fictional test set with expected results. Identify the owners of the extraction configuration and receiving system.

For each release, record the test period, documents reviewed and errors by field. Include examples of rejected and accepted cases using fictional or approved redacted data. Note which document types remain outside the evaluated scope.

After release, review a sample of accepted documents as well as the review queue. Reviewing only rejected documents cannot reveal errors that passed the checks. Record the sampling method and refer material discrepancies to the owner.

When the source layout changes, add an example to the test set and repeat the relevant checks. Keep the previous layout while it remains in use. Record the date of the change and the outcome of the review so the team can interpret older records.

## Compare two extraction approaches

A document owner may consider a text layer and a fresh OCR result. Select representative files and compare both against the visible pages. Record the method used for each file. A text layer can preserve characters accurately while its reading order differs from the layout.

For a fictional invoice, the visible total is 150 dollars. The text layer contains 150 and a later OCR result contains 180. Locate both values on the page and inspect whether the text layer belongs to an older revision. Verify the correct value with the document owner before updating the accounting record.

Measure the effort required to resolve exceptions for each approach. Record processing time, review time and the number of fields requiring correction. Include the cost of preparing scans where relevant. A method that works well on clear invoices may require additional review on handwritten delivery notes.

Keep the evaluation set and result in the approved project location. Document the service configuration and any language setting. Ask the owner to approve the method for the evaluated document types. Route unsupported layouts to the established manual process.

## Review an extracted address

An address can span multiple lines and contain a unit number. Compare the complete address with the source and check whether the extraction assigned the unit to the correct field. A postal code that looks valid can still belong to the wrong address.

If a separate customer record supplies the address, establish which source is authoritative for this transaction. A delivery address may differ from the billing address. Ask the owner to resolve conflicts before updating either record.

For a correction, record the page and field location without copying the full address into a general ticket. Keep the detailed evidence in the restricted document system. Verify the corrected destination in the authorized receiving process.

## Review the final import

Before releasing the extracted data, compare the number of documents received with the number processed, pending and rejected. Check that the categories account for every document version. A retry should remain linked to the original job so it cannot inflate the number of documents received.

Compare the accepted line count and business totals with the receiving system. Investigate unmatched identifiers. If the import succeeded for some lines before a failure, identify those lines and use the supported recovery procedure for the remainder.

Record the final import reference and the reviewer. Keep the original document reference, approved corrections and exception decisions together under the retention policy. This record allows the next reviewer to follow an extracted value back to its source.

## Check a difficult product code

A supplier may print a product code containing the letter O next to the digit zero. In a low-resolution scan the characters can look similar. Compare the image with the approved product catalog and check the supplier's reference. If two catalog entries are plausible, ask the document owner to confirm the code.

Do not let an automatic correction choose the more frequent product without an approved rule. A familiar code can be wrong for this shipment. Record the ambiguous field and the evidence used to resolve it. When the source is corrected, compare the remaining line fields again.

For recurring ambiguity, ask whether the supplier can provide a digital export with stable identifiers. Test that export against a sample of the visible documents. Keep a mapping between the source fields and the receiving system and document any conversion rules.

## Measure review effort

Record how many documents were processed automatically, sent to review and left unresolved. Define whether a document with several problems counts once or once per field. Track the time spent reviewing exceptions separately from service processing time.

In a fictional batch of 50 documents, 40 pass the checks and ten require review. If two of the reviewed documents remain unresolved, record eight resolved and two pending. Check the accepted documents through the agreed sampling process to detect errors that the automated rules missed.

Compare the results with the team's acceptance criteria. A change that reduces review volume can increase the number of incorrect accepted fields. Review both outcomes before approving a new threshold or extraction configuration. Record the decision and the evidence used.

## Keep corrections reproducible

When a reviewer corrects a value, retain the original extraction and the approved replacement. Link both to the source page. Record whether the correction changed a transcription, a field mapping or a business record. Each change may require a different approval.

If the same error recurs across documents, investigate the common layout or processing step. Add a representative example to the test set and compare the revised result with the answer key. Preserve the previous configuration reference so the team can understand earlier imports.

## Verify a multi-document batch

A supplier may send several delivery notes in one PDF. Determine where each note begins and ends before extracting fields. A repeated reference on a continuation page can help identify the document, but verify the page sequence and any missing pages.

Suppose the batch contains two notes with different delivery references. Check that the final page of the first note has not been attached to the second. Compare each note's line count and total against the visible pages. Record the source page range with each extracted document.

If the split is uncertain, route the affected pages for review. A valid product code on the wrong delivery can create a plausible but incorrect receipt. Confirm the document boundary with the owner before posting either affected receipt.

Keep the batch identifier in the processing record. If a replacement arrives for one note, identify the affected document version and follow the receiving system's adjustment procedure. Check whether the other note was already processed successfully.

For each document type, record the expected language and units. Test a page in a different language or with an unfamiliar unit. The workflow should route the document according to the approved exception rule when it cannot interpret the required fields reliably.

## See also

## References

- Microsoft. (n.d.). [Optical character recognition](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-ocr). Microsoft Learn.
- Microsoft. (n.d.). [Transparency note for Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/document-intelligence/transparency-note). Microsoft Learn.