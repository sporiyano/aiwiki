# Writing accessible image descriptions with an AI assistant

An image description communicates information that a reader might otherwise obtain visually. On a product page, the useful description depends on what the image contributes to the surrounding text. An image showing the location of a control needs different information from a decorative background.

Alternative text, often called alt text, is a text alternative associated with an image in the publishing system. A reader using a screen reader may hear it while navigating the page. The description should serve the image's purpose in that context.

An AI assistant can suggest wording for an approved image or a description supplied by staff. The author needs to inspect the actual image and its context. A generated description can add objects, colors or relationships that are absent from the image.

| Quick facts | Details |
|---|---|
| Category | Graphics |
| Audience | Website editors and business staff |
| Difficulty | Beginner |
| Tools | Publishing editor and approved assistant |
| Last reviewed | 2026-12-15 |

## Determine the image's purpose

The W3C Web Accessibility Initiative provides a decision tree for choosing text alternatives based on an image's function (World Wide Web Consortium, n.d.). Begin by asking what information or action the image provides on this page.

An informative image conveys relevant information. A product photograph may show the shape of a handle that the surrounding text does not describe. A functional image acts as a link or button. Its alternative should communicate the action or destination.

A decorative image adds visual styling without contributing information. The publishing system may support an empty alternative text value for decorative images. Check the actual rendered markup and the accessibility guidance applicable to the page.

An image can serve different purposes in different contexts. A logo beside the company name may be redundant, while a linked logo may need an alternative identifying its destination. Evaluate the use on each page.

| Image use | Useful approach |
|---|---|
| Product detail | Describe the relevant visible feature |
| Search button | Identify the search action |
| Decorative divider | Use the editor's decorative setting where appropriate |
| Sales chart | Provide the key information and an accessible data alternative |

## Prepare the image for review

Open the image and the page where it will appear. Read the surrounding heading, caption and text. Identify what a reader would miss if the image were unavailable.

Check whether the image contains text. If the text is essential, ensure that its information is available in an accessible form. A complex chart may require a short alternative and a longer explanation or data table.

Review the business's permission to submit the image to an AI service. A photograph may contain personal information or confidential material. Use an approved service and remove unnecessary identifying details through the authorized process.

## Draft and verify the description

1. Identify the image's purpose and the information missing from adjacent text.
2. Prepare an approved image or a factual description for the assistant.
3. Ask for concise alternative text appropriate to the page context.
4. Compare every detail with the actual image.
5. Edit the wording and enter it in the publishing editor's alternative text field.
6. Preview the page and check the rendered result.

A fictional product page shows a kettle with a side handle and a visible water-level window. The surrounding text names the model. A useful alternative may describe the water-level window if that feature matters to the page. Check the image before asserting the window's markings or capacity.

An instruction can ask the assistant to describe only visible information relevant to the stated purpose. Supply the surrounding text and identify any details that must be checked. Ask it to flag uncertainty about small labels.

## Handle functional images

For a button, identify the action a user performs. An icon showing a magnifying glass can initiate search. The accessible name should communicate search when that is the actual function.

Check the control's existing accessible name. A visible text label may already provide the required information. Avoid adding redundant descriptions that cause confusing repeated announcements.

For an image link, open the destination in the approved test process. Describe the destination or action accurately. A generic description of the image's colors may leave the link's purpose unclear.

## Handle complex images

A chart can convey values and relationships that require more explanation than a short alternative can provide. Identify the chart's subject and provide an accessible description or data table near it.

Verify the data against the approved source. Check labels, units, time periods and the meaning of each series. An assistant may misread a plotted value or infer a trend that the data does not establish.

For a fictional chart showing monthly orders, a description can identify the reporting period and the observed change. Include the underlying values in an accessible table where appropriate. Check that the values match the plotted data.

## Review the published page

Preview the page with the publishing system's accessibility tools and, where appropriate, an authorized assistive technology test. Check whether the image has the intended alternative and whether adjacent text is repeated unnecessarily.

