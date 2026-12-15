# Estimating token usage for an AI workflow

A small publisher wants to summarize incoming documents with an AI API. The owner knows how many documents arrive each week but does not know how many tokens each request uses. A budget based only on document count can miss long inputs, repeated attempts and output length. This article shows how to measure representative requests, estimate usage and reconcile the estimate with the provider's records.

## Identify the workflow

Describe what enters the request and what the system returns. A summarization request may contain instructions, source text and examples. An application may also include conversation history, retrieved passages or tool definitions. Record which parts are sent on each call. A short visible question can accompany a much larger request.

Identify the model and service configuration. Tokenization and billing rules can differ between models. Record the model identifier, provider, date and applicable pricing page. If the service exposes a moving model alias, record the resolved version when available. Mark unavailable details as unknown.

List the operations that may repeat. A document can be split into several sections, each summarized separately, followed by a final consolidation request. A failed call may be retried under the application's approved policy. Count these calls when estimating usage. Ask the service owner which errors can trigger another attempt.

Choose a representative sample of approved documents. Include short, typical and long examples, along with documents containing tables or specialized terminology. Use sanitized or fictional material when the real documents cannot be shared with the provider. Record the selection method so the sample is not mistaken for a complete production history.

## Understand the units

A token is a unit used by a model to process input or output. It can represent part of a word, a whole word or another sequence of characters. Google gives a rough English text approximation in its Gemini documentation and provides a token counting method. The approximation is useful for orientation. Use the provider's supported counting or usage mechanism for a specific request.

Different languages, punctuation and code can produce different token counts for text of similar length. Images, audio and other inputs can have additional counting rules. Consult the documentation for the selected model and input type. Avoid treating a word count as an exact token count.

Separate input and output usage. Providers may charge different rates for them. Some services also report cached content, reasoning or tool-related usage separately. Record the fields the provider returns and check its definitions before adding them. A total field may already include several components.

A count made before generation describes the input under the counting method used. It cannot establish the exact length of a future response. Estimate output from observed examples and record an upper bound used by the application. If the provider counts additional categories during generation, inspect actual usage after the request.

## Measure a sample

For each sample document, record its identifier, input size, expected task and source classification. Prepare the exact request the application would send, including the system instructions and any retrieved context. Use the provider's documented counting method where available. Record the method and date alongside the result.

Run approved test requests within the authorized budget. Capture the usage fields returned by the service and the number of attempts. Do not log confidential prompt contents merely to measure cost. Use a request identifier that can be reconciled to the approved operational records.

Google documents a count_tokens operation for estimating input size before generation and usage information on responses. Check the current SDK and model documentation for supported fields. If using another provider, follow that provider's definitions. A count from one model may not match the count used by another.

Compare the predicted input with the returned usage. Investigate material differences by inspecting the request composition and the provider's definitions. The application may have added context after the estimate was made. Record whether the measurement includes all request components.

For output, record the requested maximum and the actual reported count. A maximum is a limit under the service's rules, not a prediction that every response will reach it. Inspect unusually short answers for incomplete work. A low token count is useful only when the response meets the task requirements.

## Calculate an illustrative estimate

Suppose a test request uses 4,000 input tokens and 800 output tokens. For a fictional pricing example, assume the input rate is one dollar per million tokens and the output rate is four dollars per million. The input component is 0.004 dollars and the output component is 0.0032 dollars. The combined estimate is 0.0072 dollars for that request. These rates are examples, not a quote from a provider.

If the application makes 1,000 equivalent requests, the illustrative token cost is 7.20 dollars. Add any separately billed services and applicable charges according to the provider's current terms. Check whether the chosen model has different rates for cached inputs, long contexts or other usage categories.

For a multi-stage workflow, calculate each stage separately. A document split into four requests and a final consolidation request uses five calls before any retry. Record the input and output of each stage. The final call may include the four intermediate summaries, so its input cannot be estimated from the original document count alone.

Keep the arithmetic in a worksheet. Use separate columns for quantity, rate unit and rate. Convert the provider's quoted unit before multiplying. A rate per million tokens applied as though it were per thousand creates a thousandfold error. Ask a second reviewer to reproduce one calculation from the source pricing page.

## Estimate a range

A single average can conceal expensive documents. Group the sample by meaningful size or task type. Record the number of examples and the observed input and output ranges. Estimate the expected mix of incoming work from business records. Mark assumptions that have no supporting history.

For example, the business may expect eighty short documents and twenty long documents in a typical week. Multiply each group's estimated requests by its measured usage and sum the results. Create a second scenario with more long documents. The difference shows how sensitive the estimate is to the mix.

Include retries as a separate assumption. If ten of the hundred requests are expected to require one additional call, estimate the usage for those calls using the relevant failure and retry behavior. A timeout may leave uncertainty about whether the provider processed the original request. Reconcile against the provider's usage records where possible.

