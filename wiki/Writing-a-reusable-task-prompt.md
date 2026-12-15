# Writing a reusable AI prompt for routine business work

| Quick facts | Details |
|---|---|
| Category | Working with AI |
| Audience | Small business owners and staff |
| Difficulty | Beginner |
| Tools | Approved conversational AI; ordinary business applications |
| Cost | Depends on existing service and plan; no paid feature required by the method |
| Last reviewed | 2026-12-15 |

A prompt is the instruction and context supplied to an AI assistant. When a business performs the same work every week, a saved prompt can reduce the need to explain the task from scratch. The prompt should contain the rules for producing an answer, while the information that changes between jobs belongs in a separate input section.

OpenAI's prompting guidance recommends specific instructions, adequate context and refinement through successive requests (OpenAI, n.d.). The same basic practice works across conversational AI products, although their controls and capabilities differ. A prompt can guide output; it cannot guarantee accuracy or enforce a security boundary.

## Build the prompt

| Part | What to supply |
|---|---|
| Task | A specific action and intended reader |
| Input | Approved facts, documents or examples |
| Constraints | Prohibited claims and required checks |
| Output | Format and required fields |
| Missing information | What to report instead of guessing |

Start with a business process that already has a known good result. Save an example of that result and identify which details must never be changed. Make the prompt short enough that the employee can understand and maintain it.

## Apply it to a service reminder

Open an approved assistant, start a new conversation and paste the following synthetic example. Replace the facts only after confirming that the service permits the intended business data.

~~~text
Draft a reminder to a customer for a scheduled repair appointment.
Use only these facts:
Date: Tuesday, January 5
Time: 10:00 AM
Location: customer's site
Technician: Alex
Preparation: clear access to the equipment
Do not promise completion times or quote prices.
Return a subject line and a short email.
If any required fact is missing, list it after the draft.
~~~

Check that the draft preserves the date and time, includes preparation instructions and contains no invented promises. If the appointment date is ambiguous, require an explicit year in the input template. Do not ask the model to resolve uncertainty by guessing.

## Maintain the template

Save the approved prompt in a shared business document with a version number and an owner. Test it on routine and exceptional cases before issuing a revision. Compare the new output with the old output using the same inputs, and retain examples of failures so future changes do not reintroduce them.

For sensitive or irreversible actions, place approval and validation outside the prompt in the business process itself.

## Related articles

- [Choosing a first AI project](Choose-your-first-AI-business-pilot.md)
- [Approval gates for AI workflows](Approval-gates-for-AI-workflows.md)

## References

OpenAI. (n.d.). *How do I create a good prompt for an AI model?* OpenAI Help Center. https://help.openai.com/en/articles/4936848-how-do-i-create-a-good-prompt-for-an-ai-model
