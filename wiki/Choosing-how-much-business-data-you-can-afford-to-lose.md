# Choosing how much business data you can afford to lose

A neighborhood bakery loses access to its sales system at noon. The last successful backup completed at midnight, so a restoration could erase the morning's transaction history. A green backup indicator offers little comfort to the owner who now needs to reconcile orders, customer payments, and stock. The important question is how old the latest usable records may be when the business restores them.

The **recovery point objective (RPO)** describes the maximum amount of data loss, expressed as time, that an organization plans to tolerate after a disruption. The National Institute of Standards and Technology (NIST) defines this term in its security glossary. RPO is a business objective, not proof that any particular backup can meet it.

| Quick facts | Details |
|---|---|
| Category | Administration |
| Audience | Owners and operations managers |
| Difficulty | Beginner, with backup provider assistance |
| Tools | Backup reports, sales records, recovery planning worksheet |
| Last reviewed | 2026-12-20 |

## Identify the records behind real work

Start with processes the business must resume after a disruption. Examples include customer orders, sales receipts, stock changes, appointments, payroll, and open service tickets. Identify which software stores each record and who is responsible for confirming that its contents are correct.

Not all information changes at the same pace. A café might update daily menus infrequently while its payment system processes transactions every few minutes. A construction office might rely on project documents that change several times a week. Choose targets for actual business processes rather than applying the same number to every application.

Ask what would happen if the most recent hour of records disappeared. Could staff reconstruct orders from a second trusted record? Would missing appointments create a customer safety or contractual problem? What would reconciliation cost, and which employee could do it? Write the answers down before purchasing additional backup technology.

## Distinguish data loss from downtime

RPO concerns the age of recoverable data. The **recovery time objective (RTO)** concerns how long the organization intends to spend restoring service. They are different measures. A shop might restore its application in twenty minutes but lose half a day's transactions. Another shop might have recent copies but require several hours to recover its server.

Consider a fictional inventory system that fails at 2:00 p.m. The latest usable copy reflects the records at 1:30 p.m. Its observed recovery gap is thirty minutes. If the application is not available until 5:00 p.m., its outage lasted three hours. A recovery report should state both figures rather than describing the exercise simply as successful.

Different systems may restore to different points. Sales records from 1:30 p.m. combined with stock data from noon could create discrepancies. Ask the provider whether the backup captures related data consistently and how it handles transactions spanning multiple applications.

![Original illustration of a data recovery timeline and service restoration period](media/business-rpo-timeline.svg)

*Figure 1. Recovery point and recovery time measure separate outcomes. AIWiki original diagram using fictional times; CC BY 4.0.*

## Pick a target using acceptable loss

Create a table for each critical application showing the record owner, maximum tolerable data age, business justification, and person who approved it. A fictional retailer might choose a fifteen-minute target for orders and a twenty-four-hour target for an internal training archive. These numbers illustrate the method; they are not suitable defaults for every business.

Ask a finance or operations manager to consider the peak trading period, not only a quiet weekday. Losing one hour of records during a holiday sale may affect far more customers than losing the same interval at opening. Where contractual or regulatory obligations affect record recovery, have the responsible adviser review the target.

If the business cannot afford a particular recovery method, record the gap between its objective and actual capability. The owner may need an interim manual procedure, alternative system, or different spending decision. Quietly changing the target to match a cheap product does not make the underlying business risk disappear.

## Match the backup design to that target

Ask the provider how often the system creates recoverable copies and where they are stored. Some services offer periodic snapshots, while others maintain transaction logs or near-continuous recovery points. The capability must be verified for the exact application and subscription plan.

A nightly backup cannot ordinarily meet a fifteen-minute objective on its own. More frequent copies may help, but they require sufficient storage, protection against unauthorized deletion, reliable recovery credentials, and a way to detect failed capture jobs. Additional copies also have costs, including retention, retrieval, network usage, and testing.

Replication is not always the same as a historical backup. A deletion or corruption may spread immediately to a synchronized replica. Retain suitable earlier versions or separately protected recovery copies when the business needs to recover from mistakes discovered after the fact.

## Run a safe test with known records

Use fictional test transactions and an isolated recovery environment. Record the time a sample order is created, make a later change, and ask the provider to restore a point before the failure. Compare the restored order and its timestamp with the known source record.

Measure the last recoverable point and the time the application took to become usable. Check that all related records agree. A backup console reporting a completed job does not establish that employees can work with the recovered application. Have a person who knows the process confirm that the sample data behaves as expected.

Do not restore over the live customer database during an initial practice exercise. Use a provider-supported test destination and prevent test systems from sending actual invoices, refunds, reminders, or orders. Document any limitation that prevents the test, rather than marking an untested target as achieved.

![Original illustration of a safe recovery exercise comparing known and restored records](media/business-rpo-test.svg)

*Figure 2. The observed recovery point must be established using actual restored test records. AIWiki original diagram, CC BY 4.0.*

## Reconcile what the backup cannot recover

A payment processor may still contain transactions lost from a local point-of-sale system. Booking confirmations or supplier acknowledgments may provide additional evidence. These systems can support manual reconciliation, but their existence does not guarantee a complete or consistent replacement dataset.

Design a procedure that identifies missing orders and prevents duplicate entries when records are re-created. Specify who checks independent statements and who approves corrections. An approved AI assistant can help organize sanitized discrepancy notes, but it must not invent transactions or decide that an uncertain payment occurred.

Keep a list of unresolved items and their source evidence. If the store is open before full reconciliation, tell employees what limitations apply so they do not make commitments based on incomplete records.

## Review the objective and the results

When a test shows that the recoverable copy is six hours old but the objective is one hour, record the missed target. Assign an owner to investigate capture frequency, failures, retention, or restore consistency. Retest after the corrective action. A missed test can be more useful than an unexamined success notification.

NIST SP 800-34 provides contingency planning guidance, including recovery dependencies and business considerations. Its federal scope does not automatically impose a particular backup schedule on a small private company. Use its planning approach while checking any specific industry obligations separately.

Update the worksheet after a change in transaction volume, business systems, service providers, or recovery budget. A usable recovery plan explains which recent work might disappear, how the owner will know, and what evidence establishes the outcome.

## See also

- [Protecting business backups from deletion and ransomware](Protecting-business-backups-from-deletion-and-ransomware.md)
- [Using AI to document backup restoration drills](Using-AI-to-document-backup-restoration-drills.md)

## References

National Institute of Standards and Technology. (n.d.). *[Recovery point objective](https://csrc.nist.gov/glossary/term/recovery_point_objective)*. Computer Security Resource Center glossary.

Swanson, M., Bowen, P., Phillips, A., Gallup, D., & Lynes, D. (2010). *[Contingency planning guide for federal information systems (SP 800-34 Rev. 1)](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)*. National Institute of Standards and Technology.