Record excluded costs. Staff review time, storage and other service charges can matter to the overall decision even when the token charge is small. Ask the owner to distinguish a token usage estimate from a complete workflow budget. Keep the date and source for every rate used.

## Set an operational review

Agree on an approved budget and who monitors it. Define which usage measure triggers a warning and what action the owner should take. A budget alert may not stop requests automatically. Check the provider's documented controls and test any application limits in an approved environment.

Record the maximum permitted input and output settings for each task. If a document exceeds the input limit, use the approved splitting or review process. Do not silently truncate a policy document that contains a condition needed for the answer. Record which parts were included and how the final response is checked.

Limit retry attempts and record why they occurred. A recurring failure can produce repeated usage without useful output. Ask the service owner to review failure patterns before increasing limits. Verify that a completed request is not accidentally submitted again when a local status update fails.

## Reconcile actual usage

At the end of the reporting period, obtain usage and billing records from the approved provider account. Match the period, project and model with the application's records. Check the time zone used by each report. Requests near a period boundary may appear in different reporting windows.

Compare totals by usage category. If the provider reports cached input separately, apply the documented billing treatment. Do not multiply a total by the ordinary input rate when the categories have different prices. Record charges that cannot be attributed to a specific application request and ask the account owner to investigate.

Investigate missing application records and unexpected provider usage. A shared project can contain calls from another workflow. Ask the project owner to identify the authorized applications using it. Keep the reconciliation evidence in the approved finance or operations location.

When actual usage exceeds the estimate, examine the mix of documents, output lengths and retries. Compare like tasks across periods. A larger source collection may explain increased input even when the number of requests is unchanged. Record the verified explanation and revise the forecast assumptions with the owner.

## Review with an assistant carefully

An approved assistant can help format a usage worksheet or explain a calculation. Provide sanitized aggregate values and the rate definitions. Ask it to show the arithmetic and identify missing assumptions. Do not include API keys, customer documents or account identifiers in a general drafting request.

Verify the calculations independently in the worksheet. Ask the assistant to distinguish measured values from forecasts. If it supplies a current price without a verified source, replace it with the rate confirmed by the account owner. Keep the source date with the calculation.

## Hand over the estimate

Save the sample definitions, model identifier, usage records and pricing assumptions together. Record who reviewed the calculation and which costs were excluded. Include a low and high scenario when document sizes or request volumes are uncertain. A reviewer should be able to reproduce the estimate without access to private source documents.

Set a date to compare the estimate with actual usage after the workflow starts. Repeat the measurement after a model, prompt or retrieval change. A longer instruction or a new context source can alter input usage substantially. Record the change and preserve the prior estimate so the owner can understand the difference.

## Construct a usage ledger

Create one row per request attempt. Include a workflow identifier, task identifier, model, timestamp, status and usage categories returned by the service. Record which fields are estimates and which are measured. Include the source of the rate used for the calculation. Restrict access to the ledger according to the business's operational data policy.

A request that times out can be difficult to classify. The application may not know whether the provider completed the operation. Record the outcome as unknown until the account records or supported request status can resolve it. If a retry is authorized, give it a new attempt identifier linked to the same task. Avoid overwriting the first attempt.

For a spreadsheet, keep a separate rate table with model, usage category, effective date, currency and price unit. Match each usage row to the applicable rate. If there is no matching rate, flag the row for review. Do not apply the latest rate to all historical requests without checking when the provider changed the price.

Calculate each category's estimated charge by dividing the token count by the number of tokens in the quoted price unit and multiplying by the rate. Sum the applicable categories after checking the provider's definitions. For example, if cached tokens are included in an input total, subtract or otherwise account for the included amount according to the billing rules. Avoid counting the same tokens twice.

## Estimate a document processing week

Suppose a fictional workflow processes fifty short documents and ten long documents. A short document uses an average of 2,000 input tokens and 400 output tokens in the measured sample. A long document uses 12,000 input and 1,200 output tokens. The planned first attempts therefore total 220,000 input tokens and 32,000 output tokens.

Using the illustrative rates above, the input estimate is 0.22 dollars and the output estimate is 0.128 dollars. The combined estimate is 0.348 dollars before other charges. Keep enough precision in the worksheet to avoid rounding each request to zero. Round the displayed total according to the finance team's convention.

Now assume five short requests require one additional attempt with the same usage. Add 10,000 input tokens and 2,000 output tokens. At the same illustrative rates, the additional estimate is 0.018 dollars. Record the assumption that each retry uses the same amount. A retry that sends a longer conversation history may use more input tokens.

A long document might need several calls because of the model's context limit or the application's chosen process. Measure the actual chunks and the consolidation request. Include overlap when the application repeats text between chunks. If the final summary must cover all sections, verify that the splitting process preserves required context.

