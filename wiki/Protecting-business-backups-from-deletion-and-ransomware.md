# Protecting business backups from deletion and ransomware

A backup can appear successful every night and still disappear when the business needs it. An attacker who gains control of an administrator account may be able to erase the same backup copies that person normally manages. A storage retention lock, an offline copy, or a separate backup account can narrow that risk. None of these measures establishes that the saved data is clean or that a restore will succeed.

An *immutable backup* is a version that cannot be altered or deleted for a specified period under the controls of the chosen storage system. The definition needs boundaries. A lock on one cloud bucket does not protect a second export, an unprotected backup account, or an encryption key kept in the compromised system. The CISA StopRansomware Guide recommends protecting offline backups and testing recovery; NIST's contingency-planning guidance treats restoration as an operational procedure that must be practiced.

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Owners, office managers and technology providers |
| Difficulty | Beginner with technical support |
| Tools | Existing backup platform, offline storage or immutable retention |
| Last reviewed | 2026-12-20 |

## Identify which operations must survive

Start with the practical work the business must resume after an outage. A small veterinary practice might need appointment records, patient information, payment reconciliation and the ability to contact clients. These may reside in different systems. A backup of office laptops will not necessarily recover information held inside an externally managed cloud service.

Write down each critical system, its owner, the location of the original data, who manages backups, and how the business would work while recovery is underway. Ask the provider which parts of the service it backs up and what the customer is expected to protect. A contract saying that a service is available is not a complete statement about restoring a mistakenly deleted record.

For each system, agree on the maximum tolerable loss of recent changes and the longest acceptable outage. Those are business choices, not settings an AI assistant should invent. NIST SP 800-34 describes recovery planning in terms of supporting business processes, dependencies and recovery objectives.

![Original diagram showing operations, data and protected backup copies](media/business-backup-recovery-inventory.svg)

*Figure 1. A backup inventory links essential work with the system and copy needed to restore it. AIWiki original diagram, CC BY 4.0.*

## Understand the difference between a version and a lock

Ordinary versioning keeps earlier copies when a file changes. It helps with accidental edits, but whether an administrator can delete every version depends on the product. A retention lock can prevent removal or replacement of specified protected versions for an enforced interval. An offline backup may be physically or logically disconnected from ordinary production access. These approaches can complement one another.

A retention period must be long enough to cover the time between an unwanted change and its discovery. If corrupt data flows into the backup every night, a seven-day retention window may contain only corrupt versions when the problem is noticed later. A much longer window raises storage costs and may conflict with requirements to remove data. Select the period from actual recovery needs and legal retention obligations.

Ask the provider to demonstrate what happens when an ordinary administrator tries to delete a protected version. Check whether another role can shorten the retention period, permanently remove an account, or delete the keys required to read copies. Some configurations offer different strengths of retention enforcement; product names alone do not prove which controls are active.

## Separate the authority that protects recovery

A business should not assume that the same credential used for daily administration is appropriate for changing backup retention, deleting protected copies or changing encryption keys. Use separate accounts and carefully limited privileges where the platform supports them. Keep recovery procedures and emergency contacts outside the systems likely to be unavailable during an incident.

Multifactor authentication helps protect account access, but it cannot make a backup immutable if the authenticated user has permission to erase every copy. Review which roles can alter retention settings, disable jobs, change destinations, or remove the organization account. Record who can approve such changes and what notification is generated when they occur.

An alert about a failed backup is useful only if somebody receives it and investigates. Assign a responsible person for failed jobs, unexpected changes in backup volume, disabled schedules and new privileged accounts. Include the contact route for weekends, when an unnoticed failure may last several days.

![Original illustration of separate production access and backup-retention authority](media/business-backup-separate-authority.svg)

*Figure 2. Separate responsibilities limit what one compromised administrator account can change. AIWiki original explanatory diagram, CC BY 4.0.*

## Test a recovery with an isolated sample

Use a harmless sample dataset in a separate test environment. First create a small document or database containing known values, then back it up using the same workflow as the business system. Change the original, make another version, and attempt to restore the earlier one. Keep the restored copy away from live operations until the result has been inspected.

Write down how long it took to locate the correct version, identify credentials, retrieve encryption keys, restore data and confirm that records were readable. A completion notice from the backup console does not prove the business application can use the result. Ask an employee who performs the affected work to check a familiar transaction or record.

Where the exercise includes a simulated ransomware scenario, do not run destructive software. Have the provider explain and, in a segregated demonstration, show which backup versions are protected from deletion and which administrative actions would still be possible. The exercise can use staged permission checks and fictional records without introducing malware.

## Use AI to improve the recovery record

An approved AI assistant can help turn sanitized exercise notes into a checklist for the next drill. Supply the sequence of actions, the expected results and any observed problems. Ask the assistant to separate facts from unresolved questions, assign each correction to a named role, and produce a short after-action table. Do not give it passwords, recovery keys, confidential patient records or live backup tokens.

Compare its summary with the original observations. If the notes say only “recovery seemed quick,” the assistant must not invent a duration. If a restore failed, leave it failed until a follow-up test demonstrates otherwise. Store the reviewed checklist with the continuity plan in a location accessible during an outage.

![Original illustration of a backup test and independent evidence review](media/business-backup-isolated-test.svg)

*Figure 3. A safe practice restoration establishes whether a retained copy can actually support work. AIWiki original explanatory diagram, CC BY 4.0.*

## What to ask the technology provider

Request written answers about backup scope, copy location, retention duration, the roles that can delete copies, encryption-key recovery, monitoring, costs and test frequency. Ask for one recent restore record, with sensitive customer information removed. Identify whether additional storage or retrieval charges would apply during a large recovery.

A small business needs a procedure someone can follow while the usual administrator is absent. Keep an offline copy of contacts and the sequence needed to regain access. Review the plan after migrations, software replacements or substantial changes in business processes. A tested, appropriately protected backup is evidence of recoverability; a dashboard icon alone is not.

## See also

- [Using AI to document backup restoration drills](Using-AI-to-document-backup-restoration-drills.md)
- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)

## References

Cybersecurity and Infrastructure Security Agency. (2023, updated 2025). *[StopRansomware guide](https://www.cisa.gov/stopransomware/ransomware-guide)*.

National Institute of Standards and Technology. (2010). *[Contingency planning guide for federal information systems (SP 800-34 Rev. 1)](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)*.
