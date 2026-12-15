# Comparing customer retention by acquisition cohort

A small subscription business reports that more customers returned this month than last month. The owner wants to know whether recent customers are staying longer. The total mixes people who joined at different times. A cohort analysis groups customers by a shared starting period and compares their behavior at the same age. The procedure below distinguishes website activity from actual customer retention and shows how to check the calculations.

## Define the business outcome

Ask which decision the analysis will support. The owner may want to evaluate onboarding changes or plan service staffing. Define the population, acquisition event and return event before choosing a report. Record the period, time zone and source systems.

For a subscription business, acquisition might mean the first paid subscription. Retention might mean that the subscription remains active at the end of a later month. Website visits describe a different behavior. Use the billing system for a paid subscription measure and the analytics system for a visit measure when those are the authoritative sources.

Decide how to treat cancellations, refunds and reactivations. A customer who cancels and later returns can be counted differently under different definitions. Ask the business owner to approve the rule. Record whether retention means continuous activity or activity at a particular checkpoint.

Google Analytics documents cohort exploration using an inclusion criterion and a return criterion. These are useful for exploring app or site behavior. Check the product's current definitions and limits before comparing the result with a billing-based customer measure.

## Prepare the cohort records

Create a restricted worksheet with a stable customer or subscription identifier, acquisition date and the relevant activity or status dates. Use the smallest amount of data needed. Remove names and contact details from the analysis copy. Ask the data owner how to handle customers with several subscriptions.

Assign each eligible customer to the approved acquisition period. If the period is a month, use the month of the first qualifying event. Check for earlier records before treating a returning customer as newly acquired. A limited history can make the first observed event different from the first actual event.

Record exclusions such as test accounts, canceled transactions or records with missing acquisition dates. Keep the counts and reasons. Ask the source owner to resolve missing values that materially affect the result.

Choose the age unit. Month zero can represent the acquisition month, while month one represents the next calendar month. A customer acquired on the last day has less exposure in month zero than one acquired on the first day. If that difference matters, use an approved elapsed-time definition and document it.

## Calculate retention

For each cohort, count the eligible customers at entry. For each later age, count the distinct eligible customers who meet the return criterion. Divide by the cohort's eligible starting count when that is the approved denominator. Keep the raw counts beside the percentages.

Suppose a fictional January cohort contains one hundred new customers. Sixty meet the month-one criterion and forty-five meet the month-two criterion. The corresponding rates are sixty percent and forty-five percent. A February cohort of eighty customers with fifty meeting month one has a rate of sixty-two and a half percent.

Compare January month one with February month one only when both periods are complete and use the same rule. February's higher observed rate describes these cohorts. It does not establish that a February campaign caused the difference. Examine changes in acquisition mix and service conditions.

A customer can meet a return criterion more than once in a period. Count the customer once for a customer-based measure. If the measure counts transactions, label it accordingly and do not divide it by customers while calling the result a retention percentage.

For continuous retention, a customer who fails the required condition in an earlier period may no longer qualify later. For period activity, a customer can return after an inactive month. Record the method and test a customer with a gap. The two methods can produce different results from the same history.

## Handle incomplete periods

A recent cohort may not have reached the age being reported. Leave that cell unavailable or mark it not yet observed. Enter zero only when the complete period was observed and no eligible customer met the criterion. A table filled with zeros for future months makes recent cohorts appear to perform poorly.

Check the reporting cutoff and data delays. A payment may settle after the transaction date, and a site event may arrive after the report is first viewed. Ask the source owner when a period is considered complete. Record the extraction date and refresh the analysis according to that rule.

If comparing several cohorts, show which ages are available for each. An average across all visible cells can mix different cohort sizes and ages. Define the comparison explicitly, such as a weighted month-one rate for cohorts with complete observation.

For a weighted rate, sum the qualifying return counts and divide by the sum of the corresponding starting counts. An unweighted average gives each cohort equal influence. Both summaries answer different questions. Record which method the owner needs and retain the underlying figures.

## Build an exploration in Analytics

For a website or app activity question, use an authorized Google Analytics property. Open the exploration area and choose the cohort template described in Google's help. Select the inclusion and return criteria available for the property. Record the selected dimensions, date range and time granularity.

Check what the property actually collects. A return criterion based on any event can include a visit that does not involve a purchase. A purchase event requires a correctly configured implementation. Ask the analytics owner to verify the event definition using the approved testing process.

Record the identity and reporting limitations described for the property. A person using several devices may not be represented as one individual under every reporting method. Do not equate an analytics user count with a billing account count without a verified mapping.

Inspect the cohort table for incomplete cells and unexpected changes. Compare a sample with approved source records where a reliable connection exists. If the counts differ, examine the inclusion rule, date range and identity definition before treating either report as wrong.

## Use a worksheet for billing records

