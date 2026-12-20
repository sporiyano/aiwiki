# Monitoring business domains for unexpected website certificates

A website certificate helps browsers confirm the destination of a secure connection. Most small businesses depend on certificates managed by a hosting provider and never request one manually. Certificate Transparency (CT) logs provide visibility into newly issued public certificates, including some that a domain owner did not expect. Monitoring these records can prompt an investigation before an unfamiliar certificate is forgotten.

The Certificate Transparency project describes append-only public logs and independent monitors. An entry proves that certificate information was recorded; it does not by itself prove a compromise or show which websites someone visited. Treat the alert as a question to investigate against an inventory of approved systems, not a conclusion about criminal activity.

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Website owners and their managed IT suppliers |
| Difficulty | Beginner with provider support |
| Tools | Domain register and CT monitoring service |
| Last reviewed | 2026-12-20 |

## Inventory the domains and suppliers

List your primary website address, shop subdomains, customer portals, email domains and older names that still redirect visitors. For each, identify the domain registrar, DNS manager, hosting company, certificate issuer if known and the staff member accountable for changes. Store the register where the appropriate administrators can reach it during an outage.

Ask the hosting provider which certificates it expects to issue automatically and whether a managed service may produce certificates for several domains at once. A certificate renewal can appear surprising if the owner does not know the provider's process. A wildcard certificate can cover multiple subdomains, while a certificate for one narrow hostname may represent an entirely separate application.

Include certificates associated with outsourced appointment and e-commerce services. Those vendors may control the technical steps while your business still controls the name customers recognize. The inventory should say who is allowed to request changes and who will provide authoritative answers when an unexpected record appears.

## Understand the CT evidence

A CT log contains information about publicly trusted certificates submitted to it. Its append-only design makes it possible to audit the recorded sequence. Monitoring services search relevant entries and notify an owner when they find a matching name. The entry can help identify an issuer and a certificate's domain names, but it does not establish who requested the certificate or how it was later used.

A legitimate hosting migration might create several records within a short period. An unfamiliar issuing authority could also reflect an authorized platform change. Ask whether the certificate corresponds to a documented change before alleging unauthorized issuance. Preserve the record identifier and observation time, since an alert email alone may omit important details.

A certificate that appears in the log is not equivalent to an encrypted website session. CT monitors do not verify every page, detect all phishing domains or prove that website content is safe. Public logs also do not provide a complete inventory of certificates issued inside private corporate trust systems.

![Original illustration of how a domain owner compares CT entries against an approved inventory](media/business-certificate-issuance-monitor.svg)

*Figure 1. CT provides issuance evidence for review against authorized domain and provider records. AIWiki original explanatory diagram, CC BY 4.0.*

## Arrange monitoring with a practical response owner

Choose a CT search or monitoring service whose documentation explains its coverage, delays and notification behavior. Monitoring public records ordinarily does not require a registrar password or access to private signing keys. A service demanding those credentials for simple public observation should be examined carefully before use.

Deliver alerts to a monitored business mailbox with a named owner and backup. A small organization should not depend on one employee checking messages during holidays. Distinguish routine expected renewals from entries that require prompt review, and agree how to contact the managed IT supplier when the first responder is unavailable.

Record an expected certificate by domain names, service provider, renewal process and any related change ticket. Avoid saving private keys in the inventory. Review the list after website migrations, registrar changes and new services, since accurate expectations are needed to distinguish routine events from unexplained ones.

## Investigate one unfamiliar record

Consider a fictional florist that receives an alert for an old subdomain. The owner first checks the domain register and current hosting provider. Next, staff examine planned changes and ask the trusted technical contact whether a certificate was automatically issued during a migration. That inquiry should use an established contact route, not a telephone number supplied in a suspicious message.

If no authorized party can explain the certificate, preserve the entry and contact the certificate issuer through official support channels. Ask what validation process was used and what revocation or replacement procedure may be relevant. An issuer's answer may take time; do not present suspicion as a confirmed compromise while the facts are unresolved.

The administrator may also review domain account sign-ins and DNS change records for unexplained activity. These checks can reveal relevant context, but an unfamiliar CT entry alone does not prove that any such account was accessed. Document observed facts, the provider's statements, the responsible reviewer and actions actually completed.

![Original illustration of the review and escalation path for an unfamiliar certificate](media/business-certificate-alert-investigation.svg)

*Figure 2. Verify against inventory and approved changes before escalating an unfamiliar issuance record. AIWiki original illustration, CC BY 4.0.*

## Understand what CT cannot replace

A properly authenticated HTTPS connection says nothing about whether a merchant's offers are trustworthy or whether the website contains malicious scripts. CT monitoring cannot replace access controls on the registrar account, timely website updates, secure backups or staff awareness of fraudulent email. A scammer can also register a different but convincing-looking name and obtain a legitimate certificate for it.

Monitoring is mainly a way to discover issuance that warrants attention. A record may reach the owner after the certificate has been created. Therefore, a fast alert is useful but is not the same as preventing issuance. Establish in advance who may request certificate revocation, suspend a website, or publish a correction if a real issue is established.

Private services using certificates outside the public web trust system require separate monitoring. Ask your technology provider to maintain internal certificate inventories and renewal reminders where applicable. An empty CT report is not proof that every business certificate is current.

## Test the process during an ordinary renewal

Select one company domain with a known host and enable monitoring. Capture the currently expected certificate details and a reference to the provider's renewal schedule. When a normal renewal occurs, check whether the alert arrived, whether staff found the matching inventory entry, and whether the provider could confirm it.

Keep the exercise nonintrusive. There is no reason to issue test certificates merely to satisfy a checklist, and an AI assistant should never receive domain passwords to perform this demonstration. A conversation-based assistant can group sanitized alert records and suggest missing questions for the provider, but humans must validate explanations and approve any technical changes.

Measure the time required to locate the owner and classify the event, along with the number of unexplained alerts. Use the findings to improve contact information and the change register. For a small business, a working response procedure is more valuable than a large dashboard nobody maintains.

## See also

- [Protecting business backups from deletion and ransomware](Protecting-business-backups-from-deletion-and-ransomware.md)
- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)

## References

Certificate Transparency Project. (n.d.). *[How Certificate Transparency works](https://certificate.transparency.dev/howctworks/)*.

Certificate Transparency Project. (n.d.). *[Monitors](https://certificate.transparency.dev/monitors/)*.