# Estimating the cost of an AI API workflow

A small business considering an AI-assisted service desk needs to estimate the cost of processing a month of messages. The cost depends on the model, the amount of input and output, the number of attempts and any additional services used. An estimate should connect those quantities to a measured workload. A price per million tokens alone cannot tell the owner what a completed request will cost.

This example uses fictional rates and volumes for arithmetic. Obtain current prices from the provider for the exact model and service tier before budgeting. Record the date, currency and applicable terms. Prices and billing categories can change.

## Identify the unit of work

Define a business operation such as classifying one incoming message. Identify whether the operation requires one model request or several. A workflow might first classify the message, then retrieve policy text and request a summary. Count the requests at each stage.

Measure the number of source messages in a representative period. Separate ordinary messages from long threads and attachments. Averages can conceal a small group of expensive requests. Record how the sample was selected and which workload types it excludes.

List nonmodel components such as document processing, storage and retrieval. Include service charges where applicable. Record staff review time separately so the owner can distinguish the API bill from the operating cost.

## Understand token quantities

A token is a unit used by the model's tokenizer. It may represent part of a word, punctuation or another text element. Token counts vary with language, content and model. Use the provider's usage information or supported token counting tools for the selected model.

Input can include instructions, conversation history and retrieved passages. A short user message may therefore generate a substantial input count. Output includes the model's generated response under the provider's billing rules. Review the model documentation for any additional billed token categories.

Record cached input separately when the provider offers a distinct rate. Do not assume a cache hit from repeated text alone. Use the actual usage fields and current cache documentation. Some services also charge for storage or tool calls independently of text tokens.

## Calculate a simple estimate

Suppose a fictional model charges two dollars per million input tokens and eight dollars per million output tokens. A request uses 1,500 input tokens and 300 output tokens. The input cost is 1,500 divided by one million multiplied by two dollars, or 0.003 dollars. The output cost is 300 divided by one million multiplied by eight dollars, or 0.0024 dollars.

The combined token cost is 0.0054 dollars per request under those assumptions. Ten thousand identical requests would cost 54 dollars. The calculation excludes retries, additional tools, taxes and other charges. Record those exclusions beside the estimate.

For a workflow with two calls, calculate each call separately. If a second call uses a different model or service tier, apply the corresponding rate. Sum the costs across stages. Keep the intermediate quantities so a reviewer can update one assumption without rebuilding the entire estimate.

## Collect representative usage

Run an approved test with representative fictional or permitted data. Capture the model identifier, request stage, usage fields, completion status and time. Use a request reference that can be linked to the business operation without exposing message contents in general logs.

Include short messages, long threads and requests that require review. Record the distribution of input and output sizes. Check whether failed or retried requests report usage. Follow the provider's billing documentation when interpreting missing usage information.

Measure the number of attempts per completed operation. A workflow that retries frequently can cost more than a calculation based on successful calls alone. Investigate the reasons for retries before changing limits or model settings.

For a sample of 100 operations, suppose the service makes 110 requests. Use the measured usage for all billed requests when calculating the sample cost. Divide by 100 to estimate token cost per completed operation, provided all 100 operations reached the defined completion state.

## Build a budget range

Estimate low, expected and high volumes using business forecasts. Apply measured usage to each scenario. Record the assumed mix of short and long requests. A seasonal increase in long messages can change cost even when the number of messages stays constant.

Set a review threshold with the budget owner. Identify which team receives alerts and what action is permitted when spending approaches the limit. A billing alert may notify an operator without stopping requests. Verify the provider's actual controls before relying on an automatic stop.

Record the expected service behavior when a limit is reached. The team may route messages to manual handling or delay nonurgent work. Confirm that the fallback preserves source references and does not lose requests.

## Reconcile the estimate with billing

Compare the provider's usage report with application records for the same period and project. Check time zones, model names and service tiers. Other applications sharing a project can contribute to the bill. Use approved project separation where the organization needs clear ownership.

Investigate differences by billing category. Tool charges, cached tokens or a changed model configuration can explain a difference. Record the source of each rate and the version of the pricing information used. Refer unexplained charges to the account owner.

Keep credentials out of spreadsheets and review notes. The owner can provide authorized billing exports or aggregate usage figures. Store sensitive operational records in the approved location.

## Separate input, output and other charges

A request can have a different price for input and output. In the fictional rate card, output is four times as expensive per token as input. A workflow that produces long summaries can therefore have a different cost profile from one that assigns a short category. Measure both rather than estimating from the length of the original message.

Suppose a classification stage uses 1,000 input tokens and 50 output tokens. At the fictional rates, input costs 0.002 dollars and output costs 0.0004 dollars. The stage costs 0.0024 dollars. A summary stage uses 2,000 input tokens and 400 output tokens, costing 0.004 and 0.0032 dollars respectively. Together the stages cost 0.0096 dollars before other charges.

