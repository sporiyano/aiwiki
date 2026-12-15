# Tracking campaign links with Google Analytics

A small retailer sends a newsletter announcing a weekend demonstration. The same offer appears in a partner's email and on a social page. The owner wants to know which placements brought visitors to the registration page. A plain link may leave the reporting system with limited information about the placement. Campaign parameters can identify the source, medium and campaign associated with a visit when the analytics collection is configured to capture them.

This example uses fictional campaign names and a website reserved for examples. Obtain approval from the site and analytics owners before changing live links. Check the organization's consent and privacy requirements for analytics collection. A tagged link can be copied or forwarded, so its label describes the link's intended placement and does not prove the identity or original source of a visitor.

## Define the campaign

Write down the business question and the action that matters. For the demonstration, the question might be how many visits and completed registrations came through each placement. Identify the landing page and the event that represents a completed registration. Verify that the event fires after a successful registration rather than when a visitor merely opens the form.

Agree on a campaign name before building links. The name demo_december can identify the same promotion across several placements. Record the campaign owner, start and end dates, destination and approved offer. Keep a separate placement identifier when the team needs to distinguish two links in the same newsletter.

Google Analytics supports manual tagging through URL parameters. Common parameters include utm_source for the source, utm_medium for the medium and utm_campaign for the campaign. The source might be customer_newsletter and the medium email. Use a consistent naming convention and record it where everyone creating links can find it.

Parameter values are case sensitive. Email and email can appear as different values in reporting. Agree on lowercase names when suitable and avoid changing established values without documenting the change. Keep names descriptive enough that a colleague can interpret the report several months later.

## Build and review the URL

Start with the approved landing address, such as https://example.com/demo. Add the campaign parameters using the team's approved URL builder. A resulting example is https://example.com/demo?utm_source=customer_newsletter&amp;utm_medium=email&amp;utm_campaign=demo_december. In an HTML document the ampersands may be represented by the HTML entity shown here. In a plain text URL the separator is an ampersand.

If the landing address already has a query string, add parameters with the appropriate separator. Use a URL builder that encodes values correctly. A question mark begins the query, and an ampersand separates query parameters. A fragment beginning with a hash belongs after the query string.

Inspect the complete link before distributing it. Confirm that the hostname and path match the approved destination. Check that each required parameter occurs once and that the values match the campaign record. A copied link can retain a parameter from an earlier campaign.

Never put customer names, email addresses or account identifiers into campaign parameters. URLs can appear in browser history, logs and analytics systems. Use placement labels that describe the campaign without identifying a person. Review any additional parameters with the privacy owner.

## Test the actual placement

Send a test message through the approved email system to a test recipient. Click the link as it appears in the message. An email platform may wrap the destination in a tracking redirect. Verify that the final page loads and that the approved parameters reach the destination.

Check the site's analytics debugging or testing tools with the analytics owner. Confirm that the test visit is collected under the intended property and that the campaign values appear where expected. Consent settings, browser restrictions or internal traffic filters may affect collection. Record the conditions of the test.

Complete a test registration if the owner has provided a safe test process. Verify the completion event and remove or label test data according to the team's process. If the event is absent, inspect the form's success behavior and collection configuration with the site owner.

A browser reaching the landing page does not establish that analytics recorded the visit. Likewise, a recorded visit does not establish that registration succeeded. Record each result separately in the campaign checklist.

## Read the report

In Google Analytics, traffic dimensions can describe the first user acquisition or a session's acquisition. Choose the dimension that answers the question. A session source can help examine visits during the campaign, while a first user source describes how a user was originally acquired.

Compare the report date range and property time zone with the campaign schedule. Record the metric definitions. Sessions, users and completed registration events count different things. One person can have several sessions and can complete more than one event if the implementation permits it.

If the newsletter shows 120 sessions and 12 registration events, a simple event-to-session ratio is 10 percent. That ratio represents events divided by sessions under the stated definitions. It cannot establish that twelve distinct people registered. Check deduplication and the event configuration before describing the result as a conversion rate.

## Maintain a campaign register

Keep the approved destination, source, medium, campaign, placement and owner in a shared register. Include the final URL, the date checked and a link to the approved creative. Record changes when a placement is edited after launch.

Review the register before launching a new campaign. Reuse the existing naming convention where the meaning is the same. Record a new campaign when the business wants to report a distinct promotion. Ask the owner to resolve ambiguous labels before links are distributed.

## Plan the placement names

A campaign register can distinguish the business promotion from the channel that carries it. For the demonstration, the campaign is demo_december. The newsletter source is customer_newsletter and the medium is email. A partner's newsletter can use partner_newsletter as the source and email as the medium. The two links share a campaign value because they promote the same event.

If the team needs to compare the headline link with the button below the description, agree on a placement convention. Google's manual content parameter can distinguish creative variants. Record the value and its meaning in the register. Avoid creating a new campaign for each button when the intended report groups the entire promotion.

