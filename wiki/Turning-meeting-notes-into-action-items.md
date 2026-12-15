# Turning meeting notes into an accountable action register

| Quick facts | Details |
|---|---|
| Category | Administration |
| Audience | Small business owners and staff |
| Difficulty | Beginner |
| Tools | Approved conversational AI; ordinary business applications |
| Cost | Depends on existing service and plan; no paid feature required by the method |
| Last reviewed | 2026-12-15 |

Meeting notes are useful when they establish what was decided, who is responsible and when a task is due. A summary that is fluent but changes a proposed action into an assigned action can cause confusion. The meeting record should remain the authority for decisions until participants confirm any uncertain details.

The NIST generative AI profile discusses risks associated with incorrect output and human reliance on AI systems (Autio et al., 2024). In meeting administration, these risks can be reduced by requiring the generated register to point back to its source notes.

## Prepare the source

Confirm that the meeting notes were collected and may be shared with the chosen AI service. Remove unrelated discussions and sensitive details unless disclosure is specifically approved. Preserve the original notes in the business's approved storage system and make a separate working copy.

Use consistent speaker or role labels and include the meeting date. If the notes contain conflicting statements, retain both statements until the meeting owner resolves them.

## Extract a register

Open an approved assistant, start a new conversation and supply the working copy with these instructions:

~~~text
Extract decisions and action items from the supplied meeting notes.
Return columns for item, status, owner, due date, and supporting note.
Use the status Confirmed, Proposed, or Unresolved.
Do not assign an owner or deadline unless the notes establish it.
List conflicting statements and missing details separately.
~~~

Transfer the result to the team's approved task register. Verify each row against the supporting note; correct the owner, due date and status as necessary. Ask participants to confirm unresolved assignments rather than allowing the assistant to resolve them.

## Worked example

| Source note | Correct register entry |
|---|---|
| “Mia will request quotes by Friday.” | Confirmed; Mia; Friday |
| “Perhaps replace the printer next month.” | Proposed; owner unknown; deadline unknown |
| “We need to agree who handles returns.” | Unresolved; owner unknown; deadline unknown |

If the meeting date is absent, even “Friday” may need clarification before conversion into a calendar date. Once the register is verified, distribute it through the team's existing system and keep revisions attributable. Do not create calendar events or assign tasks automatically during this initial workflow.

## Related articles

- [Writing a reusable task prompt](Writing-a-reusable-task-prompt.md)
- [Deciding what information to share](Deciding-what-business-data-to-share-with-AI.md)

## References

Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1
