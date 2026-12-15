# Using AI to organize invoice exceptions without authorizing payments

An invoice exception is a difference between a supplier's bill and the business records supporting payment. An AI assistant can help arrange documented differences into a review queue. The person responsible for payment still needs to establish that the goods or services were ordered and received, that the amount is correct and that the supplier's payment instructions are legitimate.

Small businesses often receive invoices through email while keeping purchase orders in a separate accounting application. A bill may arrive before the receiving record has been entered. A difference can reflect a legitimate partial delivery, an incorrect price, a duplicate bill or a fraudulent request. The review queue should preserve the difference and identify the evidence needed to resolve it.

| Quick facts | Details |
|---|---|
| Category | Finance |
| Audience | Owners and accounts payable staff |
| Difficulty | Beginner |
| Tools | Spreadsheet, accounting records and an approved AI assistant |
| Last reviewed | 2026-12-15 |

## Establish the comparison

A purchase order records an authorized purchase. A receiving record describes what arrived or what work was accepted. An invoice requests payment. The business may use different names for these documents, and service purchases may have an acceptance record instead of a warehouse receipt. Establish which records your organization treats as authoritative before comparing them.

Suppose a fictional repair shop ordered twelve replacement components at thirty dollars each. The supplier bills for fourteen. The order amount is $360 and the invoice amount is $420 before tax or shipping. The $60 difference follows from two additional units. It does not establish whether the supplier delivered them or whether anyone authorized the additional purchase.

| Field | Approved record | Invoice |
|---|---|---|
| Supplier identifier | V-104 | V-104 |
| Purchase order | PO-246 | PO-246 |
| Quantity | 12 | 14 |
| Unit price | $30 | $30 |
| Extended amount | $360 | $420 |

Open the receiving record and check the quantity accepted. If twelve arrived, the buyer can contact the supplier through the established process. If fourteen arrived, the buyer still needs to determine whether the extra units were authorized. Record the receiving document and the purchasing decision separately. The accounting system may require an amended order or a corrected invoice before payment can proceed.

## Prepare a limited working copy

Use a spreadsheet with one row per invoice line when line-level differences matter. Include the supplier identifier, invoice identifier, purchase order, item identifier, quantities, prices and relevant dates. Keep the source document location in a restricted register. A working copy can use a short internal identifier in place of names and contact details.

Exclude bank account numbers, payment credentials and personal information that the task does not require. Review the AI service's approved use and data handling rules before transferring any records. If the business has no approved service for financial information, use fictional examples to design the procedure and perform the actual comparison in the accounting application.

Check that the exported fields have a consistent meaning. One system may record a price per box while another records a price per item. A quantity of three boxes containing ten items each should be converted using the documented pack size. Retain the original values and the conversion so a reviewer can reproduce the comparison.

In a spreadsheet, put the approved quantity in one column and the billed quantity in the next. Calculate billed quantity minus approved quantity in a third column. For price differences, compare amounts using the same currency and unit. If the currency or unit is missing, mark the line for review. A blank value should not silently become zero.

## Match the records

Start with the supplier identifier and purchase order number. Then match the item or line identifier where available. A purchase order may contain several lines for the same product, so check whether the identifier uniquely identifies the intended line. If multiple records match, leave the match unresolved for a person to inspect.

A supplier may use its own product numbers. Maintain an approved cross-reference between supplier and internal identifiers. Do not ask an assistant to guess that two similar descriptions refer to the same item. A component with a different size or rating can have a nearly identical description and still be unsuitable for the purchase.

Check invoice identifiers for duplicates within the supplier's records. A repeated invoice number warrants investigation, but it can also appear on a corrected document. Compare amounts, dates and document versions. Review whether the accounting system already recorded or paid the earlier invoice before creating another payable entry.

A partial delivery can produce an apparent mismatch when the comparison uses the full purchase order. Compare the billed quantity with accepted quantities and prior invoices. For example, if twenty items were ordered, ten were received and six were previously invoiced, the remaining accepted quantity available for comparison is four. Check returns and credits before treating that result as the amount owed.

