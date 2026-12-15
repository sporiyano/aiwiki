# Reviewing inventory reorder suggestions with AI

A hardware retailer receives a weekly spreadsheet suggesting which supplies to order. An AI assistant can explain the list or flag unusual quantities, but the buyer remains responsible for checking stock, demand and supplier terms. A suggestion to order twenty boxes can be reasonable for one item and expensive for another. This procedure shows how to calculate a simple reorder point, examine exceptions and record a purchasing decision before an order is sent.

## Identify the item and the planning period

Begin with the item number, description, unit of measure and location. A box of screws may contain one hundred pieces, while the sales system records individual screws. Confirm the conversion before combining quantities. Check that the stock belongs to the location being planned. Inventory in another branch may require a transfer and may not be available immediately.

Record the date of the stock snapshot and the time it was taken. Ask the inventory owner whether receipts and sales were fully posted. A snapshot during a delivery can show units that are physically present but not yet available for sale. If the difference is material, reconcile the receiving record before calculating a purchase recommendation.

Choose a demand period that matches the lead time unit. If demand is measured per working day and the supplier quotes calendar days, convert using the actual operating schedule. Document holidays and planned closures. A seven-day lead time does not always correspond to seven selling days. Keep the assumptions visible in the worksheet.

## Estimate demand during lead time

Lead time is the interval between starting replenishment and having usable stock available. Check whether the supplier's estimate includes order processing, shipping and receiving. Ask the buyer for recent order and receipt dates. If a shipment needs inspection before sale, include the expected inspection time in the planning assumption.

For a simple example, a shop sells an average of six units per open day. The supplier normally delivers usable stock in five open days. Expected demand during lead time is thirty units. If the shop keeps a ten-unit buffer, the simple reorder point is forty units. Oracle documents the reorder point as safety stock plus forecast demand during lead time. This calculation is a planning aid whose usefulness depends on the demand and lead-time assumptions.

Calculate the demand rate from a defined period of sales or usage. Exclude returns only according to a documented rule. A returned item that cannot be resold should not automatically increase available stock. If the item was out of stock for part of the period, recorded sales may understate demand. Note the shortage and ask the buyer whether backorders or lost-sale records provide additional evidence.

Use a spreadsheet formula that multiplies demand per day by lead time in days and adds the safety stock quantity. Record the period used to estimate demand and the source of the lead-time estimate. If demand is seasonal, examine a comparable period and any known upcoming events. Avoid assuming that a recent average will describe a holiday promotion without checking the planned activity.

## Check available inventory

Start with the on-hand quantity in the inventory system. Identify stock reserved for existing orders, damaged units and any other quantities unavailable for ordinary sale. Check open purchase orders and expected receipt dates. The relevant available quantity depends on the planning system and its treatment of reservations and scheduled receipts. Write down the rule used in the worksheet so reviewers can reproduce the result.

Suppose the shop has 46 units on hand, of which eight are reserved for confirmed orders. It also expects a delivery of twelve units next month. If replenishment normally takes five days, the distant delivery may not cover demand during the next five days. Review the dates of reservations and receipts before adding all open orders to current availability. A simple sum can conceal a shortage that occurs before a shipment arrives.

For the example, if 38 units are available for new demand and the reorder point is forty, the item merits review. This result does not by itself determine the order quantity. The buyer needs to consider scheduled receipts, minimum order quantities, shelf space and cash constraints. If the stock record has not been reconciled, record the recommendation as pending verification.

Microsoft Business Central distinguishes projected inventory from projected available inventory in its planning documentation. Planning rules vary by policy and configuration. When using a packaged inventory system, ask the administrator which quantities its recommendation includes. Compare a sample item with the source records before interpreting a difference between the system and a hand calculation.

## Choose an order quantity

The reorder point answers when to consider replenishment. The quantity to buy is a separate decision. A shop may order a fixed amount, replenish toward a target level or order against specific demand. Confirm the policy for the item with the buyer. Record the supplier's pack size, minimum order and any restrictions on returns.

For example, the buyer wants enough stock to cover expected demand until the next scheduled purchasing review. Estimate demand over the chosen coverage period, add the approved buffer and subtract the stock expected to be available at the relevant time. If the result is eighteen units and the supplier sells packs of six, three packs meet the estimate. If the supplier requires a minimum of four packs, document the extra six units and review the cost before approving the order.

Check whether an open order already covers the need. A purchase order may have been issued after the snapshot was taken. Ask the purchasing system owner to confirm the latest status. If a delivery is late, contact the supplier through the approved process and record the revised estimate. An uncertain delivery should remain visible in the planning notes.

## Review AI suggestions safely

Provide an approved assistant with a sanitized table containing item identifiers, units, quantities, demand estimates and lead times. Remove supplier bank details and confidential contract information unless the service is authorized to process them. Ask the assistant to explain each recommendation using the provided values. Require it to flag missing units and dates instead of supplying guesses.

