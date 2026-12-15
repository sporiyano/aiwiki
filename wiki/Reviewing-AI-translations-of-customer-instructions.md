# Reviewing AI translations of customer instructions

A retailer sends customers instructions for returning a product. The team wants a translated version for another language audience. Machine translation can produce a draft quickly, but a reviewer needs to check the instructions against the approved source and the terminology used in the destination market. A fluent sentence can still direct a customer to the wrong form or change an eligibility condition.

This example uses fictional return instructions. Work with an approved translation service and a qualified language reviewer. The business owner remains responsible for the policy being translated. Confirm the intended language and regional audience before starting.

## Prepare the source

Identify the approved source document and its effective date. Record its version and owner. A draft policy can differ from the one customers currently follow. Resolve conflicting source instructions before translation begins.

Review the source for ambiguous wording. A sentence that tells a customer to return a package within 30 days needs a clear starting event. Ask whether the period begins on purchase, delivery or another approved date. Record the decision in the source.

Separate customer-facing text from system identifiers. A product code, URL, form field or placeholder may need to remain unchanged. Give the translator a list of protected strings and explain where they appear in the interface.

Identify required terminology. A return authorization may have a specific approved name in the destination language. Provide the terminology list and examples of previously approved text. Check that the list applies to the current product and region.

## Produce a controlled draft

Use the organization's approved service and follow its data handling rules. Remove customer-specific information when it is unnecessary for translation. Record the source version, target language and service configuration with the draft.

Google Cloud Translation documents options for translating text through its supported services. Check the documentation for the selected interface and language pair. Available models and features can vary. A service's language detection may be useful for mixed inputs, but confirm the source language when it is known.

Keep the source and target text aligned by paragraph or interface key. A reviewer should be able to locate the sentence that supports each translation. Preserve identifiers so the translated strings can be returned to the correct application fields.

Do not publish the first draft automatically. Route it to the designated reviewer with the source, terminology list and intended audience. Record the review status and any unresolved questions.

## Verify meaning

Read the source and translation together. Check who performs each action, what they must do and when. Pay particular attention to negatives, exceptions and conditions. A translation that changes must to may can alter the procedure.

For a fictional instruction, customers must request authorization before mailing an item. A draft tells them to mail the item and then request authorization. The order is wrong. Correct the translation with the reviewer and verify the sequence against the policy.

Check quantities, dates and units. A local date format may differ from the source. Verify the actual date and avoid changing a numeric identifier when adapting a display format. Ask the owner whether units or currencies should be converted or retained.

Review names of forms and buttons against the localized application. A literal translation of a button label may not match the label customers see. Open the approved test interface and verify the actual text.

## Verify the rendered page

Place the approved translation in a staging copy of the page. Review text expansion, line breaks and the layout at supported screen sizes. A longer button label can be clipped by a fixed-width component.

Follow the return procedure in the test environment using fictional data. Check the destination of each link and the behavior of each form. Verify that a translated instruction points to the correct localized workflow.

Record defects separately from translation decisions. A clipped label may require a layout change. A missing condition requires a wording correction and review. Assign each issue to its responsible owner.

## Approve and release

Obtain the required language and policy approvals for the exact target version. Record the effective date and the source version it translates. Release through the normal content process and check the public or authorized page.

Keep the previous approved translation under the organization's retention rules. If the source changes, identify the affected strings and send them through the appropriate review. A translation can remain fluent while becoming outdated.

Maintain a register of languages, source versions, target versions and approvals. Record any language that is still pending. The content owner can then decide whether to retain the prior page, publish an approved fallback or delay the release.

## Review a complete return instruction

Consider a fictional source instruction. A customer must obtain a return authorization before shipping an item. The customer has 30 days from delivery to request authorization. The source also directs the customer to the Return Request form.

Review each requirement separately. The translation must preserve the need for authorization, the sequence and the date from which the period is measured. Check that the form name matches the localized interface. A translated name that sounds natural may lead customers to a form they cannot find.

Ask the reviewer to explain the translated instruction in the source language where practical. Compare that explanation with the approved meaning. A back translation can expose a difference, but it cannot replace a qualified review of the target text.

Test boundary cases with fictional dates. A customer who receives an item on June 1 and requests authorization on the final permitted day should receive the outcome specified by the policy owner. Confirm the counting convention with the owner. The translation should use the same rule.

Check the exception for a damaged item if the policy contains one. An exception placed in a footnote can be omitted during translation or separated from the relevant instruction. Verify that the target page presents the exception where the customer needs it.

## Preserve placeholders and links

An application may insert a reference into a text string at runtime. A placeholder such as {order_id} must retain the syntax expected by the application. Give the translator an example of the rendered sentence and identify the protected portion.

