# Tracking AI-assisted marketing links with UTM parameters

A small retailer sends a newsletter announcing a weekend workshop. The marketing assistant drafts the message and inserts a link to the registration page. When the owner checks analytics, visits to the page have increased, but the report does not clearly identify which visits came from the newsletter. A consistent campaign link can help the team recognize traffic associated with the message. The work involves naming the campaign, testing the destination and interpreting the resulting report with care.

## Decide what the link should identify

Start with the business question. The retailer wants to know whether people arriving through the newsletter reach the workshop registration page. A campaign identifier can distinguish this newsletter from a separate social post. It cannot establish that a particular person read the message or that the campaign caused every registration. Record the outcome of interest and the system that can confirm it.

Google Analytics supports campaign parameters added to destination URLs. Its help describes source, medium and campaign as core parameters to include. The source identifies the referrer or origin, the medium describes the marketing channel and the campaign names the promotion. Additional parameters can identify a particular creative or campaign ID. Use only the fields the team has a defined reason to collect.

For the workshop, the team might choose source customer-newsletter, medium email and campaign spring-workshop. Keep names lowercase and use a consistent separator. Google notes that parameter values are case sensitive. If one employee uses Email and another uses email, the reporting values can split into separate rows. Record the naming convention in a shared document before building the links.

## Create a campaign register

Create a worksheet with the campaign name, owner, destination, source, medium, campaign value and start date. Add a field for the final URL and the date it was tested. If several links point to the same destination, give each placement a distinct content value when the team needs to compare placements. Keep the content description understandable to someone who did not prepare the campaign.

For example, a newsletter may contain a header link and a button at the bottom. Both links can use the same source, medium and campaign values. The header can use a content value of header and the button a value of register-button. This lets the team examine the recorded traffic associated with each tagged link. A person may use both, so the counts do not necessarily represent distinct people.

Agree on who can create a new campaign name. A central register helps prevent two teams from assigning different names to the same promotion. If a campaign is repeated next year, decide whether to create a new campaign value or use a separate identifier. Document the choice so comparisons across years have a clear meaning.

Do not put customer names, email addresses, account numbers or other sensitive information in the parameters. URLs can be copied, logged and shared. Use descriptive campaign labels that are safe to expose publicly. Ask the person responsible for privacy and analytics to review the naming scheme if the business handles sensitive services or audiences.

## Assemble and inspect the destination

Begin with the approved public landing page. Open it in a browser and confirm that it describes the current workshop and offers the intended registration path. Copy the canonical destination used by the business. Check whether the URL already contains a query string. A new query string starts with a question mark, while additional parameters are separated with an ampersand.

A simple example is https://example.com/workshop?utm_source=customer-newsletter&utm_medium=email&utm_campaign=spring-workshop . The example domain is a placeholder. Replace it with the approved destination and retain the agreed parameter names. If the destination already contains a query parameter, use the organization's URL builder or a URL library to add the campaign values correctly. Preserve any parameters required by the page.

Use a URL builder when the campaign names contain spaces or other characters that require encoding. Google provides guidance for creating campaign URLs. Inspect the resulting link and confirm that the values match the register. Avoid manually replacing characters after encoding because a second encoding pass can change what the analytics system receives.

A fragment beginning with a hash identifies a location within a page. Query parameters belong before that fragment. If the workshop link should open the registration section, test the complete URL and confirm that the browser reaches the correct section. Some sites redirect to another address. Check that the redirect preserves the intended campaign information and that the final page remains correct.

## Review AI-generated campaign links

An assistant can draft a set of links from an approved register. Give it the destination and the exact values for each field. Ask it to return one URL per placement and identify any missing value. Instruct it not to invent a destination or change a campaign name. Keep the approved register as the source of truth while reviewing its output.

Compare the generated URL with the register field by field. Check the host and path first, then inspect each parameter and its value. An assistant may substitute a plausible campaign name or omit a field. Correct the register or the generated link through the normal review process. Never assume that a URL is safe because it has a familiar company name somewhere in the text.

For a batch of links, use a spreadsheet or approved URL parser to extract the fields. Compare them against the expected values. Flag missing parameters, duplicate parameter names and destinations outside the approved host list. A duplicate value can produce ambiguous handling across systems. Resolve the ambiguity before sending the campaign to customers.

Ask a second reviewer to open a sample of the links from the actual message preview. Email systems may rewrite links for tracking or security. Confirm that the destination opens and the registration path works on a phone. Record the tested message version and the result. If a link is corrected after approval, repeat the test on the final version.

## Find the campaign in Analytics

Use an account with access to the relevant Google Analytics property. Open the acquisition reporting area and select the appropriate reporting dates. Google documents the visibility of campaign values in traffic acquisition reporting. Choose the dimension that corresponds to the question, such as session source and medium or session campaign. Interface labels can change, so consult the current help for the property.