Create one row per cohort and age in the analysis worksheet. Include the cohort starting period, age, eligible count, qualifying count and calculation. Store the exact rule for qualifying activity in a notes sheet. Use approved database or spreadsheet operations to remove duplicate customer-period rows.

For example, a customer has two paid invoices in the same month. A customer retention measure counts one qualifying customer, while a revenue measure includes the relevant amounts under the accounting rules. Check the grouping key before aggregating. A join to invoice lines can multiply customer rows.

Ask the billing owner to review a sample of cancellations and reactivations. Check effective dates against the approved definition. A cancellation requested in one month may take effect in the next. Use the date required by the measure and retain the source reference.

Test the calculation with fictional customers whose histories are known. Include one continuous subscriber, one cancellation and one reactivation. Calculate the expected cells manually. Compare the worksheet and correct any difference in the grouping or eligibility rule.

## Interpret changes with context

A cohort acquired during a promotion may include customers with different needs from those acquired in a normal month. Record acquisition channels and material changes in pricing or onboarding. If the business compares segments, ensure each segment uses the same eligibility and return rules.

Small cohorts can produce large percentage swings from a few customers. Report counts alongside percentages. Ask the owner whether the available sample supports the decision. Avoid identifying individual customers through very small groups in a general report.

An assistant can help describe a sanitized cohort table. Give it the definitions and reporting cutoff. Ask it to distinguish observed differences from possible explanations. Verify every calculation against the worksheet and remove claims that a change caused retention to improve without supporting evidence.

## Maintain the analysis

Save the source reference, extraction date, query or worksheet version and approved definitions. Record which periods are complete. Ask a colleague to reproduce one cohort from the authorized records and check the denominator.

When the definition changes, preserve the previous series and explain the effective date. If a new rule is applied to earlier periods, document the recalculation and verify a sample. Keep the decision about comparability with the report.

Review the next completed period using the same method. Record what changed in the business and which observations warrant further investigation. A cohort report can identify where retention differs and guide a review of the underlying customer experience.

## Construct a small cohort table

Start with fictional customer histories. Suppose January has four eligible customers and February has three. In February, three January customers meet the return rule. In March, two January customers and two February customers meet it. The January month-one rate is three divided by four, or seventy-five percent. The February month-one rate is two divided by three, or about sixty-seven percent.

The January month-two rate is two divided by four, or fifty percent. February month two would refer to April. If the reporting cutoff is the end of March, leave that cell unavailable. The absence of April data is a timing limitation. It does not mean that no February customers will return.

Build the worksheet with one row per cohort and age. Use the cohort identifier to join the eligible count to each age row. Check that the join returns one eligible count per cohort. If the eligibility table contains several rows per customer, resolve that duplication before calculating the denominator.

For a calendar-month analysis, calculate age from the difference between the acquisition month and activity month. January to February is one month, regardless of the number of days between events. If the business needs elapsed thirty-day windows, define them separately and test customers acquired near a month boundary.

A weighted month-one rate for the example is five qualifying customers divided by seven eligible customers, or about seventy-one and four tenths percent. The unweighted mean of the two cohort percentages is about seventy and eight tenths percent. The difference is small here because the cohorts are similar in size. Larger differences in cohort size can make the methods diverge substantially.

## Test the definition with individual histories

Use a fictional customer who joins in January, remains active in February, cancels in March and returns in April. Under a continuous-retention rule, the customer may stop qualifying after the cancellation. Under a period-activity rule, the customer can qualify again in April. Record the approved interpretation and test the worksheet against it.

A customer may cancel and reactivate within the same month. Ask the billing owner whether the measure uses month-end status or any paid activity during the month. Those rules can produce different answers. Check the effective timestamps and the reporting time zone before assigning the event to a month.

If a customer has two subscriptions, decide whether the unit is a customer or a subscription. A customer-based measure can count the person once when either subscription qualifies. A subscription-based measure counts each eligible subscription separately. Keep the identifiers and aggregation rules consistent with the approved unit.

Review records that merge or split accounts. A change in the billing identifier can make an existing customer appear new. Ask the source owner for the approved identity mapping and effective date. Avoid attempting to infer identity from names in a general analysis copy.

## Review acquisition mix

Two cohorts can have different retention because they contain different kinds of customers. A promotion may attract people who need a short trial, while a referral channel may attract customers with an ongoing need. Examine the mix using approved attributes and consistent definitions. Keep the descriptive finding separate from a causal claim.

For a fictional example, January contains mostly referred customers and February contains many promotion customers. Compare month-one results within each channel where the sample supports it. Report the group sizes. A difference in the overall rates may reflect the changing mix even when channel-specific rates remain similar.

If a segment contains very few customers, follow the business's reporting rules for suppressing or combining small groups. Ask the data owner to review the risk of identification. Keep restricted detail available only to authorized reviewers.

## Check an AI-generated interpretation

