# Building a vendor renewal calendar with AI

A small business can accumulate dozens of renewal commitments without anyone deliberately creating a list of them. The internet provider sends an email about a new rate, a software subscription renews next spring, and the equipment maintenance agreement requires advance notice if the business wants to switch providers. The problem is often finding the relevant dates and assigning someone to act before a choice disappears.

An AI assistant can help turn approved excerpts from invoices, agreements and renewal notices into a worksheet. A person must compare each proposed date and term with the original document before transferring it to a calendar. The worksheet records the evidence for a date; the calendar reminds the responsible employee to make a decision. Neither should automatically authorize a purchase, accept a price or cancel a service.

| Quick facts | Details |
|---|---|
| Category | Administration |
| Audience | Owners, office managers and purchasing staff |
| Difficulty | Beginner |
| Tools | Approved AI assistant, spreadsheet and business calendar |
| Cost | Existing applications may suffice; consider staff review time and any AI subscription |
| Prerequisites | Authorized access to current vendor documents and a responsible reviewer |
| Last reviewed | 2026-12-17 |

## Separate the dates that matter

A renewal date identifies when the next term begins. A notice deadline is the latest date by which a specified notice must be given. A review date is an earlier internal target, chosen by the business to allow time for comparing choices and obtaining approval. A bill due date may be separate from all three. An annual invoice paid in January does not establish that January is when the underlying agreement renews.

Keep source language beside each extracted date. A change notice might identify a price effective date but say nothing about cancellation. If an assistant treats the effective date as a notice deadline, a plausible-looking calendar entry can create a business problem. NIST describes erroneous, confidently presented generated information as a risk of generative AI (National Institute of Standards and Technology [NIST], 2024).

![Three separate dates: internal review February 15, hypothetical notice March 1, and renewal March 31.](assets/vendor-renewal-dates.svg)

*Figure 1. Illustrative renewal timeline showing the difference between a company review and two contractual dates. Original AIWiki diagram; hypothetical dates; created for AIWiki; no third-party assets.*

## Choose a manageable first batch

Start with five recurring services that somebody on staff already administers. Good candidates include office software, phone service and routine maintenance. Assemble the current signed agreement, any amendments, and the latest notice from the provider. Record the date and version of each source, even if all three documents appear to agree.

Create a spreadsheet in the organization's approved storage location. Add columns for vendor, service, document version, renewal, notice requirement, proposed deadline, source location, owner, review date and status. Use a date format that includes the four-digit year. A separate notes column accommodates uncertain language, such as a deadline described in business days or a notice that must reach a specific address.

| Source | What to extract | What to check |
|---|---|---|
| Current agreement | Term and notice clause | Signed version and later amendments |
| Renewal notice | Effective date, changed terms | Whether it applies to this account |
| Invoice | Price and billing period | Whether the price matches the applicable term |
| Internal approval record | Decision owner | Whether that person remains responsible |

Do not copy entire contracts or account histories into a consumer AI service. Use short approved excerpts containing only necessary terms and stable identifiers such as Service A. If the terms are restricted, extract them manually. An AI assistant does not need payment numbers, customer information or login credentials for this task.

## Implementation

1. Open the approved spreadsheet and enter the column headings. Assign an internal identifier to each agreement. Leave the status set to Unverified until a reviewer has examined the evidence.
2. Collect the approved excerpt containing the renewal and notice terms. Keep its original document and page number in the restricted business folder. Note whether the excerpt comes from an amendment or a general service description.
3. Open the approved AI assistant. Paste the excerpt with the internal service identifier and the instructions below. Process one agreement at a time until the workflow proves reliable.
4. Copy the proposed results into the worksheet. Do not copy a generated deadline into the verified date column. Check the source quotation against the original wording and confirm which term of the agreement applies.
5. Calculate the deadline independently. Determine whether the text says calendar days, business days, a particular day of a month or a fixed date. Refer unclear or consequential contract language to an authorized reviewer or qualified legal adviser.
6. Choose an internal review date that leaves room for a business decision. Enter that date and the name of the owner. Record who verified the source. If the review is pending, do not create a calendar entry that implies an approved contractual deadline.
7. Create a calendar event on the internal review date. Google Calendar's documented desktop procedure is to select Create, choose Event, supply details and save (Google, n.d.-b). Use the calendar approved for business administration. Enter a neutral event name, such as Review Service A renewal, and reference the restricted worksheet instead of including confidential terms in the event.
8. Open the saved event, confirm the intended date and owner, and configure an additional notification if appropriate. Google documents event-level notification settings (Google, n.d.-a). Check that the person responsible can actually receive the reminder.

