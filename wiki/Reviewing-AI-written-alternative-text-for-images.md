# Reviewing AI-written alternative text for images

A shop publishes product photographs and diagrams on its website. An assistant can draft alternative text for an image, but the appropriate text depends on the image's purpose on the page. A photograph used as a link needs a name that communicates the link's destination or action. The same photograph used to explain a product feature may need a description of that feature.

This review uses fictional product pages. Inspect the actual page and its surrounding content before approving a description. Follow the site's accessibility process and involve the content owner when the image's purpose is unclear. W3C's Web Accessibility Initiative provides guidance for informative, decorative and functional images.

## Identify the image's purpose

Open the page in its intended layout. Record the image location, the surrounding text and what a visitor needs to understand from the image. An image can serve different purposes on different pages. A decorative flourish may add visual interest while conveying no information needed to complete the task.

For an informative image, identify the information that would be lost if the image were unavailable. A photograph showing the location of a connector may need to identify that location. A generic description such as product photograph leaves out the useful detail.

For an image used as a button or link, identify the action or destination. A magnifying glass icon on a search button should communicate search. Check whether the control already has an accessible name supplied by surrounding text or another mechanism.

A decorative image can be ignored by assistive technology when implemented appropriately. For an HTML image element, an empty alt attribute is commonly used for decorative images. Confirm the implementation with the developer and check that the image does not carry necessary information.

## Review the proposed text

Give the assistant the page context and an approved image reference where the service and data handling policy permit it. Ask for a concise draft that describes the relevant information. Instruct it to flag details it cannot establish from the image.

Compare the draft with the visible image. Check object names, quantities, colors and relationships. A model can describe a connector on the left when it appears on the right. Verify orientation from the user's viewpoint and use the terminology in the product documentation.

Read the surrounding caption and text. Repeating a caption word for word can add unnecessary reading. Determine whether the caption already conveys the information and what additional description is needed for the image's purpose.

Avoid describing a person's identity or sensitive attributes from appearance. Use the information needed for the page's task and follow the organization's editorial and privacy guidance. If the page names a person, verify that reference through the approved source.

## Handle diagrams and charts

A complex diagram may contain more information than fits comfortably in a short alternative. Provide a short identification and make the detailed explanation available in the page content or another accessible form. Review the description with the subject owner.

For a chart, verify the title, units, time period and values against the underlying data. A model may infer a trend that the plotted values do not support. Check the actual series and note missing observations. Include the information necessary for the page's purpose.

Suppose a fictional chart shows orders of 20, 30 and 25 across three months. The series rises and then falls. A draft saying orders rose every month is incorrect. Check whether the page needs the individual values, the pattern or both.

When a diagram explains a sequence, identify the order and the relationships. Review labels and arrows with the source owner. A description that lists components can omit the direction of a connection that is essential to the explanation.

## Verify the implemented page

In the content system, locate the image's alternative text field or the relevant HTML attribute. Confirm that the published page uses the approved text. Some templates reuse an image's default description across several contexts.

Inspect the accessible name of a linked image using the site's approved testing tools. Test keyboard navigation and, where available, review the page with a screen reader. Confirm that the link communicates its purpose and that decorative images do not add unnecessary announcements.

Check responsive layouts. A desktop page may show visible button text while a mobile layout displays only an icon. Verify the accessible name in both layouts. Record the browser, assistive technology and page version used for testing.

Keep a review record with the page reference, image purpose, proposed text, approved text and reviewer. Record issues that require a developer change separately from wording corrections. Verify the released page after the change.

## Review a product page

A fictional shop sells a desk lamp with a removable shade. The main photograph shows the assembled lamp against a plain background. A second image shows the shade removed and the release tab exposed. The surrounding text explains how the shade attaches.

For the main image, decide whether the photograph contributes information beyond the product name and description. If its purpose is to show the lamp's appearance, describe the relevant visible characteristics. Avoid adding claims about brightness, durability or material that the photograph cannot establish.

For the second image, the location of the release tab matters. Check the image from the viewpoint shown. A description might identify the tab beneath the shade bracket. Verify that the terminology matches the approved assembly instructions. If the page already supplies the complete instruction, review whether the image alternative needs to repeat it.

Suppose the same image appears in a button that opens the assembly guide. The accessible name should communicate the guide destination. Inspect the actual control and its text. If the button already has an adequate name, the image may be decorative within that control.

Record the decision for each use. A content system may offer one default description for a reusable image. Check whether the page editor can override that default. If it cannot, discuss the template limitation with the site owner.

## Review an image of text

A promotional graphic may contain the date and location of a demonstration. Verify both values against the approved event record. If the graphic is the only place those details appear, provide an accessible text equivalent through the approved page design.

