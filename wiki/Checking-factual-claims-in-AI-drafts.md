# Checking factual claims in AI drafts against original sources

A convincing AI-generated draft can contain a wrong date, an invented product capability or a citation that does not support the sentence beside it. The danger is particularly acute in material that customers rely on, such as product descriptions, policy explanations and technical advice. NIST identifies confident but erroneous generated content as a risk called confabulation (Autio et al., 2024).

Checking an AI-generated document requires more than asking the assistant whether its own answer is correct. A useful review separates factual claims into individual assertions and compares each one with independent evidence. For a small business, a basic spreadsheet and access to the relevant original records are sufficient to begin.

| Quick facts | Details |
| --- | --- |
| Audience | Staff responsible for reviewing AI-generated documents |
| Difficulty | Beginner |
| Prerequisites | Draft, authoritative sources, spreadsheet or table |
| Cost | Uses existing tools; access to some sources may require subscriptions |
| Last source check | December 15, 2026 |

## Building a claim ledger

A claim ledger is a table that records a factual assertion, the evidence used to check it and the reviewer’s decision. Break compound sentences into separate claims if their parts depend on different sources. A sentence about a product's price and its warranty, for example, requires evidence for both the price and the warranty conditions.

Create a spreadsheet with these columns:

| Claim | Evidence and location | Status | Required correction |
| --- | --- | --- | --- |
| Product price | Current approved price list | Supported, contradicted or unresolved | Correct value or remove |
| Warranty duration | Applicable written warranty | Supported, contradicted or unresolved | Include conditions |
| Customer outcome | Original measurement or authorized case record | Supported, contradicted or unresolved | Qualify or remove |

## Review procedure

1. Save a copy of the draft and identify its intended audience and publication date.
2. Highlight factual statements, especially dates, figures, product capabilities, contractual commitments and legal claims.
3. Assign one row per assertion in the ledger. If an assistant helps extract claims, inspect the draft yourself for omissions.
4. Locate the relevant original source. For company policies, use the current approved document; for product capabilities, consult official documentation for the relevant model and plan.
5. Compare the source with the exact wording. Check whether the evidence establishes the full claim or only a narrower version of it.
6. Mark unsupported statements unresolved. If evidence contradicts a statement, correct it and review any other text that relies on it.
7. Read the revised document against the ledger. Release it only when the appropriate reviewer has resolved the material claims.

A useful instruction to an assistant is:

> Extract factual assertions from this sanitized draft into a table. Separate claims that need different sources. Do not create citations or decide that claims are true. Identify what kind of source would establish each assertion and mark any ambiguous claim for human review.

## Worked example: a service brochure

Imagine a repair business drafts a brochure stating that all jobs are completed in 24 hours and include a two-year warranty. Its actual approved service policy offers a one-year warranty on specified work and gives estimated completion times after diagnosis. Both statements in the draft are contradicted by the policy; a reviewer should replace them with the actual terms and omit any guaranteed completion time.

An AI assistant may suggest more attractive language, but the approval decision belongs to the employee responsible for the service policy. The ledger should record the policy version and the location of the terms so another employee can repeat the check. The example is hypothetical.

## Measuring the review

Track the proportion of material claims with supporting evidence, the number of contradictions discovered and the time spent reviewing each document. A claim that remains unresolved is not established merely because the assistant supplies a plausible explanation. Do not send confidential source records to an unapproved service, and obtain qualified review for technical, legal or financial commitments that exceed the reviewer’s expertise.

## See also

- [Writing a reusable AI prompt for routine business work](Writing-a-reusable-task-prompt.md)
- [Checking AI-assisted weekly sales summaries against spreadsheet totals](Checking-weekly-sales-summaries.md)

## References

Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1