For 5,000 operations with both stages, the estimated token cost is 48 dollars. If only half of the messages need the summary stage, calculate the classification cost for all 5,000 and the summary cost for 2,500. Document the decision rule and confirm that the measured fraction is representative.

A retrieval step can add input tokens by supplying reference passages. Record the number and length of passages included in the request. If a later version adds more context, repeat the sample measurement. Review answer quality as well as cost before reducing the amount of reference material.

## Account for retries and failures

A retry may occur after a network timeout or a service error. The application may not know whether the provider completed the original request. Use the provider's usage and billing records to establish what was charged where possible. Keep attempt identifiers linked to the business operation.

Suppose 100 operations generate 105 attempts. If all attempts have the same billed token usage, the estimate based on 100 calls understates the model charge by the cost of five attempts. In practice, failed and successful attempts can have different usage. Calculate from measured categories rather than applying a fixed retry percentage without checking.

Distinguish abandoned operations from completed ones. If 100 operations are submitted and 96 complete, report both counts. The cost per completed operation can include billed attempts for the four abandoned operations. Record whether manual review cost is included in that measure.

Investigate repeated failures before increasing retry limits. A malformed input may fail on every attempt. A temporary service problem may justify a bounded retry under the application policy. Record the failure category and the reason for the approved recovery behavior.

## Compare model configurations

A business may evaluate two model configurations for the same task. Use the same representative inputs and acceptance criteria. Record the model identifier, settings, schema and prompt version for each run. Include the cost of retries and any additional review work.

A lower token price can be offset by longer responses or more frequent corrections. For example, one configuration may produce shorter summaries that require staff to open the original message more often. Measure review time for both configurations using the team's approved evaluation process.

Keep quality outcomes visible beside cost. Record the number of accepted, corrected and unresolved results. A configuration that fails the minimum quality requirement should remain marked as unsuitable for the task until the owner approves a change.

Compare the same business unit across configurations. A price per request can be misleading when one configuration uses two requests per operation and another uses one. Calculate the cost per completed operation from the full workflow.

## Maintain a dated rate register

Store the provider, model, service tier, currency and effective date with each rate. Record the source link and the person who verified it. Include separate entries for input, output and any applicable cached or tool usage categories.

Review the provider's pricing conditions for the actual request. Context length, processing mode and other documented factors can affect the rate. Avoid copying a headline rate into a budget without recording the conditions that apply to the workload.

When a rate changes, retain the earlier value for historical reconciliation. Apply the new rate to the appropriate effective period. If the provider bills in another currency, record the exchange rate source and date used for the business budget.

Keep estimates and invoices separate. An estimate uses assumed volume and usage. An invoice reflects the provider's billing definitions and adjustments. Document a variance and investigate material differences with the account owner.

## Build a monthly forecast

Suppose the business expects 8,000 ordinary messages and 2,000 long messages. Use measured usage for each group. If ordinary messages cost 0.006 dollars per completed operation and long messages cost 0.025 dollars, the estimated model cost is 48 plus 50 dollars, or 98 dollars.

A higher-volume scenario can use a documented forecast for each group. If long messages increase during a promotion, change that assumption independently from the ordinary message count. The budget owner can then see which business change drives the increase.

Add separately estimated storage, document processing and other service costs. Record whether those costs are fixed or vary with volume. Include the staff time needed to review exceptions if the forecast is intended to represent total operating cost.

Review the forecast at an agreed interval. Compare actual volume, average usage and unit prices with the assumptions. Attribute the difference to the measured components where possible. Record any difference that remains unexplained.

## Check spending controls

Identify who can view usage, change project limits and deploy application credentials. Use the organization's approved identity and secret management procedures. Keep credentials out of budget reports.

An alert threshold may notify an owner without blocking requests. Verify the current behavior of the provider's controls and the application's own limits. Test the approved fallback in a nonproduction environment where possible.

For an application limit, define the period, the unit counted and the behavior when the limit is reached. A daily request limit differs from a monthly currency budget. Record who may authorize an exception and how the system preserves pending work.

Review the monitoring path after changing project configuration. Confirm that the intended owner receives the alert and can locate the usage report. Record the test result and the date of the next review.

## Explain the estimate to a decision maker

Present the expected volume, measured usage, rates and cost range together. Identify the sample period and the workloads omitted from the test. A reader should be able to recalculate the estimate using the recorded assumptions.

For a proposed launch, record the maximum workload the team can support under its approved budget. Include the operational response if demand exceeds the forecast. Assign an owner to review the first billing period.

Keep the calculation sheet with the project documentation. Use fictional examples for general training and restrict access to actual usage records as required. Record the date of the estimate and the next planned review.

## Work through a billing variance

Suppose the forecast for a month was 100 dollars in model charges. The invoice shows 125 dollars for the same project. Begin by checking the invoice period and currency. Confirm that the forecast and invoice cover the same models and service tiers. Separate taxes and adjustments where the invoice identifies them.