Check its arithmetic in the spreadsheet. For the example above, six times five plus ten equals forty. If the assistant uses calendar days for one item and working days for another, correct the inputs before comparing recommendations. Record the corrected values and the source of the correction. A fluent explanation cannot establish that the underlying inventory record is current.

Ask the assistant to identify unusually large orders for human review. Define unusual relative to an approved rule, such as an order exceeding the item's usual pack count. Review the flagged items against recent sales and planned promotions. A large order may be justified by a confirmed customer commitment. Keep that evidence with the purchasing decision.

Do not give a drafting assistant purchasing credentials merely to simplify the review. Use the normal purchasing system and approval process for the actual order. If an integration is already authorized, confirm its permission boundaries with the system owner and ensure that proposed quantities remain subject to the required approval. Keep a record of the person who approved the final order.

## Handle uncertain demand

A new item may have no sales history. Ask the buyer to document a provisional estimate based on a comparable item, a confirmed order or a limited trial. Record why the comparison is reasonable and when it will be reviewed. Use a separate scenario for higher demand rather than presenting an uncertain estimate as observed sales.

If a promotion is planned, distinguish normal sales from the expected additional demand. Ask the marketing owner for the promotion dates and the basis for the estimate. Check whether the supplier can deliver before the promotion begins. An order arriving after the event may create excess stock even if the total forecast was reasonable.

Lead times can vary. Review recent deliveries and record both the typical interval and significant delays. The buyer can examine a longer lead-time scenario to see the effect on the reorder point. Choose a buffer through the business's approved inventory policy, considering the cost of shortages and carrying stock. Do not increase every buffer based on a single late shipment without examining its cause.

## Reconcile a discrepancy

When a physical count differs from the system, record the item, location, count time and units. Ask the inventory owner to check recent sales, returns and receipts. Check whether the count includes reserved or damaged stock. Use the organization's adjustment procedure if a correction is confirmed. Keep the adjustment reference with the planning record.

Suppose the system shows 30 units and the shelf count shows 24. The difference may be a receiving transaction that was posted twice or a transfer that has not been recorded. Examine the transaction history before changing the count. If the cause remains unknown, escalate the discrepancy according to the inventory process and label the reorder calculation as provisional.

## Test the worksheet

Create a copy with fictional items and calculate expected results by hand. Include an item above its reorder point, one below it and one with an open receipt arriving after the expected shortage. Include a pack conversion and a missing lead time. Check that formulas flag the missing value and do not treat it as zero. Ask another employee to reproduce the calculations from the documented inputs.

Test a boundary case where available inventory equals the reorder point. Decide whether the business reviews at or below the threshold and record the chosen rule. Check that the system and worksheet apply the same rule when a comparison is intended. A different boundary convention can explain a small difference in recommendations.

Change a receipt date in the test copy. Confirm that the projected shortage changes when the receipt moves beyond the relevant demand period. Check that the quantity is not counted twice as both current stock and future supply. Record the test outcome and repair any formula that uses the wrong date range.

## Record the purchasing decision

For each reviewed item, record the source snapshot, calculated threshold, available quantity and proposed order. Include the buyer's decision, reason and approval reference. If the buyer chooses to wait, record the next review date and the condition that would trigger an earlier check. This makes a deferred decision visible to the next shift.

After an order is approved, verify the quantity and expected receipt date in the purchasing system. Record the order reference in the planning worksheet. When the shipment arrives, compare the actual quantity and date with the expectation. Investigate shortages or rejected goods through the receiving process. Update the assumptions used in future reviews when the evidence supports a change.

## Review the process over time

At the end of a review period, examine items that stocked out and items that accumulated excess inventory. Trace each example to the forecast, purchase decision and actual receipt. Determine whether the difference came from demand, timing, record accuracy or a deliberate decision. Keep the explanation separate from the original forecast so the team can learn from the information available at the time.

Compare results across similar items and periods. A slow-moving spare part may need a different policy from a frequently sold consumable. Ask the buyer to review unusual cases before changing the standard rule. Save the approved policy and effective date. A later reviewer should be able to identify which rule governed an order.

Keep the AI review narrow and measurable. Record the time spent checking suggestions and the types of mistakes found. If the assistant repeatedly confuses units or invents supplier dates, revise the input format and test it on new fictional cases. Retain the human review until the responsible owner has evidence that any proposed process change meets the business requirements.

## Work through a dated inventory projection

A dated projection can reveal a shortage hidden by a single available quantity. Start with the units available for new demand at the snapshot date. For each following day, subtract expected demand and add receipts expected to become usable that day. Record the convention for whether a receipt becomes available before or after that day's demand. Use the same convention in every row.

Suppose a shop has 25 usable units on Monday morning and expects demand of six units per day. A delivery of 30 units is due Friday before opening. With no other movements, the projected closing quantities for Monday through Thursday are 19, 13, 7 and 1. Friday's receipt raises the opening supply to 31 and the closing quantity becomes 25. A one-day delay would leave Friday's demand uncovered by five units. The buyer can examine that scenario before deciding whether to arrange an approved transfer.

