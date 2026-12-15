# Writing accessible image descriptions with an AI assistant

An image on a business website may show a product, communicate a sales figure or act as a link. People who cannot see the image need an equivalent way to obtain its information or understand its function. Alternative text, usually called alt text, provides a text substitute for an image.

The appropriate description depends on why the image appears on the page. The World Wide Web Consortium's Web Accessibility Initiative distinguishes informative, decorative, functional and complex images when deciding what text alternative to provide (World Wide Web Consortium [W3C], 2024). An AI-generated description can serve as a draft, but a person must check whether it conveys the information that matters in context.

| Quick facts | Details |
| --- | --- |
| Audience | Website owners, content editors and marketing staff |
| Difficulty | Beginner |
| Prerequisites | Image, intended page context, access to the website editor |
| Tools | Approved image-capable AI assistant or text-only assistant |
| Cost | Use an existing plan; image input may depend on service availability |
| Last source check | December 15, 2026 |

## Determine the image's job

| Image purpose | Suitable text alternative |
| --- | --- |
| Product photograph | Describe relevant visible characteristics |
| Decoration with no informational function | Empty alternative text |
| Image-only button or link | State the action or destination |
| Chart or complex diagram | Provide its meaning and underlying information in accessible text or a table |

The distinction prevents a screen reader from announcing unnecessary decoration or leaving a customer unable to identify a link. For a complex chart, provide the substantive information elsewhere on the page rather than attempting to compress all the data into a short description (W3C, 2024).

## Draft and check alt text

1. Identify the page and the image you want to describe. Write down what a visitor needs to learn or do when encountering that image.
2. Confirm that the image contains no private customer information and that it can be submitted to the chosen AI service. Use a written description if upload is not authorized.
3. Open an approved assistant. Attach the permitted image if supported and provide the page context. If the tool cannot inspect images, give it a factual description instead.
4. Ask for a concise draft describing the image's purpose. Tell the assistant to omit characteristics it cannot verify.
5. Compare the result with the image and adjacent text. Correct any invented brand, color, size, text, person or function.
6. Open the website editor, select the image, and locate its alternative text or accessibility field. Enter the approved text, or mark it decorative if the editor offers that option and the image has no informational purpose.
7. Preview the page. Where possible, use a screen reader or accessibility inspection tool to verify what is exposed to assistive technology. Save the change and confirm it persists.

## A hypothetical online catalog

A store uses a photograph of a ceramic mug to show the handle and color. A useful prompt is:

> Suggest alt text for a product photo. It appears beside the title "Ceramic mug" on a shopping page. Describe only the clearly visible features that would help someone distinguish this item. Do not infer material, dimensions, durability or capacity from appearance.

If the mug is visibly dark blue with a loop handle, the reviewer might approve "Dark blue mug with a large loop handle." If the item is offered in several colors and the image shows a different variant, the description must match the actual photograph. A decorative border beside the product name would receive an empty alternative instead.

## Quality and maintenance

Maintain a small register containing the page URL, image identifier, approved description and review date. Recheck descriptions when photographs or product variants change. Avoid using alt text as a location for unrelated marketing keywords; the purpose is to communicate the image's function or information. A reviewed set of alternative descriptions is one part of accessibility work and does not establish that the entire website conforms to an accessibility standard.

## See also

- [Checking factual claims in AI drafts against original sources](Checking-factual-claims-in-AI-drafts.md)
- [Auditing data controls before using an AI account for business](Auditing-AI-account-data-controls.md)

## References

World Wide Web Consortium. (2024, May 13). *An alt decision tree*. Web Accessibility Initiative. https://www.w3.org/WAI/tutorials/images/decision-tree/