Keep a separate mapping between the register and the creative used in each channel. A creative can change while the link remains the same. Record the time of the change if the team expects to compare results before and after it. A later analyst can then distinguish a change in traffic from a change in the offer.

A link pasted into a different channel retains its original labels unless someone changes them. Give staff the approved link for each placement. When a partner asks to reuse a newsletter link on a website, create an appropriate placement link through the register and verify the new destination.

## Check encoding and redirects

Suppose the approved campaign name contains a space. A URL builder can encode characters that have special meaning in a URL. Review the decoded parameter value in the builder and the resulting link in the browser. Avoid manually replacing characters without checking the final value.

A landing page may redirect from an older address to a new one. Test the actual published link through that redirect. Inspect whether the destination retains the query parameters. If it drops them, ask the site owner to review the redirect behavior using the approved change process.

Some sites use a client-side router that changes the visible address after loading. The analytics tag may read the address before or after that change. Review the collection behavior with the analytics owner and inspect the test event in the supported debugging tool. Record the landing address and the campaign values collected.

Check the mobile version of the link as well as the desktop version. An email client can open a built-in browser with different consent settings. A test that succeeds in one browser establishes behavior for that environment. Record which environments were checked and identify any important audience environment still awaiting review.

If the destination requires sign-in, confirm that the login flow returns to the approved page. Parameters may be lost during an identity redirect. Coordinate the review with the identity owner and avoid placing personal account data in the URL to preserve campaign information.

## Compare results with business records

A registration system may maintain a separate record of confirmed attendees. Compare the number of successful registrations in that system with the analytics completion events for the same period. The totals may differ because of consent choices, event delivery, time zones or repeated submissions.

For a fictional week, the registration system contains 30 confirmed records. Analytics reports 24 completion events across all sources. Do not assign the six-record difference to a particular campaign without evidence. Review event definitions and test conditions with the analytics owner. Record the difference and the limitations of the comparison.

If the newsletter shows 120 sessions and 12 completion events, check whether a session can contain multiple completions. A staff member may register several people in one session. If the business question concerns attendees, use the approved registration system count and its documented attribution method.

For a channel comparison, calculate the same metric for each placement. Suppose a partner email has 80 sessions and eight completion events. Both placements show ten events per hundred sessions under the stated definitions. Their absolute volumes differ. Check the cost and audience before deciding which placement to repeat.

A campaign report can include visitors who return directly after an earlier campaign visit. The attribution depends on the dimension and reporting configuration. Record the dimension used in the report and avoid combining first-user and session figures in the same comparison without explaining the difference.

## Investigate missing campaign values

If a report shows unexpected direct traffic, inspect the actual links that were distributed. A missing tag, a copied plain address or a redirect can affect the collected information. Review a sample of the original placements and record their final destinations.

Check whether internal test traffic was filtered. An employee may see an event in a debugging tool while the production report excludes it under an active filter. Record the filter configuration with the test. Ask the analytics owner to distinguish a collection issue from an expected reporting exclusion.

Check whether the correct property received the event. A staging site can send data to a test property while the production report uses another property. Verify the configured destination through the approved site administration process. Do not change production collection settings merely to make a test appear.

When tags appear in the URL but not in the expected dimension, examine the collection implementation and any advertising auto-tagging configuration. Google documents interactions between manual and automatic tagging. Review the official guidance for the actual setup before changing either method.

For a campaign already in progress, record the affected time window and the links involved. Correct links through the channel owner where practical. Previously sent emails may retain the original URL. Preserve the old register entry and document the replacement so a later report can distinguish the periods.

## Use an AI assistant to review the register

An assistant can help identify inconsistent names in a list of fictional campaign entries. Provide the allowed source and medium values and ask it to flag entries that differ. Compare its suggestions with the register. A model may propose merging labels that represent genuinely different placements.

For example, customer_newsletter and partner_newsletter both use email as the medium. Keep the sources separate when the reporting question requires distinguishing the senders. Ask the assistant to explain each proposed change against the naming rule. Have the campaign owner approve any change to a live link.

Use a spreadsheet validation rule or a maintained list for routine checks where appropriate. An automated check can identify an unapproved medium or a missing campaign value. It cannot determine whether the link was placed in the intended creative. Review the actual placement before release.

Keep confidential customer lists and identifiers out of the review prompt. A small set of invented URLs and labels is sufficient to demonstrate naming problems. Follow the organization's approved AI service and data handling rules.

## Close the campaign

At the end of the promotion, record the final reporting period and the date the figures were collected. Save the report definition and the relevant campaign register version. Include known collection gaps and unresolved differences with the registration system.

Check whether the landing page will remain available after the event. Coordinate any change with the site owner. Old messages can still receive clicks, so the owner may need an appropriate page for visitors who arrive after registration closes.

For the next campaign, review the register and reuse the naming rules that remain appropriate. Record changes to the rules with an effective date. This keeps older reports interpretable when the team introduces a new placement or reporting measure.