Next compare the expected and actual number of operations. If the business processed more messages than forecast, estimate the effect of the additional volume using the original usage assumptions. Then compare actual input and output quantities per operation with the assumptions. Record the effect of the changed workload mix.

Suppose an application release began including an entire conversation in each request. The average input count can rise even if message volume stays constant. Review the release date and usage by stage. Test an approved change to history selection against the quality requirements before estimating savings.

A changed rate can also explain a variance. Use the dated rate register to apply the appropriate price to each period. Record the difference between the estimate using the prior rate and the estimate using the applicable rate. Refer unexplained invoice differences to the account owner with the supporting usage references.

## Evaluate a pilot budget

For a pilot, set a time window and a defined set of operations. Record the expected maximum volume and the rate assumptions. Estimate the cost of manual review and any document processing. Identify who can pause the pilot through the approved operational process.

During the pilot, compare cumulative usage with the forecast. Investigate a sudden rise in requests per operation. An application loop can generate repeated calls for one source item. Review the request references and the retry history without logging private message content.

If the pilot reaches its review threshold, follow the approved decision path. The owner may reduce the intake rate, route work to staff or approve a revised budget. Record the decision and its effective time. Confirm that pending source items remain accounted for.

## Keep a reproducible estimate

A calculation sheet can use separate columns for workload group, operation count, calls per operation, input tokens, output tokens and applicable rates. Multiply each token quantity by its rate after converting to the rate's unit. Multiply the per-operation estimate by the operation count.

Check the units in every formula. A rate per million tokens requires division by one million. A document service priced per page needs a page count. A storage charge may depend on the amount retained over time. Record each calculation separately before summing the budget.

Test the sheet with a small example whose result can be calculated by hand. Change one input at a time and verify the expected effect. Have a second reviewer check the assumptions against the source usage and dated rate information.

When a model is retired or the application moves to another model, preserve the old estimate. Create a new version with the new model identifier and evaluation results. Compare the same workload and quality criteria before recommending the replacement to the budget owner.

## Review cost per accepted result

A workflow can produce a technically valid response that a reviewer rejects. Record the number of accepted results alongside total billed usage. If 100 source items incur ten dollars of model charges and 80 are accepted, the model charge per accepted result is 0.125 dollars when all charges are included.

Identify the work needed to resolve the remaining 20 items. Some may require manual correction and others may be abandoned under the approved process. Include the relevant labor cost when calculating the total cost per resolved item. Record which outcomes count as resolved.

Review the result by workload group. Long documents may require more review and more tokens. A single average can hide the cost of a particular document type. Use the breakdown to decide where an improvement in source quality or workflow design would have the greatest effect.

## Close the billing review

Record the period, invoice reference, estimate version and reconciled amount. List any unresolved variance with an owner and a date for follow-up. Keep the supporting usage exports in the controlled location.

Update the next forecast with measured quantities where they remain representative. Document the reason for changing an assumption. Preserve the prior forecast so the team can evaluate how accurately it predicted actual spending.

## Account for cached input

A provider may offer a lower rate for input served from a cache. Use the usage fields documented for the selected model to distinguish cached and ordinary input. Check whether cache writes have a separate charge under the applicable configuration. Do not apply a discount to every repeated prompt without evidence of a cache hit.

Suppose a fictional request contains 2,000 input tokens, of which 1,000 are billed at a cached rate. Calculate the ordinary and cached portions separately using the dated rate card. Check that the portions sum to the reported input count. Add output and any applicable write charges under the provider's billing rules.

A change in prompt ordering can affect cache behavior. Measure usage after an approved change and verify that the model still produces acceptable results. Include cache retention and data handling requirements in the review. Record the observed hit behavior and the period measured.

## Record assumptions for seasonal demand

A retailer may receive more messages during a holiday promotion. Separate the number of incoming messages from the fraction requiring a long response. Use historical counts or a documented business forecast for each assumption. Record the owner and date of the forecast.

Calculate a range using the plausible low and high workloads. Show which assumption contributes most to the difference. If no representative sample exists for a new document type, mark its estimate as unverified and plan a controlled measurement before committing to a budget.

Keep a record of the scope of the estimate. A project budget can include several applications, while a workflow estimate may cover only one. Reconcile shared charges using an approved allocation rule and disclose the rule in the report.

## Review the first invoice

Compare actual billed usage with the application's recorded usage for the same dates. Check whether late adjustments appear on a later invoice. Record the provider's billing reference and any support case opened for an unresolved discrepancy.

Have the budget owner review the updated forecast and the operational limit. Preserve the original estimate and the explanation for changes. The next reviewer can then distinguish a price change from a change in workload or application behavior.

## See also

## References

- OpenAI. (n.d.). [API pricing](https://developers.openai.com/api/docs/pricing). OpenAI API documentation.
- OpenAI. (n.d.). [Production best practices](https://developers.openai.com/api/docs/guides/production-best-practices). OpenAI API documentation.
- OpenAI. (n.d.). [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching). OpenAI API documentation.