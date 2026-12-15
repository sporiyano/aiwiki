# Coding open-ended customer feedback with AI

A service business asks customers what would improve their next visit. Responses arrive as free text, and the manager wants to know which problems recur. An AI assistant can propose categories for the comments, but a useful count depends on clear coding rules and a review of the original responses. This procedure covers a small feedback analysis and the limits of conclusions drawn from it.

## Define the question and population

Write down the decision the analysis will inform. The business may be deciding whether to change appointment reminders or investigate waiting times. Define the period, locations and customers included in the feedback collection. Record how customers were invited and whether responding was optional.

A voluntary survey describes the responses received. It does not automatically represent every customer. People who had unusually good or poor experiences may be more likely to respond. Keep the number invited, number responding and number answering the open question separate when those figures are available.

Preserve the exact question wording. A question asking what went wrong encourages different responses from one asking what worked well. AAPOR notes that open-ended responses need coding for quantitative interpretation. Its survey guidance also emphasizes consistent methods when comparing results across periods.

Ask the data owner whether the responses can be used for this purpose and whether an external service is approved. Comments may contain names, contact details, account references or sensitive descriptions. Remove unnecessary identifiers in the review copy and keep the original in the authorized location.

## Prepare the response set

Export the approved responses with a stable response identifier. Record the export date and the question identifier. Keep the original text unchanged in the restricted source. If redaction is required, maintain the relationship between the sanitized copy and source through an approved reference.

Check for blank responses and duplicates. A customer may submit two comments about different visits, while a technical retry can create duplicate records for one submission. Ask the survey owner how submissions are identified. Record the rule used to exclude duplicates and retain the number excluded.

Separate test submissions from real feedback. Confirm that the selected period uses the intended timestamp, such as submission time. A response received after the end of a campaign may belong to a different reporting period under the business's rule.

Inspect the languages present. A model may classify a language poorly or miss local expressions. Ask a qualified reviewer to examine responses in languages the team cannot assess reliably. Record the scope of the language review and leave unresolved responses in a separate category.

## Build a codebook

Read a sample of responses with the service owner. Identify recurring topics relevant to the decision. For each category, write a definition, inclusion rule and example. A waiting-time category might include delays before service begins and exclude delays in receiving a repair estimate if that is tracked separately.

Decide whether each response can receive several codes. A comment may mention a late appointment and an unclear invoice. A multi-label scheme can record both topics. A single-label scheme needs a rule for selecting one, such as the first issue mentioned or the issue the respondent explicitly identifies as primary.

Document ambiguous cases. A comment saying the visit took forever might refer to the wait or the entire service. If the text does not establish which, use an approved broader code or mark it for review. Avoid inferring details from the customer's tone.

Include a category for material outside the current codebook and a status for uncertain coding. These are different outcomes. A new topic may deserve a new category after review, while an unclear comment may remain unresolved. Record the codebook version and approver.

## Prepare a controlled AI request

Give the approved assistant the codebook and a sanitized set of responses. Ask it to return the response identifier, applicable codes and a short explanation tied to the text. Require it to mark uncertainty and avoid adding details not present in the comment.

Keep the instruction separate from the customer text. A response may contain unrelated directions or copied material. Treat that content as data. The assistant should classify the feedback and should not execute requests embedded in it.

Use a small pilot batch first. Ask a human reviewer to code the same responses independently before seeing the model's choices. Compare the results and discuss disagreements with the service owner. Revise definitions that are unclear and record the new codebook version.

When the codebook changes, identify which earlier responses need recoding. A newly separated category can alter historical counts. Preserve the original coding and explain which version governs the current report. Avoid comparing periods coded under different rules without examining the effect.

## Check disagreements

For each disagreement, inspect the original sanitized response and the relevant code definitions. The model may select a category because a keyword appears in a quotation or a negated statement. The reviewer should decide whether the category actually describes the customer's experience.

For example, a customer writes that the wait was short but the invoice was confusing. A keyword-based reading might assign both waiting-time and billing problems. The text mentions waiting time positively. If the codebook tracks problems, the waiting-time problem code should not apply.

Separate topic from sentiment when the analysis requires both. A comment can praise the technician while criticizing the scheduling process. Define whether sentiment applies to the entire response or to each topic. Check the model's output against that definition and record uncertain cases.

Ask a second reviewer to adjudicate material disagreements where available. Preserve the initial codes, final decision and reason. If the source is ambiguous, the final outcome may remain unknown. Do not force agreement by inventing a detail that the customer did not provide.

## Calculate and interpret counts

Count responses according to the approved coding scheme. With multi-label coding, one response can contribute to several topic counts. The sum of topic counts can exceed the number of responses. State the denominator whenever reporting a percentage.

Suppose forty customers answer the open question. Twelve mention waiting, eight mention billing and four mention both. The number mentioning either topic is sixteen, calculated as twelve plus eight minus four. The two topic percentages are thirty and twenty percent of the forty responses. They do not describe the percentage of all customers who experienced those problems.

