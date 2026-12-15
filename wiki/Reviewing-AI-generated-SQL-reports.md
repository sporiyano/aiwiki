# Reviewing AI-generated SQL reports

A shop manager asks an assistant for sales by month. The generated SQL runs and returns a table, but the total is twice the amount in the accounting report. A join may have duplicated rows, or the reports may use different definitions of sales. Reviewing a query means checking its authority, meaning and result against the approved reporting rules.

## Define the report

Write the business question in ordinary language. Specify the period, location, currency and unit of analysis. Decide whether the report counts orders, order lines or payments. These quantities differ when an order contains several items or a customer pays in installments.

Ask the report owner which transactions belong in the measure. A sales report may exclude canceled orders and account for returns in a particular period. Record the approved definitions and the source system. If the policy is unclear, resolve it before requesting SQL.

Identify the approved reporting environment and account. Use a read-only reporting role with access only to the required data. Ask the database owner about query limits and resource controls. Do not paste confidential database contents or credentials into an unapproved assistant.

## Prepare the schema context

Provide the assistant with approved table and column definitions. Include relationships, keys and the meaning of important fields. Use fictional examples when actual values are unnecessary. Record the schema version and the source of the definitions.

A table of orders may contain one row per order while a line table contains one row per item. A payment table may contain several rows per order. Explain these relationships explicitly. Joining all three without considering their cardinality can multiply amounts.

Ask the assistant to propose a query and explain each step. Request assumptions and unresolved questions. Keep the output in a review workspace. Do not connect the drafting request directly to a production database with write privileges.

Check the proposed tables against the approved schema. A plausible column name may not exist or may refer to a different concept. Ask the database owner to resolve uncertain fields. Record corrections to the prompt context and the query version.

## Inspect the query

Read the selected columns, filters, joins and grouping. Confirm that the period uses the intended date field. An order date and payment date answer different questions. Check the boundary convention so a transaction at the start of the next month is excluded from the current month.

Examine each join key. A join from orders to lines can create several output rows per order. If the query sums an order-level total after that join, it may count the total repeatedly. Determine whether the report needs line amounts, an earlier aggregation or a different relationship.

Check how missing values are handled. An unknown location may be excluded by a filter. A missing amount can affect an aggregate. Ask the report owner whether such records should appear in an exception count. Record the rule rather than replacing unknown values with zero automatically.

Review sorting and limits. A limit can hide locations or months when the query is intended to produce a complete report. If the request asks for the top five items, define how ties are handled. Confirm that the query uses the approved interpretation.

## Test with a small dataset

Use a sanctioned test database containing fictional records. Prepare an answer key by hand. Include an order with two lines, a canceled order and a return. Record the expected result under the business rules before running the query.

For example, one order contains items worth twenty and thirty dollars. Another contains a single item worth forty dollars. If the measure is the sum of line amounts for completed orders, the expected total is ninety dollars. Summing the first order's fifty dollar total after joining its two lines would count that order twice.

Inspect the intermediate rows when the result differs. Select the relevant identifiers and amounts in the test environment. Check which rows survive each filter and how many times each order appears. Keep the query and result with the test record.

Include a transaction exactly at the reporting boundary. Verify the time zone used by the stored timestamp and the report definition. Test a missing value and an excluded status. Ask the report owner to confirm the expected treatment of each case.

## Inspect the execution plan

PostgreSQL documents EXPLAIN as a way to inspect the plan selected for a query. A plan describes operations such as scans and joins and includes estimates. Use the documented options appropriate to the installed version. Ask the database owner before running expensive queries in a shared environment.

EXPLAIN ANALYZE actually executes the statement. It can consume resources and can have side effects if the statement changes data or calls functions with side effects. Use the organization's approved test environment and review procedure. Do not treat the word explain as a guarantee that execution is harmless.

Compare estimated and actual row counts when an authorized execution plan is available. Large differences can point to statistics or data distribution issues that warrant investigation. Ask the database owner to interpret the plan in context. A sequential scan can be appropriate for a small table.

Record the query version, database version, test conditions and plan date. If the query changes, repeat the relevant checks. A plan from a small fictional dataset cannot establish performance on the production data volume.

## Reconcile the report

Compare the test result with the independent answer key. Investigate each difference at the level of source rows. If the total matches, check the grouped values as well. Two errors can cancel in the total while leaving individual months incorrect.

For a production review, use approved aggregate records and the organization's reconciliation process. Compare the same period, currency and transaction rules. Record the source of each figure. Ask the report owner to explain verified differences such as a return recorded in a later period.

Keep generated explanations separate from the verified query result. An assistant may describe a trend that the data does not establish. Check each numerical claim against the approved result and state the period and unit in the report. Avoid publishing a causal explanation without supporting evidence.

## Release and maintain

Have the authorized reviewer approve the query and its reporting definition. Record the query version, test results and permitted execution scope. Store the approved query in the normal reporting repository. Keep the generated draft and correction history according to the team's records policy.