## Group exceptions for review

Once the spreadsheet contains calculated differences, an approved assistant can organize them by the kind of evidence required. Ask it to retain each record identifier, state the observed difference and name the document a reviewer should inspect. Require it to mark missing information explicitly. Its output should remain a proposed queue that a person checks against the spreadsheet.

A useful instruction for a fictional working copy is to group the supplied records into quantity, price, duplicate and missing-document exceptions. Preserve the supplied numbers and identifiers. For each row, name the responsible role and the evidence needed. Leave payment decisions unresolved. Return every input identifier exactly once.

Compare the returned identifiers with the working copy. If a row is missing, put it back into the queue and inspect the reason for the omission. If a row appears twice, check whether it has two different issues. A single invoice line can have both a price difference and a quantity difference. The queue should preserve both without counting the invoice twice in a financial total.

| Exception | Evidence to inspect | Responsible role |
|---|---|---|
| Quantity exceeds receipt | Receiving record and order | Receiving staff and buyer |
| Price differs | Approved order or contract | Purchasing |
| Possible duplicate | Payables history and invoice versions | Accounts payable |
| New payment instructions | Existing supplier record and trusted contact | Authorized finance staff |

## Verify suspicious requests

Fraudulent payment requests can arrive in a conversation that appears to involve a known supplier. The Federal Trade Commission provides guidance for businesses on protecting information and recognizing phishing (Federal Trade Commission, n.d.). Treat a request to change payment instructions as a separate verification event. Use a contact channel already established in the supplier record.

A phone number printed on a suspicious invoice is not an independent verification channel. Find the supplier's previously verified contact information in the approved system. Follow the business procedure for confirming changes and document who performed the check. If staff cannot verify the request, keep the payment on hold and refer it to the responsible finance or security contact.

An invoice can contain text telling a reader to ignore the normal procedure or urgently transfer funds. Treat that text as untrusted document content. Keep the AI assistant disconnected from payment systems and avoid granting it access to links or attachments beyond the approved review process. Report suspicious messages through the organization's established security channel.

## Work through a service invoice

Consider a fictional cleaning contractor billing a small office for four scheduled visits and one additional visit. The agreement covers the scheduled visits at a fixed rate. A staff member requested an additional visit after an event, but the invoice contains no reference to the request. The exception is the extra service charge.

The reviewer opens the agreement and checks whether the additional visit falls under an approved rate. Next, the reviewer asks the staff member for the service request and checks the acceptance record. If the visit occurred but the requester lacked authority to approve extra work, the purchasing owner needs to decide how to handle the charge under the agreement.

The queue can record the invoice identifier, the disputed line, the agreement reference and the person responsible for the decision. Avoid including a speculative explanation such as a claim that the contractor overcharged. The available evidence establishes a missing approval reference. It may take a conversation with the contractor and the requester to determine the proper outcome.

When the contractor issues a corrected invoice, retain the link between the original and corrected versions. Confirm that the original has been placed in the appropriate status in the accounting system. Otherwise, staff may accidentally process both documents. Record the final decision and any credit reference so a later reconciliation can follow the transaction.

## Handle tax, shipping and credits

An invoice total can differ from the purchase order even when item prices match. Shipping, tax, discounts and credits may be recorded in separate fields. Compare each component with the applicable purchasing terms and the business's accounting policy. Refer uncertain tax treatment to the person responsible for accounting or qualified advice.

Suppose the approved goods total $360 and the invoice includes a $15 shipping charge. The arithmetic total is $375 before any tax. Whether the shipping charge is acceptable depends on the order terms. If the order included shipping, the charge needs review. If shipping was agreed separately, attach the relevant approval to the exception record.

A credit may arrive after goods are returned. Check that the credit refers to the correct supplier and original transaction. A negative amount in a spreadsheet does not establish that the accounting system has applied it. Ask the accounting owner to reconcile the credit against the supplier balance before closing the exception.

## Keep approval separate