Provide the assistant with an aggregate table and the definitions. Ask it to describe the observed differences and identify which cells are incomplete. Instruct it to avoid inventing explanations for customer behavior. Check its arithmetic and verify that it compares the same age across cohorts.

For example, a statement that February retained more customers could refer to a count or a rate. Ask which measure the statement uses. A larger cohort can have more returning customers and a lower rate. Revise the narrative to include the starting count and qualifying count.

Have the report owner review the conclusions before distribution. Record the source version and the date of approval. Keep hypotheses about onboarding or pricing in a separate list of questions to investigate.

## Compare the next completed period

When April closes, fill the newly observable cells using the same rules. Check whether any earlier source records were corrected. Record the date and reason for revisions to historical counts. Preserve the earlier report so readers can understand differences between versions.

If the owner changes the return rule, calculate a separate series under the new definition where the data permits. Label both series and document the effective date. Do not combine the new cells with older cells as though the definition had remained constant.

Ask a second reviewer to calculate one cohort manually from a small approved sample. Compare the result with the worksheet and inspect any mismatch in dates, identifiers or status. Record which cases were examined and which remain unresolved.

## Configure the exploration carefully

In the authorized property, open Explore and select the cohort exploration template. Record the inclusion and return criteria selected in the interface. Check the date range and granularity. Google's documentation describes the available settings and limitations; review them with the analytics owner for the property in use.

An inclusion criterion based on a first visit may differ from a first purchase. If the question concerns paying customers, verify that the property collects the relevant purchase event and that its definition matches the intended population. Ask the analytics owner whether the exploration can represent the required rule. Use an approved billing analysis when it cannot.

Check the return criterion independently. A general event can include activity unrelated to the business outcome. Record the event name and what triggers it. Review the implementation with the owner using an approved test journey. A test event should be identifiable in the appropriate diagnostic process.

If the exploration offers a breakdown, record the dimension and its scope. A channel breakdown may describe acquisition under the property's attribution rules. Ask the analytics owner how it is assigned. Do not assume that the same dimension in a billing export has identical values.

## Review changes in the customer journey

A retention difference can suggest an operational question. Suppose recent subscribers return less often to use a service. Check whether onboarding instructions changed, whether service availability changed and whether the acquisition mix differed. Record the source of each observation. The cohort table alone cannot distinguish these explanations.

If the owner proposes an onboarding change, define the expected outcome and the period needed to observe it. Record which customers receive the new process. Review comparable cohorts after the observation period and examine other changes that could affect the result. Use the business's approved evaluation method for any causal claim.

For a small pilot, report the number of participants and the observed outcomes. A few customers can materially change a percentage. Include unresolved cases and the reason they remain unclassified. Ask the owner whether further observation is needed before expanding the change.

## Verify the report presentation

Check the row and column labels in the final table. A reader should be able to identify the acquisition period, age and measure without consulting the analyst. Include the data cutoff and explain the symbol used for incomplete cells. Make sure chart colors have accompanying labels.

If a chart displays only percentages, provide access to the corresponding counts under the approved reporting rules. Check that the chart does not connect an unobserved future cell to a zero value. Ask a colleague to explain one row and one column. Correct labels that lead to inconsistent interpretations.

Retain the report version and the approved distribution list. When correcting a historical value, record the source change and the date. Notify the report owner if a decision relied on the earlier figure. Keep the original version under the applicable retention rules.

## Check the denominator in a combined report

A combined retention figure should include only cohorts that have reached the selected age. For example, if January and February have completed month two but March has not, exclude March from the month-two denominator. Record the eligible starting counts for the included cohorts. The inclusion rule changes with age.

If a report combines age-specific rates across several cohorts, show the number of customers represented at each age. A rising rate can reflect the exclusion of a large recent cohort. Inspect the individual rows before interpreting the combined figure as an improvement.

Keep the approved reporting definition with the table. Ask the reviewer to calculate a combined rate from the counts and compare it with the displayed value. Investigate rounding differences and any missing cohort. Record the check date and reviewer in the analysis record.

## Review a retention decision

If the owner is considering a change to onboarding, document which cohort received the new process and when. Check whether the change reached all intended customers. A cohort spanning the transition may contain both versions. Separate those customers where the approved records support it, and record the remaining uncertainty.

Ask the owner to define the observation period before interpreting the results. A customer acquired yesterday cannot contribute to a completed month-one outcome. Schedule the review after the required data is available. Preserve the decision record even when the result does not support a change.

Record whether a cohort contains both process versions before comparing it with a cohort that received only one. Keep the version assignment in the approved analysis data and verify a sample with the process owner.

Ask the billing owner to confirm that the status dates reflect effective changes and that late adjustments are included through the stated cutoff.

## See also

- [Tracking AI-assisted marketing links with UTM parameters](Tracking-AI-assisted-marketing-links-with-UTM-parameters.md)

## References

- Google. (n.d.). [Cohort exploration](https://support.google.com/analytics/answer/9670133). Analytics Help.
