# Testing AI-written marketing variants

A retailer asks an AI assistant to draft two descriptions for a demonstration event. The marketing team wants to know which version leads more visitors to register. A controlled comparison can provide evidence about the effect of the wording under the tested conditions. The result depends on how visitors are assigned, what counts as a registration and how long the test runs.

The following example uses fictional traffic and registration counts. Obtain the campaign owner's approval before changing a live page. Follow the site's privacy and experimentation policies and involve an analyst when the design requires statistical review.

## Define the decision

Write the business question in a form the team can answer. For example, does description B increase the fraction of eligible visitors who complete a registration compared with description A? Identify the page, audience and decision that will follow the result.

Choose one primary outcome before launch. Define the numerator as completed registrations and the denominator as eligible assigned visitors when the system supports that measurement. Specify how repeated visits and multiple registrations are counted.

Record secondary measures such as form errors and cancellations. A variant that increases submissions while creating more invalid registrations may be unsuitable for the business. Define the conditions that would cause the team to stop or investigate the experiment.

Review both descriptions for factual accuracy. Verify the event date, location, price and terms against the approved event record. AI-generated wording may add a discount or guarantee that the business never authorized.

## Design the comparison

Use the approved experimentation platform to assign eligible visitors to variants according to the documented randomization rule. Record the assignment unit, such as a visitor or session. The choice matters when the same person returns.

Keep the rest of the experience consistent where practical. If the team changes the button, price and description together, the result applies to the combined change. Record every difference between variants.

Define eligibility and exclusions in advance. Staff test traffic may need to be excluded under a documented rule. Check that the same rule applies to both variants. Avoid removing visitors based on whether they registered.

Set the planned duration and sample size with the analyst. The required sample depends on the baseline rate, the smallest effect worth detecting and the chosen error tolerances. A small business with limited traffic may need a longer test or a different research method.

Record the planned analysis and stopping rule. Repeatedly checking an ordinary fixed-sample significance test and stopping when it looks favorable can distort its error rate. Use a method designed for interim decisions if the team needs to monitor results continuously.

## Verify measurement

Test the page in the approved staging environment. Confirm that assignment persists as intended and that each variant displays the approved text. Complete a fictional registration and verify that the event occurs only after success.

Check mobile and desktop layouts. A long description might push the registration button below the visible area. If that difference is part of the variant, document it as part of the experience being tested.

Confirm the analytics property, time zone and event definition. Verify that assignment and completion can be linked through the approved measurement method. Keep personal information out of experiment labels.

Inspect test data for missing and duplicate events. A form retry can produce two completion events for one registration. Apply the agreed deduplication rule and check the result against the registration system.

## Read a worked result

Suppose variant A receives 500 eligible assigned visitors and 40 register. Variant B receives 500 and 50 register. The observed rates are eight percent and ten percent. The absolute difference is two percentage points. The relative increase is 25 percent compared with A.

These figures alone do not establish that B is better for future visitors. Random variation can produce differences. Ask the analyst to calculate the uncertainty using the planned method and assumptions. Record the estimate and interval or test result alongside the counts.

Check that assignment counts are consistent with the intended allocation. An unexpected imbalance can indicate an implementation issue or a problem with eligibility. Investigate the assignment records before interpreting the outcome.

Review the guardrail measures. If B has more form errors, inspect the error records and determine whether the difference reflects the page or another change. Document unresolved concerns before deciding whether to adopt the variant.

## Record the decision

Save the approved variants, assignment rule, date range and analysis. Record the primary outcome, counts and uncertainty. Include any departures from the plan and explain their effect on interpretation.

The campaign owner should approve the release decision. A result can be inconclusive when the evidence is insufficient. Keep the existing approved copy or plan a new test under the team's process.

Verify the published page after the decision. Check the text, registration link and analytics configuration. Record the released version and the person responsible for monitoring it.

## Plan the measurement in detail

Write the experiment identifier and variant identifier into the approved measurement system. Record when an eligible visitor is assigned and when the primary outcome occurs. Check the platform's rules for returning visitors and consent changes. Document how missing assignment data will be handled.

For a fictional test, the site assigns each eligible visitor once to either A or B. A visitor who returns three times remains in the same group. If the visitor registers once, the outcome is one success for that assigned visitor. A later duplicate form submission does not add another success.

Compare the experiment report with the registration system using the approved reconciliation method. The registration system may contain records from visitors who did not consent to analytics. Record the difference and determine whether the experiment platform has an authorized way to measure the defined outcome.

Check the assignment distribution by date and device category where permitted. An overall balance can conceal a period when one variant failed to load. Investigate the affected interval and apply the preplanned data quality rule. Do not remove an interval simply because its result is unfavorable.

Review the assignment implementation with the platform owner. If assignment occurs by session, a returning visitor can see both variants. That affects the interpretation of visitor-level results. Choose a design that matches the unit of analysis or document the limitation.

## Understand absolute and relative differences