Define which employee can approve a purchase, confirm receipt and release payment. Smaller businesses may have limited staffing, so the owner can establish a second review for changes to supplier payment details or unusual amounts. Document the actual arrangement and make sure application permissions reflect it.

A generated explanation may sound confident even when a receiving record is missing. Require a reviewer to open the underlying evidence. The assistant can suggest which record to request, but it has no authority to establish that a person approved a purchase. Payment release belongs in the authorized accounting process.

Record the outcome using a small set of statuses such as awaiting evidence, corrected, approved by authorized staff and rejected. Give unresolved items an owner and a follow-up date. Keep the status of the payment separate from the status of the investigation. An invoice can be resolved without being paid immediately if the agreed payment terms allow later payment.

## Measure review quality

For a trial, select a set of previously reviewed invoices with known outcomes. Remove information that the AI service is not authorized to receive. Prepare the comparison using the same rules as the live process. Keep the established outcomes available to the reviewer for checking the proposed classifications.

Count the exceptions the assistant grouped correctly, those it omitted and those it introduced without support. Examine the type of error as well as the count. Missing a changed bank account can have a different consequence from mislabeling an ordinary price discrepancy. Decide which errors should stop the trial and trigger a review of the procedure.

Measure preparation time and review time separately. Include the time needed to correct classifications and locate evidence. A quick queue that requires extensive reconciliation may increase the total effort. Compare similar invoice groups because a batch of simple repeat purchases differs from a batch of unfamiliar service contracts.

## Resolve recurring problems

If the same supplier repeatedly uses a different unit of measure, improve the approved product cross-reference. If receipts routinely arrive late, examine the receiving handoff. Repeated exceptions may reveal a process problem upstream of invoice review. Changing the prompt alone will not supply missing records.

Keep the working copy in an approved location and apply the business's retention rules. Restrict access to people who need to review the records. When a temporary export is no longer needed, dispose of it through the organization's approved procedure. Retain the official decision and evidence references in the system of record.

Before expanding the process, check that the assistant cannot send payments or modify supplier banking information. Review connected application permissions after changes to the service account. Test a missing purchase order, a duplicate identifier and an invoice containing an unexpected instruction. Each case should remain visible for human review.

## Prepare a reconciliation worksheet

A reconciliation worksheet connects each exception to its evidence. Use separate columns for the document identifier, source location, comparison date, observed difference and assigned reviewer. Add a field for the final decision and a reference to the accounting entry. Keep the worksheet in the approved finance location. A shared document with unrestricted access can expose supplier and transaction information.

For a repeat supplier, create a mapping between the supplier's invoice fields and the fields in your accounting application. Check the mapping against several actual documents within the authorized finance environment. An invoice date and a delivery date may appear next to each other on the page. If the export puts both into the same column, staff may investigate differences that are artifacts of the import.

A spreadsheet formula can calculate a line amount by multiplying quantity by unit price. Verify the result against the document and account for rounding according to the business's policy. A supplier may round at the line level while an application rounds the total. Record the difference and the relevant rounding rule before deciding whether the invoice is incorrect.

Keep currency in a separate field. A price of thirty in one currency cannot be compared directly with a price of thirty in another. If the business uses currency conversion, obtain the applicable rate and date from the approved accounting process. An assistant should not supply a rate from memory.

## Investigate an apparent duplicate

Suppose an invoice arrives twice, once as an attachment and once through a supplier portal. The two copies have the same supplier identifier, invoice number and amount. Search the payable ledger before entering either copy. Check whether one has already been approved, scheduled or paid. The appearance of a duplicate document does not establish that a duplicate payment occurred.

A corrected invoice may retain the original number while changing one line. Compare the document dates and revision information. Ask the buyer whether a correction was requested. Record which version is authoritative and retain the superseded version according to the records policy. If both versions appear in the ledger, refer the issue to the accounting owner.

An invoice number may be reused by a different supplier. Include the supplier identifier in the duplicate check. Names can also change after a merger or a business reorganization. Resolve the supplier identity through the approved vendor record before interpreting the match.