After a schema change, identify reports that use the affected fields. Rerun the relevant test cases and compare results with the prior version. Ask the data owner to approve any change in business meaning. A renamed field and a changed definition require different reviews.

Monitor report failures and unusual results through the approved process. If a report is wrong, identify which published outputs used it. Correct the query and rerun the authorized reports after review. Record the affected periods and the person responsible for communicating corrections.

## Write a small review query

For a fictional PostgreSQL reporting schema, suppose orders has a unique order identifier, an order date and a status. The order_lines table contains one row per line with an order identifier and a line amount. The approved measure is the sum of line amounts for completed orders in a specified calendar month. Returns are excluded from this simplified example and need their own approved treatment in a real report.

A query can join each line to its parent order and group by month. Use the actual schema names and approved date boundaries in the reporting environment. For the fictional schema, the following query illustrates the relationship.

```sql
SELECT date_trunc('month', o.order_date) AS month,
       SUM(l.line_amount) AS sales
FROM orders AS o
JOIN order_lines AS l ON l.order_id = o.order_id
WHERE o.status = 'completed'
  AND o.order_date >= DATE '2026-03-01'
  AND o.order_date < DATE '2026-04-01'
GROUP BY date_trunc('month', o.order_date)
ORDER BY month;
```

The example assumes order_date has the intended reporting date semantics. If the actual field is a timestamp, verify how the database session time zone and the business reporting zone affect the boundaries. Ask the database owner to confirm the approved conversion. Do not copy a date filter into a different schema without reviewing its types.

The query sums line amounts after joining. If the source contains one row per line and each line matches one order, each included line contributes once. Check the uniqueness of the order key. An additional join to payments can multiply lines when an order has multiple payments.

For a fictional order with two lines and two payments, joining both detail tables can produce four rows. The line amounts then repeat. If the report needs payment information as well, consider aggregating each detail table to the order level first. Have the reviewer confirm that the resulting measures still match the business question.

## Check aggregation boundaries

Suppose one order has lines of twenty and thirty dollars. Another order has one line of forty dollars. The line total is ninety dollars. If the order table contains totals of fifty and forty, summing those totals after joining to lines produces one hundred forty dollars. The first order contributes twice.

A useful diagnostic query groups the joined rows by order identifier and counts them. Compare the counts with the expected number of lines. A count greater than one is normal for an order with several lines. The problem arises when an order-level amount is summed across those rows.

Check null amounts explicitly. SQL aggregates can ignore null values, which may conceal incomplete source records. Ask the owner whether a missing line amount should exclude the order, trigger an exception or follow another approved rule. Record the number of affected records alongside the report where appropriate.

Review rounding at the agreed level. Rounding every line before summing can differ from rounding the final total. Use the business's approved monetary representation and calculation rule. Compare a sample with the accounting system before approving a change to the query.

## Compare consistent snapshots

Two reports run at different times can see different committed data. PostgreSQL documents transaction isolation levels and their visibility rules. Ask the database owner how to obtain a consistent reporting snapshot in the approved environment. Record the extraction times and the transaction or snapshot method used.

For example, a payment may post between the first and second query. The resulting difference can be a timing issue even when both queries are correct. Compare records from the same approved snapshot or account for the intervening changes. Do not modify the report definition merely to force totals to match.

If several queries form one report, ask whether they must share a consistent view of the data. The database owner can select an appropriate transaction approach. Review the operational consequences before holding a long transaction open. Record the chosen method in the report procedure.

## Review a proposed correction

Keep the original query and the proposed revision with the test results. Describe the specific defect and the expected effect. A change that removes a duplicate join may alter totals across many reporting periods. Identify the affected reports before deployment.

Run the approved test cases against both versions. Compare individual groups and the overall total. Ask the report owner to review differences that the correction did not predict. Preserve the result sets or approved references according to the data policy.

For a historical correction, establish whether the earlier published reports must be regenerated. The report owner should approve the affected period and communication process. Record the new version and the reason for replacing any public or internal report.

## Document the handoff

Save the approved SQL with its reporting definition, test cases and reviewer. Include the permitted database and role. Record dependencies on views or source fields that may change. Ask the database owner to review the query when a relevant schema change is scheduled.

A colleague should be able to reproduce a test total from the fictional records and identify the source of the production measure. If the colleague cannot determine which date field or status rule applies, improve the definition before release. Record the verification date and any remaining exceptions.

## Review the generated query's authority

Inspect the entire statement before execution. A request phrased as a report can produce more than a single SELECT. Look for multiple statements, data-modifying expressions and calls to functions. Ask the database owner which functions and views are permitted in the reporting role. A read-only account is an important control, and the review still needs to establish what the statement can do.

Use the approved query review and execution process. If the application allows users to supply filters, pass values through supported parameter binding. Do not concatenate untrusted text into SQL. Ask the application owner to review the parameter types and enforce the authorized reporting scope independently of the prompt.

