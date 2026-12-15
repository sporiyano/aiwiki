# Checking product variants in an AI-assisted catalog

A shop sells the same work shirt in three sizes and two colors. Its catalog contains six sellable combinations, but a generated product feed gives every combination the same identifier. The online store and advertising system may then disagree about which item a customer selected. A careful review distinguishes the product family from each sellable variant and verifies the data against the actual catalog.

## Identify the product family

Ask the catalog owner how the business defines a product and a variant. A family can group items that differ by size or color. The individual item remains the unit a customer selects and the warehouse fulfills. Record the family identifier and the identifiers for its sellable combinations.

For the fictional shirt, list the actual combinations in the catalog. Two colors and three sizes suggest six combinations, but a particular size may be unavailable in one color. Do not create a variant merely because the other combinations exist. Check the approved product records before generating the feed.

Distinguish the internal stock keeping unit from a manufacturer identifier and from a marketplace's product ID. The same value may serve more than one purpose only when the relevant system permits it. Ask the catalog owner which identifier is stable across updates. Record how the systems map their identifiers.

Google Merchant Center documents an item group ID for grouping variants in product data. It describes submitting variants separately with a shared group value. Check the current product data specification for the destination and target market. Requirements can depend on the listing type and product attributes.

## Build the mapping

Create a worksheet with one row per sellable variant. Include the source item ID, family ID, size, color, availability, price and destination URL. Add the source version and export date. Use the values approved in the catalog and document any mapping to the destination's field names.

For example, the small blue shirt might have source ID SH-B-S and the large blue shirt SH-B-L. Both belong to family SH-01. The destination's item identifiers should distinguish the two rows while the group identifier connects them. Check that the identifiers remain stable when the price changes.

Do not reuse a retired item's identifier for an unrelated product without reviewing the receiving system's rules. Historical orders and reports may still reference the old item. Ask the catalog owner how retired items are represented and when their identifiers can be reused, if ever.

Review attributes that distinguish the variants. A size label may refer to different sizing systems in different markets. Record the approved size convention and any required supporting field. A color name should describe the actual option shown to customers. Avoid inventing a color from a product photograph.

## Use AI to prepare a proposed mapping

Give an approved assistant a sanitized catalog extract and the destination's field definitions. Ask it to propose a mapping and flag missing or conflicting values. Require it to preserve the source identifiers. Instruct it to leave unknown attributes unresolved instead of generating plausible values.

Check each proposed field against the source. An assistant may treat a marketing name as a variant identifier or infer a size from a description. Review the exact source field and record corrections. Keep the proposed mapping separate from the approved export.

For a large family, compare the number of source variants with the number of proposed rows. Investigate omissions and duplicates using the source identifiers. Matching totals alone do not prove that every row corresponds to the correct item. One duplicated row can conceal a missing variant.

Restrict the assistant's access to the data needed for the task. Supplier costs and customer order details may be unnecessary for a public product feed. Remove them from the extract unless the approved process requires them. Keep the actual publishing credentials in the authorized integration.

## Validate identifiers and attributes

Check that every destination item ID is unique within the required scope. Check that every group ID refers to the intended family. Two unrelated products should not be grouped because their names share a word. Review families with unusually many variants and those with only one remaining item.

Look for duplicate combinations within a family. If two rows have the same size and color, determine whether another attribute distinguishes them. The products may differ by material or package quantity. Ask the catalog owner to confirm the distinction before merging or deleting a record.

Check the landing page for each selected variant. Follow the submitted URL and verify the displayed option, price and availability. If the page opens a default variant, confirm whether the destination supports a link that selects the intended option. Record the final URL and the observed selection.

Compare the product image with the selected option. A blue shirt listing should display an image appropriate to the blue variant under the destination's requirements. Ask the content owner to resolve missing images. Do not generate a replacement image that changes the appearance of the actual product.

## Review price and availability

Prices can differ across variants. Read the price from the approved variant record and confirm the currency. If the storefront applies a market-specific price, select the correct market before comparing it with the feed. Record the time of the check because prices and stock can change.

Availability should reflect the sellable variant. A family can be in stock while the selected size is unavailable. Ask the inventory owner how reservations, incoming stock and backorders are represented. Map those states according to the destination's documented values and the business's approved selling rules.

For a fictional example, the small blue shirt has twelve units available and the large blue shirt has none. A family-level total of twelve cannot establish that both variants are available. Verify each row against the relevant inventory record and the public selection.

If the feed and storefront update at different times, record their timestamps. Ask the integration owner whether an approved synchronization interval explains the mismatch. A persistent difference may require a correction to the mapping or the update process. Check a later sample after the authorized fix.

## Review destination diagnostics

