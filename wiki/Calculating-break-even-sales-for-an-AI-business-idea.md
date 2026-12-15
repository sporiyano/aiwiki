# Calculating break-even sales for an AI-assisted business idea

A business idea can sound attractive before anyone calculates how many customers it will take to cover the expenses. AI can help organize assumptions and explain the calculation, while a spreadsheet provides an independently checkable result. The break-even point is the sales volume at which revenue covers the costs included in the calculation (U.S. Small Business Administration [SBA], 2024).

Keep the estimate tied to one product or service and one accounting period. A monthly rent figure cannot be combined directly with annual sales projections. Before deciding whether the idea is viable, examine whether the required sales volume is realistic for your market and operating capacity.

| Quick facts | Details |
| --- | --- |
| Audience | Business owners and managers |
| Difficulty | Beginner |
| Prerequisites | Estimated selling price, fixed expenses, and unit costs |
| Tools | Spreadsheet, calculator, approved AI assistant |
| Cost | Existing tools are sufficient for the example |
| Last source check | December 15, 2026 |

## Understand the calculation

Fixed costs are expenses that do not change with sales volume within the period and operating range being considered. Variable costs increase as units are sold or delivered. The selling price less the variable cost per unit is the amount available to cover fixed costs and, eventually, profit.

The SBA's single-product model divides fixed costs by the difference between unit selling price and unit variable cost (SBA, 2024). Round a fractional answer upward if units must be sold whole. If the price does not exceed the variable cost, additional sales cannot cover positive fixed costs under this model.

## Build a spreadsheet that you can check

1. Open a new worksheet in your preferred spreadsheet application.
2. Enter Monthly fixed costs in cell A1, Selling price in A2 and Variable cost per unit in A3.
3. Enter the corresponding amounts in B1, B2 and B3. Use the same currency throughout.
4. Enter Contribution per unit in A4 and the formula =B2-B3 in B4.
5. Enter Break-even units in A5. If B4 is positive, enter =ROUNDUP(B1/B4,0) in B5. Otherwise, record that no positive break-even volume is possible under the assumptions.
6. Enter Planned sales in A6 and the proposed unit count in B6. In A7 enter Estimated operating result; in B7 enter =B6*B4-B1.
7. Change one input at a time to compare different scenarios. Keep the original assumptions in a separate copy so you can reproduce the result.

## Example: an illustrative printing service

A small print shop considers a new fixed-price design and printing service. Its hypothetical monthly fixed costs for the offering are $900, the price is $50 per order, and the variable cost is $20 per order.

| Orders per month | Revenue | Variable costs | Result after $900 fixed costs |
| --- | ---: | ---: | ---: |
| 20 | $1,000 | $400 | -$300 |
| 30 | $1,500 | $600 | $0 |
| 40 | $2,000 | $800 | $300 |

Contribution per order is $30. Dividing $900 by $30 gives 30 orders, which agrees with the middle row. At 40 orders, the example produces a $300 operating surplus under the stated assumptions.

Ask your approved AI assistant:

> Review these hypothetical monthly assumptions: fixed cost $900, price $50, variable cost $20 per order. Explain the break-even calculation and identify potential expenses I may have omitted. Separate facts from assumptions. Do not change any input without identifying the change.

Use the suggestions as questions for investigation. Verify staff time, payment fees, shipping, material waste and any additional capacity costs against real records. Recalculate in the spreadsheet rather than copying an unverified number from the assistant.

## Limitations

The model assumes a stable unit price and variable cost over the relevant range. It does not establish cash-flow timing, tax liability or market demand. Multiple products, seasonal costs and changes in capacity require a more detailed analysis, preferably reviewed by an accountant or other qualified adviser.

## See also

- [Choosing a first AI project for a small business](Choose-your-first-AI-business-pilot.md)
- [Checking AI-assisted weekly sales summaries against spreadsheet totals](Checking-weekly-sales-summaries.md)

## References

U.S. Small Business Administration. (2024, October 3). *Break-even point*. https://legacy.sba.gov/business-guide/plan-your-business/calculate-your-startup-costs/break-even-point