## Work through a placement comparison

Suppose the shop has a fixed budget for two email placements. The first placement costs 60 dollars and produces 12 recorded registration events. The second costs 40 dollars and produces eight events. Under the same event definition, both have a cost of five dollars per recorded event. Record the costs included in the calculation, such as placement fees and creative work.

Check whether the registrations were confirmed. A user may submit a form and later cancel. If the business measures confirmed attendees, reconcile the registration records using the approved attribution method. Keep the distinction between recorded events and confirmed attendees in the report.

The placements may reach different audiences. One newsletter could reach existing customers and the other could reach people who have never visited the shop. Document the audience and offer for each placement. A difference in results cannot be attributed to link wording alone when the audience also changed.

For a comparison of creative variants, agree on the decision before launch. Define the measure, period and any minimum evidence the team requires. Ask the person responsible for analysis to review the comparison design. Avoid changing the success measure after seeing the first results.

## Review the register with a test case

Create a fictional register with one row per placement. Include the destination, source, medium, campaign, content label and approval date. Add a row with a missing medium and another with an inconsistent capitalization. Check that the review process flags both before a link is released.

Add a link whose destination already contains a product identifier in its query string. Use the URL builder to append the campaign parameters. Open the resulting address in a test environment and verify that the product identifier remains intact. Check the fragment separately if the page links to a specific section.

A shortened link may hide the destination from the person reviewing the register. Record the approved short address and its resolved destination. Confirm that the shortening service is permitted and that the redirect preserves the intended parameters. Repeat the check after changing the destination.

Assign a reviewer to approve the final placement. The reviewer should inspect the creative that will actually be distributed and compare the link with the register. Record the reviewed version and the date. If the creative changes after approval, repeat the link check.

## Explain the limits to the report reader

A campaign label can travel with a forwarded link. A visitor who receives the link from a colleague may appear under the original placement. The recorded label provides evidence about the link used and cannot establish the complete path of the visitor.

Analytics can also group values according to channel rules. A custom medium may appear in an unexpected channel group. Inspect the underlying source and medium dimensions before changing labels. Review the applicable grouping configuration with the analytics owner.

Include the property, date range, dimension and metric in a saved report description. A colleague should be able to reproduce the comparison using the same definitions. Record whether the report includes test traffic and whether any filters were active.

When a campaign spans several months, compare equal reporting windows where appropriate. Record interruptions, changes to the offer and changes in placement frequency. These details help explain shifts in volume without assigning a cause that the data cannot establish.

## Prepare the handoff

Give the next campaign owner the naming register, the test procedure and the location of approved reports. Identify who can change the landing page and who owns analytics collection. Record unresolved collection issues with an owner and an expected review date.

Retain the original campaign labels after the promotion ends. If a naming rule changes, document the effective date and any mapping used in reporting. Historical values may still appear in reports for links distributed before the change.

For an archive, retain the final approved creative and the tested destination reference under the team's retention policy. Remove unnecessary recipient data from the archive. The record should be sufficient to explain the report without containing a customer mailing list.

## Check a corrected link

Suppose the partner accidentally used the customer newsletter's URL for one day. Record the time the incorrect link was active and the placement where it appeared. Ask the channel owner to replace it through the approved publishing process.

Test the replacement in the live placement using the authorized test procedure. Confirm the destination and parameters. Record the time of the correction and keep the original link in the change history.

For the affected day, mark the attribution limitation in the report. If the partner has a separate reliable click report, retain it as supporting evidence with its definition. Avoid assigning all traffic under the incorrect label to the partner when the same label was used elsewhere.

## Review access to analytics

Identify who can view campaign reports and who can change collection settings. Request the appropriate role through the property owner. A person preparing links may need the naming register without needing administrative access to the analytics property.

Review shared report links before distributing them. Confirm that recipients are authorized to see the underlying information. Use the organization's approved sharing process and retain the report reference in the campaign record.

When using an AI assistant for report commentary, provide only the permitted aggregate figures. Ask it to distinguish observed counts from possible explanations. Check every number and remove claims about causation that the campaign design cannot support.

## Close unresolved discrepancies

If registration and analytics counts differ, record the two definitions and the observed difference. Identify the person responsible for checking collection and the person responsible for the registration system. Keep the discrepancy open until the owner documents a resolution or an accepted limitation.

Use the next campaign's test to check the relevant event and link path. Record what the test establishes and what remains unknown about the earlier period. Keep the earlier report annotation so readers can interpret the historical figures.

## See also

## References

- Google. (n.d.). [URL builders: Collect campaign data with custom URLs](https://support.google.com/analytics/answer/10917952). Analytics Help.
- Google. (n.d.). [Traffic-source dimensions, manual tagging, and auto-tagging](https://support.google.com/analytics/answer/11242870). Analytics Help.
- Google. (n.d.). [About traffic-source dimensions](https://support.google.com/analytics/answer/15612152). Analytics Help.