In the example, 40 of 500 assigned visitors register for A and 50 of 500 register for B. Divide each count by its denominator. The resulting rates are 0.08 and 0.10. Subtracting gives 0.02, or two percentage points.

The relative difference divides the absolute difference by the baseline rate. Dividing 0.02 by 0.08 gives 0.25, or 25 percent. Both descriptions refer to the same observed data. Include the counts so readers can see the scale of the comparison.

A small baseline can produce a large relative change from a few events. Suppose two of 100 visitors register for A and four of 100 for B. The relative increase is 100 percent, while the absolute change is two percentage points. The small event count makes uncertainty particularly important.

Use an appropriate statistical method for the sample and design. NIST describes methods for comparing proportions, including conditions under which a normal approximation is used. Ask the analyst to verify those conditions. Record the method and assumptions with the result.

## Interpret uncertainty

An estimated difference varies across samples. An interval can communicate the uncertainty under the chosen statistical method. Record the confidence level and whether the interval concerns an absolute or relative effect. A confidence interval is not a guarantee about future performance.

Suppose the interval for the absolute effect includes zero. The observed data may be compatible with both a small decrease and an increase under the method. Review whether the test had enough information to distinguish effects important to the business. Record an inconclusive result when the evidence cannot support the planned decision.

A statistically detectable change can be too small to justify the cost of implementing it. Compare the estimated business benefit with design, maintenance and operational costs. Use the value of a confirmed registration when that is the relevant outcome.

Do not select a subgroup after inspecting results and present its difference as the original primary finding. Exploratory subgroup results can suggest a future test. Record which analyses were planned and which were exploratory.

## Review the creative with the source owner

Keep the approved text for each variant in the experiment record. Identify which wording differs. If B includes a new promise about availability, verify the promise with the event owner before launch.

Check accessibility and layout for both versions. A longer headline can wrap differently on a phone and obscure a date. Review the rendered pages at the supported screen sizes. Record any change made after the initial approval.

An AI assistant can help draft candidate wording using approved event details. Give it the permitted claims and the intended audience. Review every factual statement and link against the source. Keep unsupported claims out of the test.

If a variant must be corrected during the test, record the time and reason. Consult the analyst about the effect on the planned comparison. A material change can create a new treatment that needs a separate evaluation.

## Monitor without changing the decision rule

Set up monitoring for technical failures and customer harm using the team's approved process. A broken registration form can require an immediate stop. Record operational stop conditions before launch.

Keep routine monitoring separate from the final statistical decision. If the design uses a fixed sample, follow its stopping rule. If the team needs a sequential design, have the analyst specify a method that accounts for interim looks.

Record interruptions, outages and changes to the event offer. A holiday or a change in registration availability can affect the audience. The analyst should review whether these events change the interpretation of the test.

When the event reaches capacity, stop accepting registrations through the approved process. Document the time and how the experiment platform handles subsequent visitors. Do not count a waitlist submission as a completed registration unless the original outcome definition included it.

## Reconcile the experiment data

For each variant, reconcile eligible assignments, recorded outcomes and excluded records. Check for duplicate visitor assignments and registrations without a corresponding assignment. Follow the approved rule for each exception.

Suppose A has 500 eligible assignments and 40 confirmed outcomes. B has 500 assignments and 50 outcomes. The total is 1,000 assignments and 90 outcomes under the example's counting rules. Verify the underlying identifiers through the approved analysis process.

If a report shows 92 outcomes, inspect the two additional records. They may be duplicate events or registrations outside the experiment. Record the reason and apply the preapproved rule consistently across variants.

Check the time boundary. A visitor assigned near the end of the test may register later. Define the observation window in advance and allow the required time for outcomes to arrive. Record the final extraction time.

## Decide what to publish

Prepare a decision record with the question, design, counts, estimated difference and uncertainty. Include the cost of implementing the variant and the guardrail results. Identify the person who approved the decision.

If the result supports adoption, release the approved creative through the normal site process. Verify the page and registration flow after release. Record the production version and monitor the relevant operational measures.

If the result is inconclusive, document the reason. A future test can use the observed baseline for planning, with appropriate caution. Avoid repeatedly extending the original test until a favorable result appears.

Keep the experiment record accessible to the next campaign owner. Include the source creative, measurement definitions and any known data limitations. Retain the record according to the organization's policy.

## Review a failed measurement

A test may show no registrations for one variant because its completion event was never configured. Check the actual registration records and the event implementation. Verify the problem with a fictional transaction in the approved test environment.

Record the affected period and determine whether the primary outcome can be reconstructed under the approved analysis plan. Consult the analyst before using a substitute measure. Clicks on the registration button do not establish completed registrations.

Correct the measurement through the site owner's release process. Test both variants and verify the event against the source system. Document whether the original experiment remains interpretable or needs to be restarted.

## Estimate the sample before launch

The analyst needs an estimate of the baseline registration rate and a minimum effect worth detecting. Obtain the baseline from a comparable period and record its source. A holiday campaign can have a different audience from an ordinary week.