A graphic with several paragraphs is difficult to read on a small screen. Review whether the site can present the information as ordinary text. Preserve the intended reading order and links. Check the page at the zoom levels used in the site's accessibility review.

If the graphic includes a call to action, identify whether it is a link or text inside the image. Test the accessible name and the destination separately. A correct description cannot repair a link that opens an outdated registration form.

## Handle a chart with supporting data

Consider a chart of monthly support requests. The horizontal axis contains months and the vertical axis counts requests. The chart has two series for email and phone. A useful explanation identifies the comparison and any important change supported by the values.

Verify the chart against the underlying table. Suppose email requests rise from 20 to 30 while phone requests fall from 25 to 20. A summary saying both channels increased is wrong. Check the time interval and whether the values represent counts or rates.

Provide access to the detailed values in the page's approved accessible format. Check that the table identifies each series and period. A short alternative can identify the chart and point readers to the accompanying explanation where the layout supports it.

When the chart updates automatically, determine how the description will be updated. A fixed text alternative can become stale after a refresh. Assign ownership for reviewing the description and test the page after the underlying data changes.

## Check a functional image

A navigation card may consist of an icon and a text label inside one link. Inspect the link's accessible name with the approved tool. If the icon repeats the visible label, review whether its alternative creates a duplicate announcement.

A magnifying glass can mean search, zoom or inspect details. The name needs to reflect the actual function. Activate the control in the test environment and confirm its behavior. Record the control label, destination or resulting action.

For a control whose icon changes state, review both states. A play button may become a pause button after activation. Check that the accessible name and state are updated by the implementation. Refer a missing state announcement to the developer.

Test keyboard focus and operation through the site's approved procedure. A descriptive image alternative does not establish that the control can be reached or operated. Record interaction defects separately and link them to the page review.

## Use a model for drafting

Provide the assistant with the approved image and a description of the page's purpose when the data handling rules permit it. Ask for a draft suitable for the specific use. Request uncertainty where the image does not establish a detail.

Compare the draft with the visible source. Reject invented product features, unsupported measurements and claims about events outside the frame. If the image is ambiguous, consult the content owner. Record the source used to resolve the ambiguity.

For a decorative image, ask whether the image carries information needed for the task before drafting text. An assistant may produce an elaborate description of a flourish. Review whether the appropriate implementation is an empty alternative instead.

Keep the draft and final decision in the approved review location. Avoid uploading confidential images to an unapproved service. A fictional image can be used to demonstrate the review process to staff.

## Test a page revision

A product editor may replace a photograph while retaining its previous alternative. Compare the new image with the approved text. Check whether a connector moved, a label changed or the image now shows another product.

Review the surrounding content when a page is redesigned. An image that was decorative beside a full text description may become the only way to identify a link on a narrow screen. Test the relevant layout and review the accessible name.

Maintain a record of the page version, image reference and purpose. Where a single image appears in several places, list the uses that require different alternatives. Review each use after a material change to the image or page.

## Review instructions that depend on a picture

A setup guide may show the order in which parts connect. Identify the action the reader must perform and the information conveyed only by the illustration. If the text says to insert the cable into the port marked DATA, check whether the picture identifies that port among several similar connectors.

Describe the relevant relationship in text where needed. Verify the label and orientation against the approved guide. A draft that says the port is on the left can be misleading if the illustration shows the back of the device. Specify the viewpoint when it matters.

For a multi-step diagram, review each step against the source. A short alternative can identify the diagram and direct the reader to a nearby text explanation. Check that the explanation contains the actual sequence, including any condition that changes the next step.

Ask a reviewer familiar with the equipment to verify the terminology. If the source illustration and procedure disagree, refer the discrepancy to the owner. An AI-generated description cannot establish which instruction is correct.

## Work with reusable images

A content library may store a single alternative for an image used on many pages. Inventory the uses before changing the shared value. A product image on a catalog page can serve a different purpose from the same image in a navigation link.

For each use, record the page, purpose and approved alternative. Determine whether the content system supports an override. Test the actual rendered page because a field in the editor may be ignored by the template.

If the system cannot represent the needed alternatives, document the affected pages and refer the issue to the developer. Agree on an implementation that preserves the purpose of each use. Verify the corrected pages using the site's accessibility test process.

## Review translated alternatives

When a site is translated, review alternatives in the language of the page. Product names and technical labels may need to remain consistent with the translated instructions. Ask a qualified reviewer to check meaning and terminology.

A literal translation can produce a description that no longer matches the localized image. A regional product may have a different connector label or a different instruction graphic. Compare the actual image on each localized page with the proposed text.