Check that the property corresponds to the landing page domain. A business may have separate properties for a main website and a booking service. If the registration happens on another domain, ask the analytics owner whether the configuration can connect the journey. Without an appropriate setup, a change of domain can complicate attribution. Record the limitation in the report.

Allow for processing time and incomplete periods. A click in an email platform and a session in Analytics measure different events. A person may click twice, close the page before measurement occurs or arrive after sharing the link. Consent choices and technical blocking can also affect observed activity. Investigate a large discrepancy with the analytics owner rather than assuming one system must match the other exactly.

Google describes how manual tagging and automatic tagging interact. If the business runs Google Ads, coordinate with the person managing that account before adding manual parameters to advertising links. Some reporting dimensions may use automatically tagged information when it is available. Document the configuration and use the provider's guidance for the specific campaign type.

## Interpret an example report

Suppose the newsletter produces 120 measured sessions with the workshop campaign value. The registration system records 18 completed registrations associated with the campaign under the business's approved attribution method. The ratio of those counts is 15 percent. Before describing it as a conversion rate, verify that the numerator and denominator refer to compatible periods and populations. A registration can occur after the initial session or through a different device.

If the systems cannot connect registrations to sessions reliably, report the two measures separately. The owner can still compare the volume of observed traffic with total registrations and examine whether the registration form worked. Label the attribution method and avoid claiming that all registrations came from the newsletter. The purpose of the report is to inform a decision about future communication.

Compare placements only after checking the number of opportunities to see each link. A header link may appear to every reader while a footer button is seen by fewer people. More sessions from the header do not by themselves establish that its wording is better. If the team wants to test wording, arrange a controlled comparison with a defined audience and consistent measurement.

## Diagnose missing or fragmented data

If the campaign does not appear, confirm that the correct property and date range are selected. Check the final URL in the message that was actually sent. A draft may have been corrected after the campaign platform imported an earlier version. Inspect redirects and confirm that the analytics implementation runs on the landing page according to the applicable consent configuration.

When a campaign appears under several names, compare the exact values in the sent links. Look for capitalization, spaces, punctuation and spelling differences. Keep the original values in the historical report and document any grouping applied for analysis. Correct future links in the register and the message template. Historical events do not automatically change when the naming convention is corrected.

If a test visit is missing, ask the analytics owner about internal traffic filters and the property's consent settings. Use the approved testing process and avoid changing production filters simply to make a test appear. Record the test time, device and destination. A single absent test visit does not establish that all customer visits are missing.

## Keep the process maintainable

Store the campaign register in the team's approved workspace and assign an owner to review new entries. Use a small set of documented names for recurring channels. Add an example URL and explain who approves exceptions. Retire obsolete templates when a destination changes so staff do not continue sending links to an expired offer.

At the end of the campaign, save the reporting dates, the selected dimensions and the source of any registration count. Record known gaps and the decisions made from the report. A later reviewer should be able to reproduce the comparison using the same definitions. Keep access to analytics and customer records limited to the people who need it.

For the next campaign, copy the register structure and verify the new destination and dates. Reuse naming conventions where appropriate while creating a distinct campaign value when the business needs separate reporting. Ask the reviewer to confirm the final links before release. This routine reduces avoidable reporting confusion and gives the owner a clearer basis for evaluating the next promotion.

## Create a naming dictionary

A naming dictionary gives the team a controlled set of values. List each approved source and medium with a definition and an example. A source might name the customer newsletter, a partner publication or a particular social platform. The medium identifies the kind of marketing channel. Write down how the team distinguishes a paid placement from an unpaid post. Use the same convention in every campaign that the business manages.

A partner may send a link in its own newsletter. Decide whether the source should identify the partner or the newsletter itself. Either choice can be useful when applied consistently, but mixing conventions makes comparisons difficult. Record the chosen convention in the register and tell the partner which link to use. If the partner changes the link, record the final value actually distributed.

Keep campaign names distinct from creative names. A campaign can contain several messages about the same event. The campaign value can identify the event promotion while the content value distinguishes the message or placement. For a recurring event, include a date or edition identifier when the team needs to separate editions. Avoid embedding employee initials when those initials have no analytical meaning.

Create a review rule for new values. The campaign owner can propose a name and the analytics owner can check for collisions with existing campaigns. Record aliases discovered in historical data without overwriting the original values. If a report groups aliases, document the mapping and apply it consistently to the reporting period.

## Test links through the delivery system

A link that works in a browser may be altered when inserted into an email template. Send a test message to approved internal recipients. Open the message in the mail clients used by the business and inspect the destination after following the link. Confirm that the page loads and that the relevant parameters survive any redirect. Record the message version and the test date.

