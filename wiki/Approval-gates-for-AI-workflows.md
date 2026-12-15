# Designing human approval gates for routine AI workflows

| Quick facts | Details |
|---|---|
| Category | Automation |
| Audience | Small business owners and staff |
| Difficulty | Beginner |
| Tools | Approved conversational AI; ordinary business applications |
| Cost | Depends on existing service and plan; no paid feature required by the method |
| Last reviewed | 2026-12-15 |

An approval gate is a control that stops a workflow until an authorized person approves a specific action. For an AI-assisted business process, the gate should be enforced by the surrounding application or operating procedure. A sentence in a prompt asking the assistant to seek permission is not equivalent to a permission control.

The NIST generative AI risk profile provides guidance for managing the risks of AI use, while the FTC recommends limiting access to business information and systems (Autio et al., 2024; Federal Trade Commission, n.d.). A small business can start with manual approval before connecting tools capable of changing records or contacting customers.

## Define the boundary

| Workflow stage | Permitted action |
|---|---|
| Intake | Read approved source data |
| Draft | Generate proposed output |
| Review | Display actual proposed action and evidence |
| Approval | Authorized person accepts or rejects |
| Execution | Approved system performs that specific action |
| Logging | Record result and reconcile errors |

The person who approves must be able to see the actual recipient, amount, destination or change. If the proposed action changes after approval, require a new approval.

## Set up a manual gate first

1. List the systems, information and actions involved. Identify which actions have external effects, such as sending messages, posting content or updating customer records.
2. Use an approved AI account without unnecessary write permissions. Keep access to payment systems and administrative accounts separate.
3. Create a draft-only workflow. Store the proposed result in an approved location, with enough source information for a reviewer to check it.
4. Define approval criteria and an authorized reviewer. Require a clear decision tied to the particular draft.
5. Have the reviewer perform the final action through the established business application.
6. Record what was done and verify the result. If the outcome is uncertain, check the destination before attempting the action again.

## Test exceptional cases

A hypothetical shop drafts stock notifications using approved product data. Test a missing stock quantity, an incorrect recipient and a request to apply an unauthorized discount. The workflow should stop each unsafe action rather than inventing information or sending a message that the owner has not approved.

After repeated successful manual tests, consider automating low-risk intermediate steps. Do not enable external actions until the available platform actually enforces the required permissions and approval conditions.

## Related articles

- [Choosing a first AI project](Choose-your-first-AI-business-pilot.md)
- [Deciding what information to share](Deciding-what-business-data-to-share-with-AI.md)

## References

Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1

Federal Trade Commission. (n.d.). *Cybersecurity for small business*. https://www.ftc.gov/business-guidance/small-businesses/cybersecurity