![Workflow: source excerpts to AI proposal to human verification to approved worksheet to calendar; uncertain results return to source review.](assets/vendor-renewal-workflow.svg)

*Figure 2. Proposed terms pass a source check before they become calendar reminders. Original AIWiki diagram; created for AIWiki; no third-party assets.*

## Reusable prompt

> Extract the renewal information for the service identified below. Use only the supplied approved excerpt. Return a table with the service ID, renewal date, notice wording, stated notice deadline if present, proposed calculation if possible, source excerpt and uncertainty. Keep quoted source wording exact. Mark missing information Unknown. Do not infer a cancellation right, contract interpretation, price or deadline from an invoice date. Do not send notices or perform any action.

Specify the date convention used by the business when providing excerpts. The output may be incomplete, and the model may still make unsupported assumptions. A blank cell with an explanation is useful if it directs the reviewer to the missing document.

## Worked example

A hypothetical repair shop has the following information about three services. Its bookkeeper wants to assemble a list of upcoming decisions without granting the AI access to its vendor portal.

| Service | Approved source excerpt | Proposed result |
|---|---|---|
| A | Term renews March 31, 2027; written notice at least 30 calendar days before renewal | Renewal March 31; proposed notice March 1 |
| B | New rate effective April 1, 2027 | Renewal and notice deadline unknown |
| C | Renewal July 1, 2027; 60 calendar days advance notice | Renewal July 1; proposed notice May 2 |

For Service A, subtracting 30 calendar days from March 31 gives March 1 in 2027. Subtracting 60 calendar days from July 1 gives May 2 for Service C. These calculations demonstrate ordinary date arithmetic on the invented excerpts. They cannot resolve whether a real agreement measures delivery, receipt or a different contractual convention. The reviewer must check the complete agreement and obtain advice where necessary.

Service B requires further investigation. The price change is useful information, but it cannot establish a renewal deadline. The bookkeeper records the exception and asks the responsible employee to locate the current agreement. For Service A, the internal review date might be February 15, leaving roughly two weeks before the proposed deadline. That review date is a business preference, not a contractual term.

![Worksheet outcome: A and C require source verification; B is held for missing renewal and notice evidence.](assets/vendor-renewal-review.svg)

*Figure 3. Hypothetical worksheet outcomes before human verification. Original AIWiki diagram; created for AIWiki; no third-party assets.*

## Measure the process

Track how long it takes to prepare and review each record. A hypothetical five-record batch that takes 22 minutes to extract and 18 minutes to verify costs 40 minutes of staff time. Compare that total with an independently timed manual batch of comparable difficulty. If errors require another 15 minutes, include that rework. A shorter extraction stage alone does not demonstrate an improvement in the complete process.

At the next monthly review, count the records with confirmed dates, unresolved exceptions and reminders that were actually received. Examine a sample of completed decisions against their source records. A useful indicator is the number of upcoming commitments for which a person can identify both the decision date and the supporting document.

## Limitations and safeguards

Keep the worksheet under the control of the employee responsible for vendor administration. Restrict access to the original documents, record revisions, and remove stale reminders when terms change. Test the workflow again after changing AI settings or prompts. NIST (2024) identifies information integrity and data privacy among generative AI risks, which makes both review and access restrictions relevant even for routine office records.

Document the approval decision separately from the calendar reminder. The person who verifies dates should know which staff member can sign a replacement agreement, approve a renewal or send a cancellation notice. An overlooked reminder can still occur; retain a periodic register review as a second control. Where the business cannot substantiate a deadline, escalate the exception without inventing a date.

## See also

- [Comparing supplier quotes with an AI-assisted purchasing worksheet](Comparing-supplier-quotes-with-AI.md)
- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)
- [Designing human approval gates for routine AI workflows](Approval-gates-for-AI-workflows.md)
- [Turning meeting notes into an accountable action register](Turning-meeting-notes-into-action-items.md)

## References

Google. (n.d.-a). *Change Google Calendar notifications*. Google Calendar Help. Retrieved December 17, 2026, from https://support.google.com/calendar/answer/37242

Google. (n.d.-b). *Create an event in Google Calendar*. Google Calendar Help. Retrieved December 17, 2026, from https://support.google.com/calendar/answer/72143

National Institute of Standards and Technology. (2024, July). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). https://doi.org/10.6028/NIST.AI.600-1