A user may request sales for a location they cannot access. A generated filter is not an authorization control. The reporting system must enforce the user's permitted data scope. Test with approved accounts representing different roles and verify that each sees only the permitted results. Record the test scope and configuration.

Check output columns for unnecessary sensitive information. A monthly total may not require customer names or addresses. Remove unneeded fields from the proposed query and verify that the report still answers the question. Restrict access to query results according to the business's data policy.

## Interpret the plan without overclaiming

An EXPLAIN plan describes the planner's chosen operations and estimates. Estimated cost uses the planner's units and is not a direct prediction of elapsed seconds. Review the scans, joins and estimated row counts with the database owner. Compare the plan with the expected size of the selected data.

An index can help some selective queries, but the planner may choose a scan when much of the table is needed. Ask the owner to assess the actual workload before proposing an index. Creating an index has storage and maintenance costs and requires the normal database change process.

When an authorized test uses EXPLAIN ANALYZE, inspect the actual rows and loops. A node executed repeatedly can contribute substantially to total work. Read the plan with the documentation for the installed version. Record the test environment and avoid extrapolating a small sample's timing directly to production.

If a query is slow, identify the stage responsible before changing it. A missing filter, an unexpected join or a large intermediate result may be relevant. Compare a proposed correction against the same test conditions. Check correctness again after performance changes.

## Build a reconciliation worksheet

Give each reporting group a row with the expected amount, query amount and difference. Include the source of the expected amount. Record the currency and period in the worksheet. A difference of zero for the whole report can conceal offsetting errors in individual groups.

For example, two fictional locations have approved totals of one hundred and two hundred dollars. A query reports one hundred twenty and one hundred eighty. The combined total matches, but each location is wrong. Trace the misclassified rows and check the location mapping.

When a report includes returns, establish which date controls their treatment. A return in April may relate to a March order. The business's approved reporting definition determines the period. Ask the owner to resolve the rule and include a test case that crosses the month boundary.

Document exclusions. A report may omit transactions with an unknown location while a source summary includes them. Count those records separately and ask the owner how they should be handled. Record the resulting rule and test both a known and an unknown location.

## Review time and source changes

A source system may receive late corrections after a report is generated. Record the data cutoff and report generation time. Ask whether the report represents the current state or a historical snapshot. A rerun against current data may legitimately differ from an earlier publication.

For a revised historical report, preserve the previous approved result and explain the source change. If the query definition also changed, identify its version separately. This allows the report owner to distinguish a data correction from a change in calculation.

Have a reviewer trace a selected group through the source records using the approved access process. Check a group with no activity as well as one with several transactions. Decide whether an absent row should be displayed as zero or labeled unavailable. Record the display rule and verify the report output.

## Review generated explanations

An assistant may describe a rise in sales as a successful promotion. The query may establish a change in recorded sales while providing no evidence about its cause. Ask the assistant to report the period, amount and comparison accurately. Keep possible explanations labeled as questions for further investigation.

Check percentages against the approved values. A rise from eighty to one hundred is twenty divided by eighty, or twenty-five percent. When the baseline is zero, a percentage change is undefined. Report the absolute change and explain the missing comparable percentage.

Ask the report owner to approve any interpretation used in a business decision. Keep the checked numeric result and the explanatory text linked by report version. A corrected query should trigger a review of explanations derived from its earlier output.

## Maintain regression cases

Keep a small collection of fictional cases covering duplicate joins, missing values, cancellations and date boundaries. Record the expected result for each. Run the cases after a schema or query change through the approved test process. Compare the results with the answer key and investigate differences.

Include a case with multiple payments for one order when payments are part of the report. Verify that the query does not multiply line amounts. If a new relationship is introduced, review its cardinality with the data owner before adding it to the report.

Keep a versioned record of the query, test data definitions and approval. Ask another reviewer to reproduce one result without relying on the generated explanation. Record unresolved limitations, including source fields that are not yet available. Schedule the next review when the report's dependencies change.

For the release record, identify the owner of the reporting definition and the owner of the query. Preserve their approvals separately when the roles differ. Record which test cases were executed and which were reviewed manually. Keep an unexecuted case open until the authorized test is completed.

Record the database version and the reporting role with the test results so the procedure can be repeated under comparable conditions.

For the fictional query, check that a completed order without lines contributes no joined row. Ask the report owner whether such an order represents incomplete data that needs a separate exception. Check an order with a line amount of zero and distinguish it from an order whose amount is missing. Record the expected treatment in the test key.

## See also

- [Checking weekly sales summaries](Checking-weekly-sales-summaries.md)

## References

- PostgreSQL Global Development Group. (n.d.). [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html). PostgreSQL documentation.
- PostgreSQL Global Development Group. (n.d.). [Transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html). PostgreSQL documentation.