Specify the desired statistical power and error tolerance with the analyst. These choices influence the required sample. Record the method used to calculate the target. Include expected exclusions and the time needed for outcomes to mature.

If the site receives 100 eligible visitors per day, a target of 2,000 assignments requires approximately 20 days at that constant rate. Actual traffic may vary. Review the planned calendar coverage and whether the promotion will remain available for the whole period.

When the available traffic cannot support the planned comparison, consider a qualitative review of the copy or a larger change with an appropriately designed test. Record what the alternative can establish. Interviews can reveal confusion in a description without measuring its effect on conversion.

## Review an AI-generated variant

Give the assistant the approved event facts and a description of the audience. Ask it to preserve price, date, location and eligibility. Request a short explanation of the proposed change for the reviewer.

Compare the copy with the source record. A draft may change a demonstration into a free consultation or imply that every attendee receives a discount. Remove unsupported claims and verify the final wording with the campaign owner.

Check that the variants communicate the same offer when the test concerns wording. If one version changes the offer, record the different treatment and review its approval. Do not attribute an observed difference solely to the phrasing.

Use the approved content workflow to lock the tested versions. Record the exact text or version references. A silent edit during the experiment can change what later visitors receive.

## Investigate an unexpected allocation

Suppose the platform was configured for equal assignment but the report shows 700 visitors in A and 300 in B. Check the assignment logs and eligibility rules. Determine whether the imbalance exceeds what the planned randomization and sample would reasonably produce with the analyst's method.

Inspect whether one variant failed on a device category. A loading error can cause the analytics event to be absent even when assignment occurred. Compare server-side or other approved assignment records with the collected page events.

Document the affected period and the root cause where established. If the team cannot reconstruct valid assignments, mark the analysis as compromised. Correct the implementation and approve a new test plan before restarting.

## Preserve a decision that can be reviewed

Save the analysis code or report definition with the source extract reference. Record the date of extraction and any exclusions. A later report may change when delayed registrations arrive, so retain the version used for the decision.

Include the effect estimate in the units relevant to the owner. For example, two additional registrations per hundred eligible visitors would imply twenty per thousand if the effect held under similar conditions. State the uncertainty and the limits of applying the estimate to another campaign.

Review results by device only as planned or label the analysis exploratory. A change that appears favorable on one device may reflect small sample sizes. Ask the analyst to review any proposed follow-up test.

After release, monitor the agreed operational measures. If registration errors rise, follow the site's incident process. Keep the experiment decision separate from the incident record and link the two when appropriate.

## Review a second campaign

A later campaign may reuse the winning description for a different audience. Verify its facts and suitability with the new owner. The original test establishes evidence for the earlier context, including its offer and traffic sources.

Record the new campaign's objective and baseline. Decide whether a new experiment is warranted based on the business decision and available traffic. Preserve the earlier results with their original definitions.

## Check the business interpretation

Suppose the estimated improvement is small and the new variant requires ongoing manual updates. Estimate the cost of maintaining the text across locations. Compare that cost with the expected value of additional confirmed registrations using the owner's approved assumptions.

Record uncertainty in the business estimate as well as in the experiment. Event capacity may limit the value of additional registrations. If the event already fills every available place, a higher registration rate may change the time to fill rather than the final attendance.

For a later decision, review whether the event and audience remain comparable. A test on an introductory demonstration may not predict results for an advanced workshop. Document the scope of the evidence in the release note.

## Review the experiment record

A reviewer should be able to reproduce the reported rates from the saved counts. Verify the denominator for each variant and check whether the analysis includes all eligible assignments. Record the reason for each exclusion and apply the same definition to both groups.

For a hypothetical case with 48 registrations among 600 assigned visitors, the observed rate is eight percent. If another group has 60 registrations among 600, its observed rate is ten percent. Check the calculation independently and retain the original counts beside the result.

Review whether an assignment can occur without the page being displayed. The analysis plan should specify how such cases are counted. Ask the analyst to review any departure from that plan. Record the operational problem separately from the estimated effect.

Archive the approved experiment record with the campaign materials. Include the test identifier and the date of the decision. A later owner should be able to distinguish the tested creative from a subsequent copy edit.

If the assignment unit is a session, label the reported rates as session rates. Review the effect of returning visitors with the analyst. Keep the assignment definition with the report so readers can interpret the denominator correctly.

For an experiment with several locations, record whether assignment occurs within each location. Review the planned analysis with the analyst if traffic patterns differ substantially. Preserve the location definitions in the experiment record.

Record the analyst's review of the assignment data and retain the approved calculation with the experiment record. Include any change to the planned analysis and its reason.

## See also

## References

- NIST/SEMATECH. (n.d.). [Comparing two proportions](https://www.itl.nist.gov/div898/handbook/prc/section3/prc33.htm). e-Handbook of Statistical Methods.
- Google. (n.d.). [Google Analytics events](https://developers.google.com/analytics/devguides/collection/ga4/events). Google for Developers.