A language may require the inserted value to appear in a different position. Check the application's localization format before changing the string. Use the supported placeholder mechanism and ask the developer to review any grammatical requirement the format cannot represent.

Inspect translated links. The visible label can change while the destination remains the same or points to an approved localized page. Open each link in the test environment. Confirm that the destination corresponds to the intended policy and region.

For a form submission message, verify the text shown after success and after a validation error. A translation of the success message must not appear when the request was merely received for review. Test each state using fictional records.

## Manage terminology

Maintain a terminology list with the source term, approved target term, context and reviewer. Include product names that remain unchanged and terms that have different meanings in different workflows. Record the effective version of the list.

A return authorization and a refund may be separate business actions. Review translations that use the same term for both. If the target language needs an explanatory phrase, obtain the policy owner's approval and apply it consistently.

Check related pages and emails. A customer may move from instructions to a confirmation email and then to a status page. Inconsistent terminology can make the customer think the system has created a different request.

When a term changes, identify affected content. Ask the language owner whether historical messages need updating or whether the change applies only to new material. Record the effective date and the reason.

## Review regional formats

Identify the target locale with the content owner. A language can be used in several regions with different conventions for dates, numbers and addresses. The organization may maintain separate content or use a common language version with regional fields.

Check a displayed date against the underlying date. A numeric date can be read in different orders. Use the site's approved date formatting and verify that a customer can identify the deadline. Preserve identifiers whose punctuation has a system meaning.

Review currency and units. A translated price should match the approved offer for the destination market. Converting a currency is a business decision with its own source and effective date. Ask the owner to supply the approved value.

For addresses, verify the fields required by the destination form. A translation that labels a postal code as a state can confuse the user. Test a fictional address using the approved form validation.

## Handle a source update

Suppose the policy changes the request period from 30 to 45 days. Identify the source strings and documents that mention the period. Search the translation register for each affected locale and version.

Send the changed source and its context to the language reviewer. Check the translated sentence, examples, headings and any downloadable guide. A changed number in one paragraph can leave an older deadline in a linked example.

Record the date when the new policy becomes effective. Ask the owner how to handle requests from before that date. Verify that each locale uses the approved transition rule and that the publishing schedule matches the policy.

If a translation cannot be approved before the effective date, refer the decision to the content owner. The owner can select an approved fallback under the organization's process. Record which language pages use the fallback and when they will be reviewed.

## Use a terminology test set

Create a small set of fictional sentences that exercise common terms and difficult conditions. Include an authorization request, a completed refund and a request that is still pending. Give each case an expected meaning approved by the business owner.

Translate the set using the proposed service configuration. Ask the language reviewer to check the terms and meaning. Record errors by category and compare them with the previous configuration using the same source set.

A service may perform well on ordinary descriptions and poorly on short interface labels. Review the results by content type. Include labels whose meaning depends on the screen and sentences containing a negative or exception.

Keep the approved test set and results in the controlled project location. Repeat the relevant tests after a model or terminology change. Record which languages and document types were evaluated.

## Review a customer journey

Walk through a fictional customer request from the translated landing page. Read the instruction, open the form, enter a test reference and submit it in the approved test environment. Record the language shown at each step.

Suppose the landing page uses the approved term for authorization, while the form calls it a refund. Check the actual behavior of the form. If it only requests authorization, the refund label can imply that money has already been returned. Refer the terminology and interface issue to the content and product owners.

Check the confirmation message. It should describe the state the system actually reached. A request received for review is different from a request approved. Verify the message for an unsuccessful submission as well as for a successful one.

Inspect the support contact and help links. A translated page may point to a support channel that does not serve the target language. Verify the approved contact details and operating hours with the regional owner. Test the destination using the authorized route.

## Review structured content

A translation project may use a file of interface keys and values. Preserve the keys and review only the values intended for translation. Check that the output contains every required key and no unexpected keys. Compare the count of source and target entries.

Some strings contain plural forms or conditional sections. The target language may require different forms from the source language. Use the application's supported localization format and involve the developer when the existing structure cannot express the required cases.

Test values of zero, one and several items in the localized interface. Check the rendered sentence and the inserted quantity. Review right-to-left layout where relevant, including the placement of identifiers and punctuation. Record the device and language settings used for the test.

For a translated document, inspect page breaks and tables after export. Text expansion can separate a warning from the step it applies to. Review the final PDF or page rather than relying on the translation editor's preview.

## Investigate a reported misunderstanding

A customer may report following an instruction that produced an unexpected result. Obtain the page and language version where available. Record the time and the relevant wording under the organization's privacy rules.