A caption is visible text near an image. It can provide context or attribution. Check how the caption and alternative work together for the actual page. A caption alone may leave the image's function unclear.

Record the image identifier, page, purpose and approved alternative. Review the description when the image or surrounding content changes. A reused image may need different text on another page.

## Measure and maintain quality

Review a sample of published pages for missing or inaccurate alternatives. Record errors by type, including irrelevant detail, omitted information and incorrect link purpose. Correct the page through the approved publishing procedure.

Keep source and approval records according to business policy. Avoid submitting private customer images to an unapproved service. A model's description needs human verification before publication.

## Write alternatives for different contexts

A product photograph can provide information about shape, arrangement or visible features. Decide which features the page needs to communicate. Avoid adding claims about durability or material composition that cannot be established from the image.

Suppose a fictional retailer shows a storage box with two side handles. The adjacent text already gives the model and dimensions. If the photograph demonstrates the handles, an alternative can describe their placement. Repeating the entire product title may add little information.

A comparison image can show differences between two products. Describe the relevant difference and identify which product has each feature. Check labels and orientation against the actual image. Avoid relying on color alone to distinguish items when other identifying information is available.

An image used as a link needs an alternative that communicates the destination. If a graphic links to the contact page, identify that purpose. When the link already contains sufficient text, check whether an additional image alternative creates a repeated accessible name.

A decorative image can be ignored by assistive technology when the page provides the appropriate empty alternative. Confirm the editor preserves the empty value. An omitted attribute can cause some software to announce a filename.

## Describe text within images

A poster may contain essential dates, locations and instructions. Make the information available as accessible text on the page. If the image alternative needs to convey text, preserve the important wording accurately.

An assistant may misread a small label. Compare its transcription with the original at a readable scale. Check dates and names against the approved source document. Ask the content owner about text that remains unclear.

Avoid using an image of text for information that can be presented directly as text where the design and applicable accessibility requirements permit. Review the page with the responsible accessibility owner.

## Prepare a bounded request

Supply the assistant with the image's intended purpose and the relevant surrounding text. If the service accepts images, confirm that the business has approved the upload. Otherwise provide a factual description prepared by an authorized person.

A request can ask for one concise alternative describing the relevant information. Tell the assistant to flag uncertain details. For a linked image, specify the verified destination and ask for wording that communicates the action.

For a fictional search control, the relevant information is that activating the control opens search. A description of a black circular handle may be visually accurate and still fail to communicate the action.

Compare the proposed wording with the actual control. Check whether another label already supplies the accessible name. Use the publishing system's appropriate accessibility controls and verify the resulting page.

## Review a complex chart

A chart can contain a title, axes, units and multiple series. Identify the question the chart answers. Prepare a short alternative identifying the chart and provide a nearby description or data table for the important values.

For a fictional chart, monthly orders are 20, 25 and 30 across three months. A description can report that orders increased across the displayed period. It cannot establish why the increase occurred.

Check the chart against the source data. An assistant may confuse units or misread a scale. Verify each value and the order of the months. If the chart compares several categories, ensure the description identifies the series correctly.

A data table should include clear headers and units. Check that it is accessible in the actual publishing system. Provide enough information for a reader to understand the relationship the chart communicates.

## Review maps and diagrams

A diagram can show a process with several branches. Describe the sequence and the conditions that determine each branch. Verify the connections against the approved process document.

For a fictional order workflow, an order with missing information returns to review. A complete order proceeds to an authorized approval step. The alternative should preserve the condition rather than describing every order as approved.

A map may communicate locations and routes. Identify the information the page requires, such as the location of an accessible entrance. Provide the relevant location information in text and verify it with the site owner.

Do not infer accessibility features from a map symbol without checking its meaning. Ask the responsible owner to confirm the current information before publishing directions.

## Maintain a description register

