# Classifying AI errors and incidents in a small business

An AI assistant drafts an invoice with the wrong total. Another assistant sends a customer response containing information from the wrong account. A third receives a suspicious message telling it to disclose private files, but the connected system denies the request. These events are not equivalent. A business that calls all three a “major AI breach” will struggle to decide what to fix first.

A simple classification system helps staff distinguish ordinary quality errors, potentially unsafe behavior, attempted misuse, confirmed unauthorized action and actual harm. The label should describe the evidence, not the team's anxiety or a chatbot's explanation.

NIST publishes terminology for adversarial machine-learning attacks and mitigations, while the OECD provides a methodology for reporting AI incidents and hazards (NIST, 2025; OECD, n.d.). A small organization need not adopt every technical category to benefit from the underlying discipline: record what happened, what is known and what remains unverified.

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Business owners, team managers and support leads |
| Difficulty | Beginner to intermediate |
| Tools | Incident register, existing business logs, approved AI assistant |
| Prerequisites | Named incident owner and access to original evidence |
| Last reviewed | December 18, 2026 |

## Use different labels for different evidence

Start with five practical labels. A **quality error** is an incorrect output that does not establish unauthorized system activity. A **hazard** is a plausible condition that could cause harm. An **attempt** is an observed effort to redirect or misuse a system. A **confirmed unauthorized action** is an action that actually exceeded authority. An **impact** is a documented consequence, such as data exposure, an incorrect payment or interruption of service.

The same case may pass through several stages as evidence arrives. An employee noticing a strange draft does not prove that data was sent. A suspicious instruction in a supplier email establishes an attempt to influence the assistant; it does not prove the attempted action succeeded.

| Label | Example | Evidence required |
|---|---|---|
| Quality error | Incorrect draft total | Source invoice and draft |
| Hazard | Bot can access unrelated files | Permission review |
| Attempt | Hidden instruction in received text | Original message |
| Unauthorized action | Tool edits forbidden record | Service audit trail |
| Confirmed impact | Customer data delivered externally | Delivery and access records |

All examples are fictional. The purpose is to distinguish evidence thresholds rather than predict how severe any real incident would be.

## Capture the original material

When something unusual occurs, preserve the initial task, relevant source document, tool request and observed response. Record the application's version, employee identity, approximate time and affected business process. Protect sensitive records during collection.

Do not replace raw evidence with the assistant's summary. A model may explain an action inaccurately or omit a failed tool call. The authoritative records come from the business application, message platform, audit logs and verified staff observations.

Where logs are unavailable, state the limitation. “The customer complained about a wrong message” can be a verified report of a complaint without proving that the assistant leaked an entire customer database.

![Evidence ladder separating a possible problem, attempted misuse, confirmed action and impact.](assets/business-ai-incident-evidence.svg)

*Figure 1. Stronger outcome claims require stronger evidence. Original AIWiki diagram, CC BY 4.0.*

## Distinguish mistakes from attacks

An AI summary that misreads a spreadsheet may be a routine quality failure. An attacker-controlled document that tells the assistant to ignore its instructions is an attempted prompt injection. If that attempt leads to an unauthorized tool call, the case also involves an access-control failure. If the call was denied, record the denial.

A case may involve more than one cause. A broad service-account permission can increase exposure even when the immediate trigger is an ordinary misunderstanding rather than a malicious message.

MITRE ATLAS catalogues adversarial techniques involving AI systems; it is useful for describing possible mechanisms (MITRE, n.d.). Matching an observed behavior to a technique does not prove the identity of an attacker, the scope of compromise or the resulting damage. Keep classification separate from attribution.

## Decide what needs immediate containment

Use the actual business consequence to select a response. A visibly incorrect draft that was never sent may need correction and workflow review. An assistant that unexpectedly sent confidential customer data requires more urgent containment, evidence preservation and appropriate notification assessment.

Create a short decision procedure: Did the system act? Was the action authorized? Did it touch sensitive data, money, identity, customer communications or production infrastructure? Is the behavior still occurring? These questions help determine whether an integration should be paused while the responsible staff investigate.

Do not wait for an elegant severity score before stopping an ongoing unauthorized operation. Equally, do not destroy the evidence by deleting records indiscriminately. Preserve enough information to understand what actually happened while protecting private data.

![Triage path from observed behavior to containment, investigation and correction.](assets/business-ai-incident-triage.svg)

*Figure 2. Response depends on observed side effects and continuing risk. Original AIWiki diagram, CC BY 4.0.*

## Use a factual incident worksheet

A useful worksheet identifies a unique case ID, detection timestamp, reporter, affected workflow, original request, evidence locations, preliminary classification, verified impact, unresolved questions and responsible owner.

Record the difference between a report and a conclusion. A staff member's statement that “the bot sent the wrong invoice” should lead to a check of the actual delivery record, recipient and document. If no send occurred, the final description should reflect that finding.

Assign updates as evidence changes. An initial “suspected exposure” may become “blocked attempted export” if logs prove the access control denied the request. A later discovery may establish actual exposure. Keep a dated history of revisions instead of silently rewriting earlier findings.

## Test the controls after correction

Suppose an assistant selected the wrong customer record because the search integration lacked effective account filtering. A proposed fix is to restrict retrieval to the current authorized customer. Validate that rule using fictional records from two separate accounts.

Check both allowed and denied searches. A successful answer about the permitted customer is not enough; the integration must also reject or exclude the other account's records. Record the system's authorization result independently of the model's wording.

If the issue involved inaccurate arithmetic, use known totals and source worksheets. If it involved unauthorized sending, test recipient checks with a dummy address or the platform's supported test mode.

A test result supports a claim about the tested workflow and configuration, not a guarantee that every future AI output will be correct.

## Prevent duplicate reporting

Two employees may report the same erroneous customer reply. Before creating a second case, compare the event's time, affected record, original message ID and system action. Link related reports to one incident while retaining each reporter's observations.

Keep distinct incidents separate when the underlying affected account or action differs. This avoids inflated event counts while still making repeated failures visible.

Review cases periodically to identify recurring sources: outdated policies, broad permissions, missing employee review, weak source verification or confusing prompts. Count confirmed outcomes separately from open suspicions.

![Workflow for recording a case, classifying evidence, checking duplicates and closing after retest.](assets/business-ai-incident-register.svg)

*Figure 3. Preserve the evidence and revision history behind each final label. Original AIWiki diagram, CC BY 4.0.*

The aim is a record that another employee can audit: what was observed, which authority was involved, what impact is confirmed and which corrective action has been tested. Good incident labels protect the business from both exaggerated claims and overlooked failures.

## See also

- [Protecting AI customer service from hidden instructions](Protecting-AI-customer-service-from-hidden-instructions.md)
- [Limiting AI access to business systems](Limiting-AI-access-to-business-systems.md)
- [Keeping AI project summaries accurate](Keeping-AI-project-summaries-accurate.md)

## References

MITRE. (n.d.). [*MITRE ATLAS*](https://atlas.mitre.org/).

National Institute of Standards and Technology. (2025). [*Adversarial machine learning: A taxonomy and terminology of attacks and mitigations*](https://doi.org/10.6028/NIST.AI.100-2e2025) (NIST AI 100-2 E2025).

Organisation for Economic Co-operation and Development. (n.d.). [*Overview and methodology of the AI incidents and hazards monitor*](https://oecd.ai/en/incidents-methodology). OECD.AI.