Record the language, page version and reviewer. When the source image changes, notify the localization owner and review affected alternatives. Keep the source reference available so translators can verify the change.

## Test with the rendered accessibility tree

Use the approved browser accessibility inspection tools to examine the name exposed for an image or control. Check whether the element is included in the accessibility tree and whether surrounding text supplies its name. Record the browser and page version.

For an image inside a link, inspect the complete link name. The image alternative and visible link text may both be announced. Review the result with the accessibility owner and adjust the implementation through the normal process.

For a complex graphic, navigate to the accompanying description using the supported keyboard and screen-reader workflow. Confirm that the description is available in a logical reading order. Check whether the data table has meaningful headers and identifies units.

Record the tested environments and any limitations. An automated checker can flag a missing attribute but cannot establish that a description conveys the correct information. Include a human review of the page purpose and source image.

## Maintain an image review record

For a campaign with several pages, maintain a register of image references and page uses. Include the content owner, alternative text decision, evidence source and review date. Mark decorative uses explicitly so a later editor understands why the alternative is empty.

When an image is replaced, compare the new image with the approved alternative and the surrounding text. If the image is used in a link, test the destination as well. Record the release version and any outstanding template changes.

Review published pages after the content system deploys the change. A draft preview may use a different template from the public page. Verify the actual result and refer discrepancies to the site owner with the page reference.

## Check editorial consistency

Use the same approved terminology for a component across the page and its alternative. A guide that calls a latch a release tab should use that name consistently when describing the same part. Verify the term against the product owner's documentation.

Keep alternatives concise enough for their purpose. A description of every color and surface may obscure the action a diagram explains. Review which details support the task and place extended information in the accompanying content.

When an assistant proposes several alternatives, compare them with the actual page context. Record why the approved wording was selected. Check the final text for unsupported claims and for instructions that belong in the procedure itself.

## Review a changing control

A status icon may change when a product becomes available. Verify the text and accessible state for both conditions. A color change alone may not communicate the state to every visitor.

Test the interaction using the approved staging environment. Confirm that the state announced by the control matches the actual availability returned by the system. Record any timing issue or mismatch for the developer.

After correction, repeat the test in the relevant responsive layouts. Keep the observed result with the page version and test date. Ask the content owner to review any changed wording.

## Decide what to keep out

Alternative text can become a place to add sales claims that the image does not establish. A photograph of a lamp does not demonstrate its lifetime or energy consumption. Keep verified specifications in the product description and use the approved source for those claims.

Avoid relying on color alone when the image communicates a difference important to the task. If two controls are distinguished by both color and position, verify the labels or shapes that identify them. Review the actual instruction with the content owner.

For an image with a caption identifying a location, check whether the location matters to the page. A scenic image in a travel guide can convey information about an accessible entrance. A decorative banner on a contact page may serve no similar purpose.

Use a representative set of pages for editorial review. Include a functional icon, a product photograph, a chart and an image containing text. Record the expected treatment for each. Ask a reviewer to inspect the rendered page without relying on the draft description.

If the reviewer cannot determine the action from the accessible name, inspect the surrounding link text and the control implementation. Correct the relevant element through the site process. Retest the complete control after the change.

Keep the approved alternatives in the content system with their page context. Record the source of factual details when the image needs a technical description. Revisit the text when a product specification or diagram changes.

For a catalog page, compare the image alternative with the product title and option labels. If the image shows the blue version selected by the visitor, verify that the accessible information reflects that selection. Test switching between variants and returning to the original choice.

Check whether the image change is announced through the interface's established accessibility mechanism. The appropriate implementation depends on the component. Ask the developer to review the interaction if the visible and accessible states differ. Record the tested variant and expected result.

For a decorative background, inspect the page at different zoom levels. Confirm that no essential instruction is present only in that background. If an important label is embedded in the image, move the information into the accessible page content through the approved design process.

For each tested page, record whether the description was provided by the image, surrounding text or the control's accessible name. This helps the next reviewer identify duplicate announcements when the template changes.

Keep unresolved design issues with the page owner. A missing long description may require a content change, while an unlabeled button may require a component change. Verify each correction on the released page and record the result.

When a product is discontinued, check whether its image remains in an archived guide. Preserve the approved description for the archived context and identify the guide's version. Review any link that now redirects to a replacement product.

## See also

## References

- W3C Web Accessibility Initiative. (n.d.). [Images tutorial](https://www.w3.org/WAI/tutorials/images/). World Wide Web Consortium.
- W3C Web Accessibility Initiative. (n.d.). [An alt decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/). World Wide Web Consortium.