## Check the output bound

An output limit can reduce unexpected usage, but it can also produce an incomplete answer. Test the configured limit with representative documents. Inspect whether the final response ends normally and includes every required section. Record the provider's reported completion status where available.

For a structured response, check whether the output parses and contains the required fields. A truncated record may trigger another request, offsetting the anticipated saving. Ask the workflow owner to define the approved recovery procedure. Test a document near the expected upper size and record both usage and review outcome.

When comparing prompt versions, keep the source sample constant. A shorter prompt may require more follow-up requests if it omits an important instruction. Count the complete sequence needed to produce an approved result. Record staff review time separately so the owner can compare operational effort as well as token usage.

## Monitor changes in the workload

Keep a dated estimate of weekly document volume and the mix of tasks. Compare it with actual completed tasks and attempts. An increase in requests can come from more incoming work, additional processing stages or retries. Use the ledger to distinguish those explanations before changing the forecast.

If the model changes, repeat the sample measurement. The same text can be tokenized differently and the response may have a different length. Record the model configuration and the effective pricing information. Keep earlier estimates so the team can explain the difference between periods.

If a workflow retrieves more context after a search configuration change, measure the new request size. Review whether the added passages improve approved outcomes. Record the comparison and ask the owner to decide whether the additional usage is justified. Any configuration change should follow the application's normal release process.

## Investigate an unexpected bill

Start with the provider's project and time range. Check whether several applications share the same project. Compare request counts and usage categories with the application's ledger. Ask the account owner to investigate unexplained activity using the provider's authorized tools.

Check for differences between a service's usage dashboard and its invoice. Reporting periods, credits and billing categories may differ. Record the source of each amount and refer unresolved discrepancies to the account owner. Avoid changing the ledger to force a match. Preserve the original records and document adjustments separately.

When a usage spike follows a deployment, compare the deployed prompt and configuration versions with the prior version. Examine whether retries, retrieved context or output limits changed. Test a representative request in the approved environment. Record the evidence before attributing the increase to a particular change.

## Review the estimate with the owner

Prepare a brief showing the reporting period, expected task volume and measured sample size. Include the rates and date checked. Identify the assumptions that have the largest effect on the estimate. A reviewer should be able to recalculate the totals from the worksheet.

Ask the owner to approve the usage limits and escalation route. Record who can pause the application if usage exceeds the approved amount. Verify the monitoring path with a controlled test where the platform permits it. A notification that nobody receives is an ineffective operational control.

Keep sensitive data out of the summary. The owner generally needs aggregate usage and cost information, while an authorized investigator may need restricted request references. Record the location of supporting evidence and the access process. Review the estimate after the first complete operating period.

## Distinguish budget from capacity

A monthly budget and a request rate limit answer different questions. A workflow can remain within its budget while sending too many requests in a short interval. Ask the service owner to check the provider's documented quotas for the selected project and model. Record the applicable limits and how the application handles a rejected request.

Suppose a publisher receives a large folder on Monday. Processing every document immediately may exceed an approved rate even though the week's estimated cost is small. A queue can spread work over time. Record the target completion time and the maximum permitted concurrency. Test the queue with approved sample requests and verify that failed requests remain visible to an operator.

For planning, estimate the time required at the permitted rate and include expected review time. If the deadline cannot be met, ask the owner to decide whether to prioritize a subset or change the approved capacity. Record the decision before changing limits. Do not assume that a budget alert provides a capacity reservation.

## Review the measurement method

Check whether the provider's usage fields include all modalities in the request. A scanned page may be sent as an image rather than extracted text. Compare the relevant usage categories using the documented definitions. Record any conversion or preprocessing step because it can change the request size.

If the application caches repeated instructions, verify the provider's conditions for a cache hit. Estimate cached and uncached scenarios separately when the hit rate is unknown. Check storage charges where applicable. Replace assumptions with measured values after the workflow has run for a representative period.

Keep the measurement procedure with the worksheet. A colleague should be able to select a sample, identify its request components and reproduce the cost calculation using the dated rate table. Record any part of the calculation that depends on an unavailable provider field.

## Check a rate change

If a provider changes a rate during the reporting period, split the usage at the effective date where the billing rules require it. Record the old and new rates with their source dates. Recalculate a sample on each side of the boundary. Ask the account owner to resolve any usage for which the applicable rate is unclear. Keep the original estimate and explain the adjustment in the reconciliation record.

Record the reviewer and the approval date beside the updated calculation.

## See also

- [Building a weekly cash flow forecast for an AI-assisted business](Building-a-weekly-cash-flow-forecast-for-an-AI-assisted-business.md)

## References

- Google. (n.d.). [Understand and count tokens](https://ai.google.dev/gemini-api/docs/tokens). Gemini API documentation.
- Google. (n.d.). [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing). Gemini API documentation.