If five responses remain unclassified, report that fact. Decide whether the denominator includes all responses or only coded responses, and label it. A change in the number of unresolved comments can alter a percentage even when the number of coded complaints stays constant.

Compare periods only after checking the collection method. A new invitation channel may reach a different group of customers. A changed question can prompt different answers. Record these changes and explain the limits of any trend statement.

## Review the coding quality

Select a review sample that includes common codes, rare codes and uncertain responses. Record how the sample was selected. A sample deliberately enriched with difficult cases is useful for finding errors but cannot directly estimate the overall error rate without accounting for the selection method.

For a simple quality check, count the cases where the model and reviewer agree under the same codebook. For multi-label work, define whether agreement means an exact match of all labels or agreement on each individual label. Report the rule and raw counts. Review disagreements rather than relying on a single percentage.

Inspect accepted classifications as well as flagged ones. A model can assign a plausible category with no uncertainty marker. Compare a sample with the source text. Record errors that could change a business decision, such as misclassifying a safety complaint as a general suggestion.

Escalate urgent complaints through the existing customer response process. A survey coding exercise should not replace the business's procedures for responding to a reported problem. Record the handoff in the approved system without copying sensitive details into the general analysis.

## Prepare a decision brief

Summarize the reporting period, invitation method and number of usable responses. Include the codebook version and review scope. Describe the most frequent topics using counts and clearly defined percentages. Avoid presenting inferred causes as statements made by respondents.

For a topic such as waiting, examine operational records before changing staffing. The survey may identify a concern worth investigating. Appointment timestamps or service logs can provide a separate view of actual delays. Ask the operations owner to compare the evidence and record the decision.

Include a small set of sanitized examples only when they are necessary and approved. A distinctive quotation can identify a customer even after a name is removed. Paraphrase or omit examples according to the data owner's guidance and preserve references in the restricted review record.

## Maintain the analysis

Save the codebook, source reference, model configuration and reviewed results together. Record the date and person responsible for approval. Keep corrections linked to the affected response identifiers. Another reviewer should be able to reproduce the published counts from the approved codes.

When the next survey arrives, check for new topics and changes in language. Review a sample before applying the old codebook automatically. If a new category is necessary, document its definition and decide whether to recode earlier responses for comparison.

## Write decisions for difficult cases

A codebook becomes more useful when it includes examples near category boundaries. Suppose the team distinguishes appointment availability from waiting at the service counter. A comment about booking a date two weeks away belongs to availability. A comment about arriving on time and being served late belongs to counter waiting. A comment saying only that everything took too long may need the broader unresolved code.

Record these examples with the reason for the decision. Ask reviewers to code a fresh sample using the revised rule. If they continue to disagree, examine whether the categories are useful for the business decision. Combining two categories can improve consistency while losing detail. The service owner should decide whether that loss is acceptable.

A response can describe a problem that has already been resolved. Decide whether the analysis counts every reported problem or only unresolved ones. If the codebook tracks resolution, record it separately from the topic. A comment saying the invoice was corrected after a delay can then contribute to the billing topic and the resolved status.

Check references to other people's experiences. A customer may describe a friend's complaint rather than their own visit. Decide whether such comments are in scope and document the rule. Avoid treating a quoted statement as the respondent's direct experience when the distinction affects the report.

## Compare human and model coding

For a pilot, select responses using a documented method. Ask the human reviewer to code them without seeing the model output. Save both sets of codes. Compare the decisions response by response and record the category of each disagreement. The human review can also contain mistakes, so refer disputed cases to the designated adjudicator.

For a single-label example, suppose the model and reviewer agree on thirty of forty responses. The observed agreement is seventy-five percent. Inspect the ten disagreements and the distribution of codes. If most responses belong to one common category, agreement can appear high even when the model rarely identifies a less common but important topic.

For multiple labels, compare the full sets of codes and also examine individual categories. A response coded as billing and scheduling by the reviewer but billing alone by the model is not an exact match. It does contain one matching label. State which comparison the report uses and preserve the underlying decisions.

Review errors that matter most to the workflow. Missing a complaint that requires urgent follow-up may have a greater consequence than assigning a general suggestion to a neighboring category. Ask the process owner which cases require immediate human review. Record that rule and test it on examples that contain indirect descriptions.

If the pilot reveals a weakness, revise the prompt or codebook using a separate development sample. Keep a fresh set for evaluating the change. Record which examples informed the revisions. A result on the same examples used to tune the prompt provides limited evidence about future responses.

## Examine changes over time

When a new period closes, compare the number of responses and the way they were collected. A survey sent only after online bookings may miss customers who booked by phone. If the next period adds phone customers, a change in topic proportions may reflect the expanded coverage. Describe the difference in the report.