A projection that goes negative represents unmet demand under the assumptions. Decide whether the business records that demand as backorders or lost sales. If it is backordered, carry the outstanding quantity forward according to the system's rules. If it is lost, record the shortage separately and do not automatically deduct it from a later receipt. Explain the chosen treatment in the worksheet.

## Examine supplier variability

Collect order dates and usable receipt dates for recent deliveries of the same item or a comparable item. Calculate elapsed time using the agreed calendar. Include partial deliveries separately when they affect availability. Record unusual causes such as an approved order change or a receiving delay. A supplier's quoted shipping time may omit the time between arrival and inspection.

For example, five recent deliveries took four, five, five, six and ten working days. The median is five days, while the longest observed interval is ten. A buyer planning for a critical spare can examine the demand during a ten-day scenario. The small sample does not establish the probability of another ten-day delay. Ask whether the long delay reflects a recurring constraint and record the supplier's current estimate.

A buffer should reflect the consequences of shortages and the cost of holding stock. For perishable items, excess stock may expire before it can be sold. For a component needed to complete a customer order, a shortage can delay the whole job. Have the inventory owner approve the policy for each relevant item class. Review it when supplier terms or demand patterns change.

## Review the cost of a recommendation

Estimate the purchase value using the approved unit cost and pack quantity. Include known shipping charges and any minimum-order constraints. Compare the proposed commitment with the purchasing budget and storage capacity. If a discount requires a larger order, calculate the additional units and ask how long they are likely to remain in stock under the current demand estimate.

Suppose a supplier offers a lower unit price for 100 units while the approved demand estimate supports 40. Record the cost of both quantities and the expected time to use the extra 60 units. Consider the risk of damage, expiry and changes in demand. The buyer can then explain the decision to the person responsible for cash planning. A lower unit price alone does not establish a lower total cost.

When a substitute item is available, confirm that it meets the customer's or operation's requirements. Ask the responsible technical owner to approve the substitution. Record the alternative item number and any differences in pack size or lead time. Keep the original demand visible so the system does not order both the substitute and the original quantity.

## Check a sample across locations

A transfer can resolve a local shortage while creating one at the sending branch. Check the source branch's projected demand and available stock before proposing a transfer. Include transport time and the receiving process. Ask the branch owners to confirm the quantities and record the transfer reference after approval. The planning sheet should show the transfer once as a departure and once as a future receipt at the destination.

If a branch reports stock available but cannot locate it, leave the transfer unconfirmed. Ask the inventory owner to reconcile the record. Review whether the missing units have been reserved or damaged. An AI summary of the system quantities cannot verify physical availability. Record the actual confirmation before committing a customer delivery date.

## Maintain the planning worksheet

Keep formulas separate from input fields and document the units for every column. Use a validation rule for required dates and nonnegative quantities where appropriate. Review entries that fail validation before generating a recommendation. Save a dated copy of the inputs used for each approved purchasing cycle. This allows the buyer to explain a decision even after the live inventory changes.

Ask a colleague to select an item and reproduce the recommendation using the saved inputs. Compare their result with the recorded calculation and investigate differences in units, timing or policy. If the worksheet is revised, retest the cases that exposed the problem. Record the version and reviewer before using the revised sheet for the next purchasing cycle.

## Distinguish demand signals

Sales history reflects transactions that were completed. Customer orders reflect commitments that may still be waiting for stock. If a confirmed order already appears as a reservation, check whether the demand forecast includes the same order. Counting it in both the reservation and the forecast can exaggerate the shortage. Ask the planner how the inventory system consumes forecast demand when actual orders arrive.

For example, a weekly forecast is 50 units and confirmed orders total 20. If the planning policy treats those orders as part of the forecast, the remaining uncommitted forecast is 30. If the orders are for a separate project outside the normal forecast, total demand could instead be 70. Record which interpretation applies and the evidence supporting it. The correct calculation depends on how the forecast was prepared.

When a customer cancels an order, verify that the reservation was released in the source system. Recalculate availability using the updated record. If a supplier cancels a delivery, remove the expected receipt from the projection only after confirming the cancellation. Keep the previous projection and the reason for the change so the buyer can explain a revised decision.

For a slow-moving item, an average daily rate can be misleading. Examine the dates and sizes of actual withdrawals. A spare used in batches may have no movement for weeks and then a large single demand. Ask the operations owner whether planned maintenance creates a known requirement. Document that requirement separately and review the item under the approved policy.

For a critical item, document the escalation contact and the approved fallback when stock falls below the operating minimum. Verify that the fallback is available before relying on it during an actual shortage.

## See also

- [Building a weekly cash flow forecast for an AI-assisted business](Building-a-weekly-cash-flow-forecast-for-an-AI-assisted-business.md)

## References

- Oracle. (n.d.). [Reorder point planning](https://docs.oracle.com/cd/A60725_05/html/comnls/us/inv/roplan.htm). Oracle Inventory Help.
- Microsoft. (n.d.). [Design details: Handling reordering policies](https://learn.microsoft.com/en-ca/dynamics365/business-central/design-details-handling-reordering-policies). Microsoft Learn.