Use the destination's approved diagnostics interface to inspect rejected items and warnings. Record the affected item identifier, reported issue and date. Check the source and submitted value before changing the catalog. A warning can reflect a field-format issue or an inconsistency between the feed and the landing page.

For a missing group attribute, examine the family mapping. Confirm that the item is genuinely a variant under the destination's rules. If the mapping is correct but the export omitted the field, fix the export process and regenerate the affected rows through the approved workflow.

When an item is rejected for conflicting price information, compare the feed, landing page and relevant market. Record which source is current and who confirmed it. Do not change a price solely to make the diagnostic disappear. Route a genuine pricing discrepancy to the authorized owner.

## Publish and verify

Have the catalog owner approve the corrected mapping and export version. Submit through the established integration. Record the submission identifier and time. Check the destination's processing result after the documented processing interval.

Inspect a sample of public listings when available. Confirm that selecting a variant leads to the intended page and that its attributes match the catalog. Record the scope of the review. A successful upload does not establish that every item was accepted or displayed as intended.

If a correction affects a family, review all its variants. Changing a group identifier on one row can leave the other rows attached to the old group. Check the complete family after processing. Keep the previous export and correction record according to the business's retention policy.

## Maintain the mapping

Assign an owner for changes to catalog fields and destination requirements. When a new size or color is added, verify the new identifier, image and page selection. When a variant is retired, follow the destination's supported removal or availability process. Record the effective date.

Test a fictional family before changing the export logic. Include an unavailable variant, a missing attribute and two products with similar names that should remain separate. Ask a colleague to compare the output with the approved source records. Record the test results and the version of the mapping.

Review a sample of accepted items as well as rejected ones. An accepted feed can still describe the wrong sellable option. Track recurring discrepancies by source field so the owner can correct the mapping at its origin. Keep the review record linked to the export version.

## Trace a variant through the systems

Choose one sellable item and follow its identifier from the catalog to the export and the destination. Record each transformation. The catalog may store a numeric key while the feed uses a public item code. Check the approved mapping between them. Ask the integration owner whether the public code can change and how historical references are preserved.

For a fictional example, a jacket family has medium and large sizes in navy and gray. The gray large is not offered. The source contains three sellable records. A generated cross product of sizes and colors produces four rows, including the nonexistent gray large. Compare source identifiers rather than treating every possible combination as a product.

Inspect the three expected rows individually. Confirm that each has its own item identifier, the same appropriate family identifier and the correct distinguishing attributes. Open the source page using the selected option. Verify that the displayed price and stock state belong to that option. Record the time because inventory can change during the review.

If a product has a bundle option, ask the catalog owner whether the bundle is a separate product under the destination's rules. A package of three may have a different fulfillment unit from a single item. Do not group unrelated packages solely because the title is similar. Record the decision and the source field that supports it.

## Review destination requirements

Keep a mapping document for the specific destination. Record the official field name, required format, source field and transformation. Include the date the requirements were checked. A field that is optional for one listing type may be required for another. Ask the feed owner to verify the rules for the markets being served.

Google's product data documentation describes the item group ID and related variant attributes. Review the current instructions for the relevant listing. Check whether the destination expects additional identifying options. Record any source field that cannot be mapped confidently and assign it to the catalog owner.

A destination may impose a maximum field length. If a source identifier exceeds it, consult the approved mapping rules. Truncating identifiers can create collisions. Ask the integration owner to define a stable mapping and check uniqueness across the complete export. Preserve the relationship so later updates target the same item.

Check capitalization and whitespace according to the destination's rules. Two source codes that differ only in case may collide in a receiving system that treats them as equivalent. Test the actual mapping with fictional examples. Record the accepted normalization and any exceptions.

## Review descriptions and images by option

An AI-generated description can introduce a feature that applies to only one variant. For example, a large model may include an additional pocket while the small model does not. Compare the proposed text with the approved specification for each item. Remove unsupported claims through the editorial process and record the source used.

A family image can be appropriate for a general page while a selected variant requires a different view. Check the destination's image requirements and the actual catalog assets. Confirm that a color-specific image matches the selected item. If no approved image exists, ask the content owner for the permitted fallback.

Check the ordering of options on the landing page. A user may select size first and color second. Test the intended combination from the submitted link. A redirect that drops the selection can send a customer to a different price. Record the final selection and the address used for the test.

For mobile review, repeat the selection on a narrow screen. Check that the option label and availability message remain visible. If the page resets the selected option when a customer changes another field, capture the sequence and refer it to the storefront owner. Retest the corrected path.

## Diagnose inconsistent updates

A feed may be generated from yesterday's catalog while the storefront uses current inventory. Record the export time and the page check time. Ask the integration owner about the expected update interval. If the difference persists beyond the approved interval, examine the synchronization records.