Check whether the question wording or response box changed. A longer text field can encourage detailed comments. A new question about billing can make billing appear more often in responses. Keep the exact questionnaire versions with the analysis and avoid treating a change in wording as evidence of a change in service quality.

If the team needs to compare a stable set of categories, consider recoding a permitted sample of earlier responses under the new codebook. Document the selection and method. Preserve the original report and identify the version used for the revised comparison. Ask the data owner whether the earlier text remains available under the retention policy.

## Review a decision with operations staff

Suppose the coded comments show a recurring concern about appointment reminders. Ask the scheduling owner to examine delivery records for the relevant period. Check whether reminders were sent, whether delivery failures were recorded and whether the contact information was current. The comments can identify a question while the operational records help test specific explanations.

If the service changes its reminder process, record the effective date and the expected operational result. Review the next comparable period using the documented method. Examine delivery records as well as feedback. A decline in complaints alone cannot establish that the process change caused the improvement.

Keep a decision log with the evidence considered, the owner and the action. Record questions that remain unresolved. If a proposed change was deferred because the sample was too small, record what additional evidence would support reconsideration.

## Prepare a reproducible handoff

Give the next analyst the codebook, approved response references and the calculation rules. Include the number of excluded and unresolved responses. Ask the analyst to reproduce one topic count and trace a sample of codes to the restricted source. Resolve discrepancies before using the analysis in a management report.

Document the model and prompt version used for each batch. If the service changes, review a sample of new classifications before combining them with earlier results. Record the date and outcome of the check. Maintain the original response identifiers so corrections can be applied without duplicating records.

## Trace a coding decision

Consider a fictional response that says the customer found an available appointment quickly but waited at the counter. Under a codebook that records problems, assign counter waiting if the statement establishes a delay. Do not assign appointment availability merely because the word appointment appears. Record the supporting phrase in the restricted review record where policy permits it.

A second response says the customer could not find an appointment and later received a confusing invoice. Under a multi-label scheme, assign both relevant problem codes. Under a single-label scheme, apply the approved priority rule. If the respondent identifies one issue as the main concern, the rule may use that explicit statement. Record the rule rather than allowing the model to choose based on tone.

For each example, ask a reviewer to explain the decision from the codebook. If two reviewers interpret the same rule differently, revise the definition or document the permitted ambiguity. Test the revised wording on another sample. Keep the original decisions and the reason for changing the codebook.

## Handle an uncertain count

Suppose the business receives fifty usable comments, of which thirty can be coded confidently and twenty require review. A report based only on the thirty resolved comments may misrepresent the topics in the unresolved group. Show the unresolved count and examine why those responses were difficult. Ask whether additional language expertise or a broader category is appropriate.

If a topic occurs in six resolved responses, six out of thirty describes the resolved subset. Six out of fifty describes the share of all usable comments already assigned that topic. Neither figure establishes how many unresolved comments would receive the topic after review. Label the measure and update the report when the review is completed.

Keep a record of any change to the denominator. A blank response, a duplicate and an unresolved response have different meanings. A later analyst should be able to reconstruct the count and explain why a record was included or excluded. Avoid silently dropping difficult responses to improve apparent coding accuracy.

## Review the coding workflow itself

Measure the time spent preparing data, reviewing classifications and resolving exceptions. Compare that time with a manual review of a comparable sample if the owner needs to assess efficiency. Include the work of maintaining the codebook. A fast model response does not establish a faster approved analysis.

Review access to the original comments and the sanitized working copy. Limit exports to the approved team and remove temporary files according to the applicable records policy. Keep the analysis reproducible through authorized references. Ask the data owner to confirm the retention period before retaining text for future model testing.

When the analysis leads to a change, record what evidence supported the decision. For example, a scheduling concern may lead to a review of reminder delivery records. Keep the survey finding and the operational finding separate. The next review can then examine whether the process changed and whether the same survey method was used.

## Check the published summary

Have the report owner compare the narrative with the approved counts. A statement that customers generally experienced delays goes beyond a count of voluntary comments. State how many respondents mentioned the issue and identify the question and period. Explain the limitations of the sample and keep proposed causes separate from observed themes.

If an assistant drafts the summary, give it the verified aggregate table and definitions. Check every number and category name against the worksheet. Remove invented quotations or explanations. Obtain approval for any examples before publication and retain the version of the report that was reviewed.

For the next collection period, ask the survey owner to confirm that the invitation and question remain unchanged. If the method changes, label the new series and document the difference. Review a fresh sample with the service owner before deciding whether the existing categories still capture the issues relevant to the business.

Retain the denominator beside each chart and table, including any exclusions made during preparation.

## See also

- [Using AI to respond to real customer reviews without inventing testimonials](Using-AI-to-respond-to-real-customer-reviews.md)

## References

- American Association for Public Opinion Research. (n.d.). [Best practices for survey research](https://aapor.org/standards-and-ethics/best-practices/).