Compare the displayed translation with the source version effective at that time. Determine whether the issue came from an outdated translation, an ambiguous source or an incorrect rendering. Ask the language and policy owners to review the evidence.

If the wording needs correction, follow the approved content release process. Check related messages that reuse the same string. A correction to shared terminology can affect other pages, so review those uses before release.

Record the correction, approval and effective time. If affected customers need a clarification, refer that decision to the authorized customer service owner. Keep the incident reference linked to the translation change.

## Use an assistant during review

An assistant can compare two text versions and identify changed numbers, terms and conditions. Provide approved content or fictional examples under the organization's data handling rules. Ask it to cite the relevant source passage for each concern.

Verify each reported difference with the source and target text. A model can miss an error when both sentences are fluent. The qualified language reviewer should assess meaning and natural usage in the destination language.

Ask the assistant to identify placeholders and links that differ. Check the result with the application's supported validation tools. An automated comparison may flag an intentional change in word order, which the developer and language reviewer can assess.

Keep a record of the tool configuration and review scope. Record which checks were automated and which were performed by a qualified reviewer. An automated pass does not establish that every instruction is accurate.

## Close the localization release

Prepare a release record for each locale. Include the source version, translation version, reviewer, policy approval and tested destination. Record unresolved issues and the approved fallback for any page not ready for release.

Check the live page after the content system publishes it. Confirm that the language selector opens the intended version and that the page uses the approved text. Follow a test link through to the corresponding form.

Maintain a list of linked documents and emails that share the policy. Update their translations under the same effective-date rule. Record any item awaiting approval and identify its owner.

For the next change, compare the new source with the previously approved version. Send affected sections and their surrounding context for review. Retain the prior translation reference so historical customer communications can be interpreted.

## Check an edited source and target pair

Suppose the source changes from request authorization to obtain authorization. The first describes submitting a request and the second may imply approval has already occurred. Ask the policy owner whether the intended action changed. A literal update can shift responsibility to the customer without clarifying the actual process.

Compare the approved source with the translated form's instructions. If approval occurs later, ensure the target tells the customer how to check the decision. Verify the status page and the notification wording. Record the source decision and the revised target text.

For a translated help article, inspect examples that contain sample identifiers. Keep the example format consistent with the product's accepted input. If the source shows a fictional order number, the translated example should remain fictional and should not be mistaken for a required fixed value.

Ask a reviewer unfamiliar with the draft to follow the instructions using the test environment. Record where the reviewer hesitates or reaches a different page. Compare the observed path with the approved procedure. This test can reveal terminology problems that a sentence-by-sentence review missed.

Resolve the findings with the language and product owners. Repeat the affected path after correction and retain the result with the release record. Record any supported browser or device that remains untested.

## Review approval and accountability

A language reviewer can confirm wording while the policy owner confirms the underlying rule. Record both decisions when the organization's process requires them. If reviewers disagree about a source term, resolve the source meaning before approving the translation.

For each target version, retain the approved source reference and a record of material decisions. A translation generated from a superseded source needs a comparison with the current source. Mark affected sections and obtain the necessary review before release.

Check the publishing configuration for the locale. The language selector should point to the approved page, and links from the page should remain in the intended regional workflow. Verify the fallback for missing translations with the site owner.

Keep a record of the test cases and results. When a service configuration changes, repeat cases involving important conditions, protected identifiers and terminology. Compare the outcomes with the approved baseline and record any new errors.

For an urgent policy change, identify the languages affected and the effective date. Ask the owner to approve the interim customer communication. Track the remaining translations until they are approved and verified on the site.

## Verify a translation memory match

A translation tool may reuse a previously approved sentence. Check the context of the match. The same source word can refer to a financial charge or a battery charge. A prior translation for one context may be wrong in the other.

For a near match, inspect the changed portion of the source and the corresponding target. A change from before to after can reverse a sequence even when most of the sentence is identical. Have the language reviewer approve the complete target sentence.

Record the approved match and its context in the organization's terminology or translation management process. Keep rejected suggestions out of the approved library. When a shared entry changes, identify the pages that reuse it and verify their context.

## Review a downloadable guide

A localized guide may be distributed as a PDF alongside the web page. Compare its version and effective date with the approved source. Check headings, tables and page breaks in the exported file. Confirm that a warning remains associated with the instruction it qualifies.

Open the guide from the localized page using the intended access path. Verify the link target and language. Record the released file reference with the page approval and repeat the check when the source guide changes.

## See also

## References

- Google. (n.d.). [Translating text](https://docs.cloud.google.com/translate/docs/translate-text). Google Cloud Documentation.
- W3C. (n.d.). [Internationalization tag set](https://www.w3.org/International/its20/). World Wide Web Consortium.