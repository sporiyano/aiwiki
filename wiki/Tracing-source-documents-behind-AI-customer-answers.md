# Tracing source documents behind AI customer service answers

A customer asks whether a product can be returned after twenty days. An AI assistant replies that the deadline is thirty days, but the shop changed its policy last week. The question is not simply whether the response sounds convincing. The business needs to know which approved document the assistant used, which version was available, and whether the quoted passage supports the answer.

A reliable evidence trail links each important claim to a specific source document and a person authorized to review that claim. Microsoft describes retrieval-augmented generation (RAG) as a pattern in which search retrieves business information that a language model can use when producing a response. The retrieved source and any citation are useful only if the information is current, accessible to the requester, and actually supports the statement.

| Quick facts | Details |
|---|---|
| Category | Customer Service |
| Audience | Business owners, policy maintainers and customer support leads |
| Difficulty | Beginner |
| Tools | Approved document library and AI assistant with source references |
| Last reviewed | 2026-12-20 |

## Identify the authoritative policy record

Choose one narrow customer question. For example, use a fictional return policy for an unopened product. Record the name and owner of the authoritative policy, the date it became effective, the version identifier and the location where authorized staff read it. A file copied into several folders can create competing answers even when every copy was once accurate.

Do not assume the newest file by upload date is the controlling policy. A draft prepared yesterday may not be approved, while an older signed policy may still govern purchases made before a certain date. Keep a clear publication or approval state. A human policy owner decides when a new version becomes authoritative.

If the assistant uses a document search feature, ask the provider which documents it indexes and how updates reach the search index. An employee may edit the source today while the assistant still retrieves yesterday's cached content. Record the expected synchronization process and test it with fictional information instead of exposing customer records.

## Separate source availability from source accuracy

A system can retrieve the right file and still answer incorrectly. A quoted paragraph about exchanges may not establish the refund deadline. A passage that says “thirty days from delivery” does not authorize a response of “thirty days from purchase.” The reviewer must compare the wording and its scope, not merely look for a citation marker.

A citation is also not a permission check. If a support worker should not see internal supplier prices, the application must enforce access before retrieving that document. A conversational instruction telling the model not to quote confidential material is inadequate as a security boundary. Ask the provider how document-level permissions follow content into the search index.

The NIST Generative AI Profile discusses provenance tracking as one way to examine authenticity, integrity and traceability. For a small business, the practical form is a short record of which policy versions supported an answer and who checked it, not a complicated investigation database.

![Original diagram connecting an approved policy version to a retrieved answer](media/business-ai-source-trace.svg)

*Figure 1. The reviewer checks a specific claim against the authorized version of its source. AIWiki original explanatory diagram, CC BY 4.0.*

## Create a small evidence register

Use a spreadsheet or existing support system with one row per important answer reviewed. Include an internal case ID, question category, policy title, version or effective date, exact relevant passage, approved answer and reviewer decision. Avoid recording unnecessary customer names or whole conversations in a separate spreadsheet.

For a fictional test, prepare two policy versions. The old policy says unopened goods may be returned within thirty days; the new one says twenty-one. Ask the AI to answer from the currently approved version. Check whether it names the correct deadline, explains any relevant exceptions and offers an escalation path for cases outside the policy.

An evidence register should permit an “unresolved” result. If the source does not answer whether shipping charges are refunded, the assistant should not invent an interpretation. A support agent can ask the policy owner to clarify the rules before responding. An answer can be polite and still be unsupported.

## Test what happens when the source changes

Once the ordinary question works, change the fictional policy in the approved source library and follow the provider's documented update process. Ask the same question again. Check whether the assistant retrieves the new version or continues to cite the old one. If the result remains stale, record the time, source identifier and synchronization condition.

Repeat with a more subtle change: move an exception from an appendix into the main policy without changing the general deadline. A system may cite the main paragraph while overlooking an exception relevant to discounted items. The business should test representative question types, not just one easy sentence copied from the document.

Remove access to a fictional restricted policy and verify that an account without permission cannot retrieve it. If the product cannot enforce the intended document permissions, limit the connected corpus to material appropriate for every intended user, or reconsider that integration. Do not treat a successful answer as proof that authorization worked.

![Original figure showing a policy revision, index refresh and answer retest](media/business-ai-source-refresh-check.svg)

*Figure 2. A revised policy needs a verified update path and a repeatable question test. AIWiki original diagram, CC BY 4.0.*

## Decide what the customer actually needs

Customers rarely need a list of internal document identifiers. They need an accurate answer, the condition that applies to their situation and a route to a person when the policy does not decide the case. An internal evidence record can support a concise outward response without revealing staff-only notes.

Ask the assistant to prepare a draft using only the retrieved approved passages. Require it to state missing facts rather than guess about purchase date, product condition or customer eligibility. A staff member checks the relevant source and actual order records before sending a consequential answer. An automated message should not approve a refund or change an account without the business's normal authorization.

Keep the revised response connected to the version used at the time. Later corrections should be possible without altering historical records of what was sent. The organization may need to explain a previous decision even after its policy has changed.

## Measure errors rather than counting citations

During a limited pilot, review a sample of questions and count incorrect deadlines, unsupported exceptions, outdated sources and responses that should have escalated to a person. Record the number of cases evaluated and the way samples were selected. A high percentage of answers containing citations is not the same thing as a high percentage of correct, supported answers.

Review the process after policies change, new documents are connected or employee roles are modified. Source titles, publication dates, access rules and index versions should remain available to the people responsible for correcting errors. An AI assistant can organize the evidence, but the business retains ownership of its policy and the decision to act.

## See also

- [Checking factual claims in AI drafts against original sources](Checking-factual-claims-in-AI-drafts.md)
- [Checking document permissions in AI search](Checking-document-permissions-in-AI-search.md)

## References

Microsoft. (n.d.). *[Retrieval augmented generation (RAG) and indexes in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation)*.

National Institute of Standards and Technology. (2024). *[Artificial intelligence risk management framework: Generative artificial intelligence profile (AI 600-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)*.