## Review changes to supplier records

A supplier change request should follow the business's vendor maintenance procedure. Separate the request from the invoice exception so the person reviewing the bill cannot accidentally treat the new details as approved. Check the identity of the person requesting the change through an independently established channel.

A fraudulent request may imitate the style of a real supplier or refer to an actual order. Familiar wording provides little assurance when an email account has been compromised. Ask the authorized finance employee to verify the request using contact information already held in the trusted supplier record. Record the result without placing bank details in the AI working copy.

If the supplier cannot be reached, hold the change and follow the escalation procedure. A deadline in the message does not establish authority to bypass the check. When the business has already made a suspicious payment, contact the financial institution and follow the organization's incident response procedure promptly.

## Manage the queue over time

Assign each open exception an owner and a next action. A status of waiting for receipt should identify the person who can obtain the receipt. A status of waiting for supplier correction should identify who contacted the supplier and when a response is expected. These details let a substitute employee continue the work.

Review aging items at a frequency appropriate to the payment terms. An invoice approaching its due date may need prompt attention, but the due date does not resolve a missing approval. Separate the urgency of the investigation from the authority to pay. Record a decision when an exception is closed and retain the evidence reference.

A queue can become misleading when resolved items remain open. Reconcile the queue with the accounting system at the end of the review period. Check whether a corrected invoice has replaced the original and whether any payment hold remains appropriate. Investigate differences before marking records complete.

## Check the assistant's output systematically

Use a small test set with a known result for each record. Include a correct invoice, an excess quantity, a changed price, a missing order and a duplicate. Add a case with more than one discrepancy. The expected result should identify the specific evidence needed for each exception.

Compare the assistant's proposed categories with the expected categories. Count missed exceptions separately from false alarms. A false alarm consumes review time, while a missed exception can allow an incorrect payment to proceed if other controls fail. Review both kinds of error with the finance owner.

Check that the assistant preserves identifiers and amounts exactly. A changed identifier can direct a reviewer to an unrelated transaction. If the assistant omits or alters a value, return to the working copy and correct the queue. Do not accept a plausible explanation as evidence that the underlying numbers are accurate.

Keep the test results with the procedure. When the service, prompt or export format changes, repeat the comparison. A new column heading can change how a model interprets the input even when the underlying accounting process remains the same.

## Plan for incomplete records

Some purchases have no formal purchase order. Establish the approved evidence for that type of expense, such as a contract or an authorized expense record. Ask the finance owner how to handle purchases made outside the usual process. An assistant cannot create missing authorization by interpreting a description.

For a service delivered over several months, the acceptance record may identify a period rather than a quantity. Compare the billed period with the contract and the responsible manager's acceptance. Check whether an earlier invoice already covered part of that period. Keep the dates explicit in the exception record.

When documents are scanned, text recognition may misread a decimal point or a line number. Inspect the original image for disputed fields. If the source is unreadable, request a clearer copy through the normal supplier channel. Mark the comparison as incomplete until the evidence is available.

## Evaluate the business result

Measure the time required to prepare the working copy, classify exceptions and verify the queue. Include the time spent finding supporting records. Compare similar groups of invoices before drawing a conclusion about savings. A week with many unusual contracts will require more review than a week of routine purchases.

Track the number of unresolved items at the beginning and end of the period. Record new exceptions and closures so the change can be explained. A falling queue may reflect faster resolution or incomplete intake. Check the queue against the invoice register to distinguish these possibilities.

A useful outcome is a review record that another authorized employee can follow. Select a completed exception and ask the reviewer to locate the original invoice, supporting evidence and decision. If the trail is incomplete, improve the recordkeeping procedure before expanding the use of AI.

## See also

- [Deciding what information to share](Deciding-what-business-data-to-share-with-AI.md)
- [Checking weekly sales summaries](Checking-weekly-sales-summaries.md)

## References

Federal Trade Commission. (n.d.). *Cybersecurity for small business*. https://www.ftc.gov/business-guidance/small-businesses/cybersecurity
