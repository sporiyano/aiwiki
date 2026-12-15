# Checking AI-assisted weekly sales summaries against spreadsheet totals

| Quick facts | Details |
|---|---|
| Category | Business Intelligence |
| Audience | Small business owners and staff |
| Difficulty | Beginner |
| Tools | Approved conversational AI; ordinary business applications |
| Cost | Depends on existing service and plan; no paid feature required by the method |
| Last reviewed | 2026-12-15 |

Weekly sales reports combine numerical measures with interpretation. An AI assistant can help turn a table into a readable explanation, but the spreadsheet or reporting system should establish the actual numbers. An explanation based on the wrong denominator can sound credible while substantially misrepresenting the business.

NIST's generative AI profile identifies inaccurate generated information as a risk to manage (Autio et al., 2024). For business reporting, a useful safeguard is to separate calculation from narrative generation and compare the narrative against recorded results.

## Prepare consistent numbers

| Week | Orders | Net sales |
|---|---:|---:|
| Previous | 100 | $4,000 |
| Current | 120 | $4,200 |

The hypothetical figures use the same period length and sales definition. Order volume increased by twenty percent, while net sales increased by five percent. Average net sales per order decreased from forty dollars to thirty-five dollars, or twelve and a half percent.

If the business changed how returns or discounts are recorded, the two periods may not be directly comparable. Document these changes before producing a summary.

## Generate and validate an explanation

1. In the authorized spreadsheet, calculate the totals and ratios using formulas. Check that zero denominators are handled and the units are clearly labeled.
2. Confirm the beginning and ending dates, treatment of refunds and whether orders are counted consistently.
3. Copy only the approved aggregate measures into a fresh conversation with the approved assistant.
4. Request a concise explanation that cites the supplied figures and separates observed changes from possible explanations. Instruct the model not to introduce industry statistics or causal conclusions.
5. Compare every numerical claim with the source. Correct percentage-point versus percentage-change mistakes and any inconsistent rounding.
6. Save the approved report together with a reference to the source spreadsheet and reporting dates.

A suitable prompt is: “Explain the changes in order count, net sales and average net sales per order using these calculated measures. Do not infer the cause. Identify two additional measures that could help investigate the change.”

## Investigate the cause separately

The figures show lower revenue per order. They do not show whether discounts, product mix, returns or another factor caused it. Examine those records before attributing the difference to a sales campaign. Keep original calculations available for subsequent review.

## Related articles

- [Using AI for competitor research](Using-AI-for-competitor-research.md)
- [Choosing a first AI project](Choose-your-first-AI-business-pilot.md)

## References

Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1
