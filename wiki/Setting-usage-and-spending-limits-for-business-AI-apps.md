# Setting usage and spending limits for business AI applications

An AI service connected to a customer-support form can be useful until one account sends thousands of unusually large requests. Even when every request is technically valid, a business may face unexpected usage charges, poor response times or an unavailable service. Access control and spending controls therefore need to be designed together.

The risk is not unique to artificial intelligence. OWASP's API Security Top 10 includes unrestricted resource consumption because an API request can consume compute time, bandwidth, storage or paid third-party services (OWASP Foundation, 2023). AI systems can make the consequences harder to predict because different requests use different amounts of processing and generate outputs of different lengths.

| Quick facts | Details |
|---|---|
| Category | AI Tools and Security |
| Audience | Owners, managers, and people buying AI integrations |
| Difficulty | Beginner planning with vendor assistance |
| Tools | Provider usage dashboard, billing controls, access logs |
| Last reviewed | 2026-12-20 |

## Draw the boundary around one business process

Start with the task, not the provider's settings. A salon might use an AI assistant to answer questions about opening hours, appointment preparation and cancellation policies. List the approved information sources, the people who may use the service, and the actions it must never perform. A customer-facing answer tool should not have credentials to issue refunds or read the entire client database merely because those capabilities exist elsewhere in the business.

Record whether requests originate from employees, paying customers or anonymous website visitors. Those groups need different limits. An employee may reasonably submit a longer approved document for summarization, while an anonymous question form needs a tighter size and request rate.

Ask the developer or provider to identify which services incur charges. The visible AI model may not be the only cost: document retrieval, search, audio transcription and sending automated messages can generate additional usage. Include retries and automatic follow-up calls in the estimate instead of counting only the first prompt.

## Set three independent limits

A **request-rate limit** caps how often a user or application can make a call over a defined period. A **per-request size limit** constrains input, output or processing duration. A **budget limit** addresses spending over a day or month. A system with only a rate limit may still accept extremely expensive requests; one with only a budget alert may overspend before anyone reads the notification.

Use account-level limits to protect the entire organization, then narrower limits for the individual workflow. If the provider offers only alerts rather than hard spending stops, identify who will disable the integration when an alert arrives. Do not promise that a notification automatically blocks additional charges unless the service documentation says so.

Set conservative initial numbers from a small approved trial, not from vendor marketing estimates. Record the currency, pricing date, units, expected requests and typical input/output size. Run three scenarios: ordinary use, unexpectedly busy days and repeated retries after an outage. The results are planning estimates, not measured future bills.

![Original visual showing distinct request, size and spending boundaries](media/business-ai-usage-guardrails.svg)

*Figure 1. Different limits protect against different ways a business AI workflow can consume resources. AIWiki original diagram, CC BY 4.0.*

## Understand how a legitimate request becomes expensive

Imagine a fictional online retailer allowing a support chatbot to search its entire product archive for every customer question. A routine request about store hours should need little context, but a broad search may retrieve dozens of documents before each answer. If the system retries whenever the user refreshes the page, the same work can be paid for repeatedly.

The owner should ask for a usage record separating customer requests from underlying model calls. A single customer question might trigger retrieval, reasoning, formatting and quality checks. Without that distinction, the business may blame high traffic when the actual problem is an application loop.

Put a visible upper bound on automatic retries and prevent repeated payment-bearing actions from a single customer interaction. Where supported, use stable request identifiers so the application can recognize a retry. Keep expensive operations outside public endpoints that need no authentication unless the provider has explicit abuse controls.

## Review credentials and authorization

Treat an API key as a credential. It should not be embedded in public website code, sent to a customer, printed in an AI prompt or stored inside a shared spreadsheet. Ask the technical provider to keep secrets on the server side, limit their scope, rotate them when exposed and revoke access for retired integrations.

Different business workflows should use separate credentials or projects where the service supports them. That makes usage easier to attribute and prevents one compromised component from consuming every service allowance. It also allows a single integration to be disabled without interrupting unrelated work.

Authorization must be enforced by the application, not by instructions telling a chatbot to avoid certain requests. A model can produce a convincing answer about company policy without having permission to view the underlying records. Require normal application permissions before retrieval or side effects.

![Original illustration of request identity, metering, and human escalation](media/business-ai-usage-review.svg)

*Figure 2. Track which business process initiated usage and who responds to anomalies. AIWiki original explanatory diagram, CC BY 4.0.*

## Ask for useful monitoring, not just a bill total

A weekly report should separate requests by application, user group and day. Include failed calls, retries, processing time, input/output usage units and estimated charges. Investigate an unexpected increase before deciding to raise limits. A low-value automated process may need to be paused or redesigned rather than given a larger allowance.

Use thresholds that trigger understandable actions. At one threshold, the owner might receive a warning; at another, the application may switch to a simpler approved response or temporarily stop paid calls. Tell staff and customers how the service behaves when limits are reached. A message that openly explains a temporary fallback is preferable to silently inventing an answer.

Test the threshold with a nonproduction project and fictional data. Do not deliberately exhaust the organization's real budget. Ask the provider to demonstrate that an unauthorized client cannot change the budget, impersonate a different account or bypass limits by sending many simultaneous requests.

## Use AI only for analysis of sanitized usage records

An approved assistant can categorize incidents, compare weekly counts or draft questions for the technical provider. Remove credentials, customer messages and personal identifiers before sharing records. Ask it to show the arithmetic used for projected spending and to state which cost assumptions came from verified provider pricing.

If the assistant flags a suspicious spike, confirm it in the original usage dashboard. A spike can reflect a successful promotion, a broken retry loop, a configuration error or deliberate abuse. Those explanations demand different responses. Keep observed facts separate from hypotheses until logs support a diagnosis.

Review the limits whenever the workflow changes models, adds audio or image processing, expands customer access or changes vendors. Prices and included allowances can change. A written record of why the current limits exist helps the next operator adjust them without removing controls.

## See also

- [Estimating the cost of an AI API workflow](Estimating-the-cost-of-an-AI-API-workflow.md)
- [Designing human approval gates for routine AI workflows](Approval-gates-for-AI-workflows.md)

## References

OWASP Foundation. (2023). *[API4: Unrestricted resource consumption](https://api-security.owasp.org/editions/2023/en/0xa4-unrestricted-resource-consumption/)*.

OWASP Foundation. (2023). *[OWASP API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/)*.
