# Checking business email authentication before AI-assisted outreach

A company can use an AI assistant to prepare a customer update, but the message still leaves through an email system. If that system is not authorized to send for the company's domain, recipients may reject the message or treat it as suspicious. Polished AI-generated copy cannot compensate for incorrect mail-domain configuration.

Small businesses often send messages from several services: employee mailboxes, booking platforms, payment processors, online stores and newsletter providers. Each sender must be identified before changing authentication. The Federal Trade Commission recommends that businesses ask their providers about SPF, DKIM and DMARC, the mechanisms used to detect abuse of sending domains.

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Owners and business email administrators |
| Difficulty | Beginner planning, with provider support |
| Tools | Domain DNS dashboard and email provider settings |
| Last reviewed | 2026-12-20 |

## Find every legitimate sending service

Create an inventory before editing DNS records. Record the supplier responsible for ordinary staff messages, automated invoices, appointment notices, marketing mail, receipts and website contact responses. Ask each supplier which domain appears in the visible From address and whether its signing domain can align with yours.

A fitness studio might use a hosted mailbox for staff replies, a booking service for reminders and a payment service for receipts. Removing a sender from the configuration before checking this inventory could prevent legitimate messages from arriving. Include rarely used accounts and old websites that might still generate notifications.

For each service, capture the person responsible, the business function, where its settings are managed and a working test recipient under your control. Identify what should happen if it stops sending. An online ordering system may need a fallback for order confirmations, whereas a marketing campaign can often be paused safely.

## Understand three separate mechanisms

**SPF**, Sender Policy Framework, permits a domain owner to identify the sending hosts authorized for a particular email envelope identity. It does not independently prove that the visible From address belongs to that domain. RFC 7208 defines its behavior and limits.

**DKIM**, DomainKeys Identified Mail, adds a signature associated with a signing domain. Receiving systems use a public DNS key to check that signature. Successful verification does not guarantee that an email is honest or safe. It also does not encrypt the message for confidentiality. RFC 6376 defines the signing mechanism.

**DMARC** compares the identities authenticated through SPF or DKIM with the domain visible in the From header. A pass needs at least one successful and appropriately aligned authentication path. RFC 9989, published in May 2026, replaced the earlier RFC 7489 as the main technical specification. A message can pass DMARC while containing fraudulent instructions from a compromised but legitimate account.

![Original schematic comparing the authentication paths for a business domain](media/business-email-authentication-paths.svg)

*Figure 1. SPF and DKIM provide different mechanisms, and DMARC evaluates domain alignment. AIWiki original diagram, CC BY 4.0.*

## Ask providers for the actual records

Open the domain management system and check that you control the correct domain. Follow the current configuration instructions issued by the particular mail provider. One vendor may require enabling DKIM signing before displaying the public records; another may generate different DNS values for each domain. Copying values from another business could break mail or create an unintended authorization.

Record the old setting, proposed change, affected providers, change owner and recovery procedure before editing. Ask your provider to verify the syntax and public DNS visibility. Changes may be cached by different receiving systems for different periods. A successful save in the DNS dashboard does not guarantee that every recipient has seen the new configuration.

Avoid making a strict DMARC enforcement change until the inventory and initial reports have been examined. A previously overlooked sender, mailing-list modification or forwarding service can cause unexpected failures. The owner should understand those effects and decide the policy deliberately, using measured results.

Do not paste email account passwords, administrator tokens or private signing keys into an AI conversation. Public DKIM records may be published in DNS through the provider's prescribed process, while the private signing key must remain protected by the sender.

## Test each stream, not just one mailbox

Send authorized test messages from every legitimate service to mailboxes you control. Inspect authentication results through the receiving provider's header or diagnostic interface and record the sending service, visible From domain, SPF result, DKIM result and DMARC result. Also check whether the complete expected content arrived.

A passing result at one destination does not prove universal delivery. Different mail services apply different filtering rules. Test more than one receiver where practical, and capture exact errors when messages fail. Include both ordinary replies and automated messages, because a company may have configured its staff mail correctly while forgetting its booking platform.

In a fictional scenario, the staff mailbox passes all checks but the booking system's reminders fail DMARC. Ask the booking vendor which domain it signs with and whether it supports authenticated sending from the studio's domain. Fix the sender's configuration or use its documented domain rather than weakening every business message to accommodate one problem.

![Original illustration of tests from distinct business senders](media/business-email-authentication-tests.svg)

*Figure 2. Each permitted sending application should be checked independently against receiver results. AIWiki original illustration, CC BY 4.0.*

## Handle failures without disrupting customers

If customer notices suddenly fail, identify whether the problem began with a DNS change, a service migration or altered signing settings. Restore the last verified configuration when the provider recommends doing so, and retain the recorded error for diagnosis. Do not edit several unrelated records at once; that makes it harder to determine which change caused the failure.

If an external provider cannot support authenticated sending for the business domain, ask whether sending from its own documented domain is acceptable. Consider how recipients will recognize legitimate messages. A familiar display name can be imitated, so warn staff not to treat appearance alone as proof of origin.

Document the recovery owner and an escalation contact at each email supplier. Small companies should be able to stop a failed campaign and continue essential customer communication through an already approved channel. Recheck the configuration after a fix instead of assuming the absence of complaints means delivery succeeded.

## Keep AI-generated campaigns under ordinary controls

AI can draft email text and organize sanitized troubleshooting notes, but it should not add DNS records, approve bulk mailing or infer that a failed check proves criminal activity. Ask the assistant to summarize observed delivery errors with a separate column for unresolved questions. An administrator then checks the original logs.

Authentication also does not establish permission to market to a recipient. Consent, accurate sender identity, unsubscribe handling and applicable privacy requirements require separate attention. A message may be technically authenticated while violating a business's own customer communication rules.

Review the sender inventory when adding a new AI customer service tool, switching booking software or replacing a marketing platform. Retire stale permissions only after the replacement service has been tested. Keep the inventory accessible to the person who will troubleshoot the next change.

## See also

- [Handling suspicious email reports in Microsoft 365](Handling-suspicious-email-reports-in-Microsoft-365.md)
- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)

## References

Federal Trade Commission. (2019). *[Cybersecurity for small business: Email authentication](https://www.ftc.gov/business-guidance/blog/2019/02/cybersecurity-small-business-email-authentication)*.

Internet Engineering Task Force. (2011). *[DomainKeys Identified Mail (DKIM) signatures (RFC 6376)](https://www.rfc-editor.org/info/rfc6376/)*.

Internet Engineering Task Force. (2014). *[Sender Policy Framework (SPF) for authorizing use of domains in email (RFC 7208)](https://www.rfc-editor.org/info/rfc7208/)*.

Internet Engineering Task Force. (2026). *[Domain-based Message Authentication, Reporting, and Conformance (DMARC) (RFC 9989)](https://www.rfc-editor.org/info/rfc9989/)*.