A publishing team can record the page, image identifier, purpose, alternative and review date. Include a reference to the approved image version. Keep different alternatives for uses that communicate different information.

When a photograph is replaced, review the alternative again. A new image may show a different feature. Check whether the surrounding text changed and whether the description remains useful.

For a reused image, inspect each context. A product photograph used in a category listing may serve a different purpose on a detailed product page. Confirm the link destination where the image is interactive.

Review published pages after a template change. A content management system may store the alternative correctly while a template omits it from the rendered page. Inspect the output using the approved accessibility testing process.

## Test descriptions with reviewers

Prepare a small set of pages covering informative, functional, decorative and complex images. Ask reviewers to identify each image's purpose and the information a reader needs. Compare the proposed alternatives with the actual pages.

Record cases where a description repeats nearby text or omits the action of a link. Ask accessibility specialists to review uncertain cases. Use the findings to improve the editorial procedure.

When testing with assistive technology, record the browser, application and configuration. Check the sequence of announcements as a user navigates the page. A successful test applies to the configuration examined.

Keep a manual editing route available when the assistant cannot interpret an image reliably. A staff member with access to the source can prepare the alternative and submit it for review.

## Enter alternatives in a publishing editor

Open the approved page in the content management system. Select the image and locate the alternative text field in its settings. The field name and location depend on the editor. Check the system's documentation when the controls are unfamiliar.

Enter the reviewed description. For a decorative image, use the system's appropriate decorative option where available. Check that the rendered page provides the intended empty alternative. Do not type the word decorative into a field that screen readers will announce.

Save a preview and inspect the page. Confirm that the image appears in the expected context and that its alternative is associated with the correct image. A media library can supply a default description that differs from the one intended for a specific page.

If the editor stores a single description for every use, consider whether the image serves the same purpose everywhere. Ask the publishing owner how to provide context-specific alternatives. Check other pages before changing a shared media record.

Record the page and image version with the approval. When the page is released, inspect the actual destination. A template or later edit can change how the description is rendered.

## Review a product comparison

A fictional catalog compares two storage containers. The first has a side handle and the second has a recessed grip. The page uses photographs to illustrate the difference in handling.

Write alternatives identifying the relevant visible feature for each container. Check which image belongs to which model. The description should preserve the distinction when the images are read in page order.

If the surrounding text already describes the handles fully, assess whether the image adds further information. Avoid repeating identical wording without considering the reading experience. Review the page with the accessibility owner when the purpose is unclear.

A generated description may claim that one handle is stronger. The photograph cannot establish strength. Check the approved specification if the page needs that claim and keep the alternative focused on the image's purpose.

For a product with a scale drawing, verify every dimension against the approved drawing. Include units and identify which dimension applies to which part. Provide the full information in accessible text when the drawing carries essential specifications.

## Review an image containing a process

A process diagram can show steps, decisions and outcomes. Prepare a text equivalent that identifies the starting condition and the possible paths. Check each connection with the approved procedure.

Suppose a fictional diagram shows an order being checked for completeness. Complete orders move to review, while incomplete orders return for correction. A description should preserve both outcomes and the condition that selects the path.

If the diagram includes a loop, explain what causes the process to repeat. An assistant may omit a return path when it produces a linear summary. Compare the description with every branch before approval.

For a large diagram, place a short identifying alternative beside a longer explanation. Ensure the explanation is reachable in the page's normal reading order. Check the rendered link or location used to reach it.

## Review a chart with limited context

A chart can show a relationship without explaining its cause. Describe the observed values and relevant comparisons. Check the source data before including a trend statement.

For a fictional chart, orders are 20 in the first month, 25 in the second and 30 in the third. The increase from the first to the third month is ten orders. Check that the chart uses orders rather than revenue.

An assistant may describe the change as a result of a promotion. Remove that explanation unless an approved source supports the causal claim. The plotted values establish the change in orders.

If a chart uses two axes, identify the units associated with each series. Provide a table with clear headings where appropriate. Verify the table values against the approved data and check the accessibility of the table's structure.