If the destination includes a form, use the approved test procedure to check the complete path. Verify that the test submission appears in the expected system and can be distinguished from a real customer request. Ask the system owner to remove or label the test record according to normal practice. Never submit an actual purchase to test a campaign link without authorization.

Check the link on a phone with the screen oriented as a customer might use it. A registration button hidden below a large image may make the path difficult to complete. Record the observed issue and send it to the page owner. After a change, repeat the test from the message itself. A working desktop preview does not establish that the mobile path is usable.

When a campaign platform rewrites links, ask its administrator how the original destination is preserved. Some systems add their own tracking parameters. Compare the final destination with the approved register and check for duplicate parameter names. Resolve conflicts with the platform owner before distribution. Record which system adds each value so later reviewers can investigate discrepancies.

## Review a report with the right dimensions

A reporting dimension is a category used to group observations. A metric is a quantity such as sessions or an event count. Choose the grouping and measure that answer the question. A report grouped by session campaign describes activity associated with the campaign under the property's reporting rules. A report about individual events can have a different scope. Ask the analytics owner to explain the selected dimensions before comparing exports.

For an example, imagine two newsletter campaigns with 100 and 200 measured sessions. The first has 12 completed registrations recorded by the booking system and the second has 20. The raw registration totals favor the second campaign, while registrations divided by sessions produce different ratios. Check whether the booking system attributes registrations consistently and whether the periods match. Without a reliable connection, label the ratio as a comparison of aggregates and explain its limits.

If the same campaign runs for two weeks, a registration may occur after the campaign ends. Decide whether the report uses the date of the visit or the date of the registration. Record the rule and use it consistently. Keep late registrations visible in a later update when the system supports the required attribution. Do not change historical dates to force totals into the original reporting window.

Record the property, time zone and date range used for each export. A booking platform may use local time while the analytics property uses another time zone. Activity near midnight can appear on different days. Reconcile differences using the source records where appropriate and explain the remaining uncertainty. A daily comparison requires closer attention to these boundaries than a broad monthly review.

## Use AI to explain results carefully

Give an approved assistant an aggregate report with column definitions and the campaign naming dictionary. Ask it to identify observed differences and list the checks needed before drawing a conclusion. Specify that it should preserve the reporting period and distinguish measured sessions from registrations. Remove personal information and confidential campaign details that the tool is not authorized to process.

Check the assistant's calculations with a spreadsheet. For example, a change from 80 to 100 sessions is an increase of 20 sessions or 25 percent of the original value. If the earlier count is zero, a percentage change is undefined. Ask the assistant to report the counts and explain that a comparable percentage is unavailable. Review any statement that attributes a change to a particular message.

A model may suggest that a higher count proves a subject line worked better. Check whether the messages went to comparable audiences and whether both had the same opportunity to be seen. A larger mailing list can produce more visits even when the rate of response is lower. Record the alternative explanation and identify the evidence needed for a controlled comparison.

Use a consistent reporting template for recurring campaigns. Include the question, reporting period, source, measures, limitations and next decision. Ask a colleague to trace a number back to its export. Keep the checked version with the register. If the team changes the reporting definition, record the date and explain whether earlier results can be compared.

## Retire and revise campaign links

A campaign may end while its links remain in old messages. Keep the landing page useful where possible by explaining that the offer has ended and directing visitors to current information. Coordinate changes with the page owner. A redirect can affect campaign information, so test it using an example link and record the result. Avoid redirecting customers to an unrelated offer without reviewing the message they originally received.

When correcting a live link, preserve the original campaign record and add the replacement with its effective date. If a message has already been sent, ask the campaign owner whether a correction is necessary. A repaired template helps future messages and cannot change the message already in a customer's inbox. Record the action and the person who approved it.

Periodically sample active templates against the campaign register. Check that destinations remain available and that naming values follow the current convention. Assign a date for reviewing exceptions and remove obsolete templates through the team's normal process. The register then remains a useful record of the links actually used and the reporting decisions made about them.

## Keep a test record

For each approved link, record the expected destination and the values the team expects to see in reporting. After the campaign begins, check the first available report with the analytics owner. If the values differ, compare the sent message, the final destination and the property configuration. Document the finding and any correction. Keep test activity separate from customer results where the reporting system permits, and record how the team handled it.

When a campaign has several destinations, test each distinct path. A working link to the home page gives little evidence that a registration form on another page functions. Record the specific path tested and the version of the message used. Repeat the check after a landing page deployment that changes the registration workflow.

## See also

- [Reading Google Business Profile performance reports](Reading-Google-Business-Profile-performance-reports.md)

## References

- Google. (n.d.). [URL builders: Collect campaign data with custom URLs](https://support.google.com/analytics/answer/10917952). Analytics Help.
- Google. (n.d.). [Traffic-source dimensions, manual tagging, and auto-tagging](https://support.google.com/analytics/answer/11242870). Analytics Help.