Suppose a price change applies at midnight in the store's local zone. A feed generated in another zone may apply the change early. Check the source effective time and the export's time-zone handling. Record the intended instant and the observed values. Correct the scheduling rule through the approved integration process.

When a variant is discontinued, check how the destination expects it to be removed or marked unavailable. Coordinate the change with the catalog owner. Verify the processing result after the update and inspect the public listing where possible. Retain the old identifier for order and reporting references according to the business's records rules.

## Verify a correction

For each corrected family, compare the complete source and destination mappings. Check that unchanged variants retain their identifiers. Review price, stock and selection links for the affected rows. Ask a second reviewer to trace one item from the catalog through the exported record to the landing page.

Record unresolved destination warnings separately from confirmed errors. A warning may require investigation without establishing that a customer saw an incorrect listing. Keep the evidence and assign an owner. Close the issue after the authorized reviewer confirms the correction and the destination has processed the intended version.

## Build a controlled export test

Create a fictional catalog with one family containing two variants and another family containing a single product. Give the first family distinct colors and the same size. Include a retired variant in the source with an explicit status. Record which rows the export should include and how retirement should be represented.

Run the export in the approved test environment. Compare the actual identifiers and fields with the expected rows. Check that the retired item follows the documented removal rule. Verify that the unrelated product does not receive the first family's group identifier. Record the mapping version used.

Change the price of one variant. Confirm that the export changes only the intended price and retains the stable item and family identifiers. Change the stock status of the other variant and verify the resulting availability value. Ask the integration owner to review unexpected changes in the output.

Test a missing required attribute. The export should follow the documented exception process. Record whether it rejects the row or routes it for review. Check that the integration does not invent a value from another variant. Test a source record with an identifier that conflicts with an existing destination item.

## Reconcile a family after an update

Compare the source family with the destination's processed records. Use item identifiers to find missing and unexpected rows. Check the group identifier for every accepted item. Record whether the destination is still processing the submission before treating an absent item as a rejection.

If an item appears under the wrong family, trace its mapping. Check whether the source family identifier changed or the export applied an incorrect transformation. Ask the catalog owner to confirm the intended grouping. Correct the mapping through the normal release process and inspect the next processed result.

Retain a sample of the submitted values and destination diagnostics in the approved operational store. Remove unnecessary confidential fields from review copies. Link the correction to the relevant source version so a later reviewer can distinguish a catalog change from an export defect.

## Review generated attribute suggestions

An assistant may propose attributes by reading descriptions. Treat those suggestions as unverified until checked against the source specification. A product name containing the word lightweight does not establish a particular weight. A description mentioning a blue background does not establish that the product itself is blue.

Ask the catalog owner to supply missing technical values. Record the source document and effective date for each approved correction. If a value remains unknown, follow the destination's rules for missing optional fields or hold the item for review. Avoid turning a generated suggestion into a factual product claim.

For a large catalog, review a sample stratified by product type and by the fields that changed. Include items with similar titles and different specifications. Record the selection method and any errors. Expand the review when a mapping defect could affect a wider group of items.

## Check the customer selection path

Start from the actual submitted link in a browser without an administrator session. Record the option selected on arrival. Change the size and observe whether the color remains selected. Then return to the original combination. Check the price, availability and product identifier displayed at each step.

A customer may share a link after selecting a variant. Test the shared address in a fresh session when the storefront supports that behavior. If it opens a different option, ask the storefront owner to review the approved linking method. Do not assume a session-specific selection will survive in a shared URL.

For a correction involving a discontinued option, check the message displayed to the customer. The page should follow the business's approved policy for unavailable products. Verify that an alternative option is clearly identified if offered. Record the public result and the effective date of the catalog change.

Keep a review sample covering different markets when the business publishes regional feeds. A size name or currency can differ by market. Confirm the mapping for each affected destination before closing a shared export issue.

## Review the next export

After correcting a mapping, inspect the next scheduled export as well as the immediate repair. A manual correction in the destination may be overwritten by the next feed. Check the source transformation and confirm that the approved values persist.

Ask the feed owner to document how rejected items are retried. A corrected row may need to wait for the next processing cycle. Record the submission and processing times, then verify the destination result. Keep the issue open if the source correction has not reached the public listing.

For a recurring discrepancy, compare the affected records with a known correct family. Identify the field transformation that differs. Test the correction on fictional items before changing the shared export logic. Record which families require another review after release.

## See also

- [Drafting accurate online product descriptions with AI](Drafting-accurate-online-product-descriptions-with-AI.md)

## References

- Google. (n.d.). [Item group ID](https://support.google.com/merchants/answer/6324507). Merchant Center Help.
- Google. (n.d.). [Product data specification](https://support.google.com/merchants/answer/7052112). Merchant Center Help.