## Review generated descriptions with people

Ask a reviewer to use the page without relying on the image. The reviewer should be able to identify the information or action the image contributes. Record missing details and unnecessary repetition.

Where possible, involve people who use assistive technology in the approved testing process. Record the configuration and specific tasks examined. Different combinations of browsers and assistive technologies may present controls differently.

A description can be grammatically clear and still be unsuitable. A button described by its shape may leave its action unclear. Revise the alternative and check the accessible name in the rendered page.

Keep a record of recurring errors. If generated descriptions often infer material composition, adjust the request to focus on visible features. Test the revised request with a fresh set of approved images.

## Maintain source and permission records

An image can contain customer information, a private location or a licensed design. Check the business's permission to process the image with the selected service. Keep restricted originals in their approved location.

Record the source and version used for the description. If the business replaces the image, review the new version before retaining the old alternative. Check permissions for the new source separately.

When a description is corrected after publication, verify the updated page. Record the correction date and check other uses of the same shared media record. A change to one default value can affect several pages.

## Check the reading sequence

An accessible page presents information in a meaningful order. Review how the image, caption and surrounding text are encountered. A long description should be reachable when the reader needs the additional information.

For a linked diagram, check the link's destination and the text that identifies it. A reader navigating links independently should be able to understand the purpose from the accessible name and relevant context.

A product page may include several images of the same item. Identify the purpose of each view. A close-up can show a fastening point while a wider view shows the complete arrangement. Avoid assigning the same alternative to every image without reviewing the differences.

Check the page at different display sizes. A caption that is visible on a large screen may move or disappear in a smaller layout. Verify that essential information remains accessible in the rendered page.

## Review a generated draft

A fictional photograph shows three boxes stacked beside a shelf. The assistant describes four boxes and identifies them as insulated. Count the visible boxes and check whether insulation is actually visible or documented.

Correct the count and remove unsupported material claims. If the image illustrates storage arrangement, describe the relevant arrangement. If the page uses it only as decoration, review whether a text alternative is needed for that use.

A draft can include an inferred emotional reaction or identity. Avoid adding personal attributes that the image does not establish. Focus on information relevant to the page and check any necessary context with the content owner.

For a chart, compare the description with the data table. Check whether the scale begins at zero and whether the units are consistent. Describe the actual values and relationships accurately without introducing a cause.

## Review quality after publication

Select pages from different templates and content types. Check the rendered alternatives and record the image identifier, page and observed problem. Include functional controls and images containing text in the review sample.

If a shared template drops alternative text, assign the issue to the publishing system owner. Correct the template and verify affected pages. An edit to the media library alone may leave the rendering problem unresolved.

When a description changes, record the approved version and date. Check related translations through the appropriate review process. Keep the original information and destination consistent across language versions.

Review recurring defects with editors. If descriptions frequently repeat adjacent captions, add context review to the editorial procedure. If images lack alternatives after upload, check the publishing workflow and identify who completes the field.

Maintain a route for readers to report barriers. Record the affected page and the task the reader could not complete. Verify the correction through the approved accessibility process.

## Review an image used as a control

A control may change state when activated. A graphic representing an expandable section needs an accessible name and appropriate state information from the interface. Check the actual control with the publishing owner.

A description of a downward arrow alone may leave the action unclear. Verify that the accessible name identifies the section or action and that the expanded state is communicated correctly.

Test the interaction using the designated accessibility procedure. Record the browser and assistive technology used. Correct the control's implementation through the responsible developer when alternative wording cannot resolve the issue.

## See also

- [Keeping a rights register](Keeping-a-rights-register-for-AI-assisted-creative-work.md)
- [Checking factual claims](Checking-factual-claims-in-AI-drafts.md)

## References

World Wide Web Consortium. (n.d.). *An alt decision tree*. https://www.w3.org/WAI/tutorials/images/decision-tree/
