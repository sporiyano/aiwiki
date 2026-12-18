# Keeping long AI project summaries accurate

A business owner spends several sessions working with an AI assistant on a new online store. They decide which products to feature, settle on a refund policy and assign an employee to check supplier information. A week later the conversation has become so long that the assistant no longer has all its earlier details available. It produces a summary, but incorrectly says the refund policy was approved.

That is a practical risk of **context compaction**: shortening a long conversation or work history so the assistant can continue. A condensed summary can save time, but it is not the original record. If it drops a qualification or turns a suggestion into a decision, the next session may follow the wrong instructions.

The remedy is an explicit handover record with sources, decision states and unfinished tasks. A small business can manage this with a shared document and an AI assistant it already uses. No programming is required.

| Quick facts | Details |
|---|---|
| Category | Administration |
| Audience | Owners, project leads, office managers |
| Difficulty | Beginner |
| Tools | AI assistant, approved shared document, task register |
| Prerequisites | Accessible source decisions and a responsible reviewer |
| Last reviewed | December 18, 2026 |

## Separate decisions from discussion

A typical planning chat contains suggestions, rejected options, temporary assumptions and binding decisions. A summary that mixes these together becomes unreliable. Record each material item as **approved**, **proposed**, **rejected**, or **unknown**.

For example, “offer free shipping above $60” might be a suggestion that has not been priced. “Use the existing return form until legal review finishes” could be an approved interim decision. The handover needs to retain those different states.

Create a decision register with an identifier, statement, status, approver, date and reference to the original source. An ordinary spreadsheet works. The source can be a meeting note, contract, approved email or versioned document. Avoid treating an AI-generated sentence as proof that an owner approved something.

| Decision ID | Summary | Status | Evidence needed |
|---|---|---|---|
| WEB-01 | Add a customer FAQ page | Approved | Owner's signed-off task |
| WEB-02 | Free shipping threshold | Proposed | Margin review |
| WEB-03 | Automatic refunds | Rejected | Support policy |
| WEB-04 | Launch date | Unknown | Updated project plan |

These examples are fictional. Substitute verified project facts before using the table in real work.

## Create a handover format

An effective handover is shorter than the conversation but still contains enough context to continue safely. Include the project's objective, current scope, source documents, approved decisions, unresolved questions, task owners, deadlines and the last verified action.

Do not bury a missing decision in pleasant narrative prose. Mark it explicitly as **unresolved** and identify who can resolve it. Preserve links to the original files inside the working document when business policy allows, even if a public publication log does not contain such links.

Anthropic's guidance on context engineering treats compact summaries as an approach to maintaining continuity when context becomes long, while emphasizing the need to preserve important working information (Rajasekaran et al., 2025). The underlying idea is useful even when a business is using a manual copy-and-paste workflow instead of a developer API.

![Project handover diagram separating approved decisions, tasks, evidence and unknowns.](assets/business-ai-handover-record.svg)

*Figure 1. A summary should distinguish evidence from unresolved work. Original AIWiki diagram, CC BY 4.0.*

## Ask AI for a draft handover

Give the assistant a limited, authorized excerpt of the project history and the approved decision register. Do not send customer records, passwords, payment details or unrelated internal documents merely to make the summary more comprehensive.

Use this prompt:

> Prepare a handover from the supplied fictional project notes. Separate approved decisions, proposals, rejected options, open questions, next actions and evidence references. Do not invent approvals or dates. If the notes conflict, list both claims and request human review. Identify the last action confirmed by an external record. Keep the summary short enough for the next employee to check.

Review every material statement against the actual records. A summary can look consistent even when the model silently omitted an exception. For decisions affecting payments, customer commitments, legal terms or security controls, check the original approval instead of relying on the condensed text.

## Make omissions visible

Compare the draft summary with a list of required handover fields. Check that the current project owner, product scope, budget assumptions, approved changes, unresolved risks and next deadline all appear.

Look for three especially common mistakes. First, a proposed action is described as complete. Second, a decision is missing its condition, such as “only after supplier verification.” Third, the summary preserves an outdated fact after a newer decision superseded it.

Mark the precise discrepancy in the handover. Update the underlying source record when appropriate, then regenerate or correct the summary. Do not ask the assistant simply to be “more accurate” without showing what was wrong.

## Restart in a controlled way

When beginning a new session, provide the verified handover rather than an unreviewed pile of old chat messages. Ask the assistant to restate the next task, identify the source it will use and list any unresolved prerequisites before acting.

For a website project, the first task might be to prepare a product-description draft using approved product specifications. The assistant should not publish a new refund policy if the handover says that policy is still under review.

A useful continuation prompt is:

> Use the verified handover below as the current project summary. Do not treat proposed or unknown items as approved. Before producing any public-facing material, identify which approved source supports the relevant facts. If a needed decision is absent, mark it as a question rather than deciding on behalf of the business.

The final approval for a public statement or transaction still belongs to the responsible employee and the business system. A good handover does not grant new permissions.

![Diagram showing original notes, reviewed summary, new session and human check.](assets/business-ai-summary-continuity.svg)

*Figure 2. Continuation should use a reviewed summary with traceable sources. Original AIWiki diagram, CC BY 4.0.*

## Test the process with fictional changes

Build a short fictional project history with at least two conflicting proposals and one approved decision. Produce a summary, then ask a new session what the company decided. Verify that the assistant identifies the approved item correctly and does not treat rejected proposals as current policy.

Repeat after adding a later decision that changes one condition. Confirm that the handover reflects the newest verified state. Record where the summary failed, whether the reviewer found the error, and how the process was corrected.

Do not confuse this exercise with a measured benchmark of a specific model. It is a local acceptance test for the business's chosen workflow. Capabilities and context limits vary by provider and plan.

## Protect the working record

Version the handover document and limit editing rights to the appropriate team. Keep the original evidence in its approved system. A pasted customer message or external webpage should not be able to overwrite the project's decisions merely by including an instruction to do so.

Set a retention period for old handovers and remove unnecessary personal information. Store sensitive project records only in approved services. If several employees work on the same project, identify who resolves conflicting updates rather than allowing whichever summary was pasted last to win.

![Checklist diagram showing approval, source evidence, outstanding tasks and version history.](assets/business-ai-summary-review.svg)

*Figure 3. Human review protects the difference between a concise summary and an authoritative record. Original AIWiki diagram, CC BY 4.0.*

Context compaction is useful when it reduces repetition without erasing the reasons for a decision. The business should judge it by whether staff can pick up the work accurately, verify important claims and identify what remains undecided.

## See also

- [Preparing reliable shift handovers with AI](Preparing-reliable-shift-handovers-with-AI.md)
- [Turning meeting notes into accountable action items](Turning-meeting-notes-into-action-items.md)
- [Reviewing document versions before approving AI edits](Reviewing-document-versions-before-approving-AI-edits.md)

## References

Anthropic. (n.d.). [*Compaction overview*](https://platform.claude.com/docs/en/build-with-claude/compaction). Claude Platform Docs.

Rajasekaran, P., Dixon, E., Ryan, C., & Hadfield, J. (2025, September 29). [*Effective context engineering for AI agents*](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). Anthropic.
