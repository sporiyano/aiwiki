# Prioritizing software updates with an AI-assisted advisory register

A small accounting firm receives three security notices on the same morning. One concerns the browser staff use, another affects a web server managed by an outside provider, and a third describes software that the firm does not own. The manager needs to decide what to check first. An AI assistant can organize verified advisories into a review register, but it cannot establish that a device is vulnerable simply because the product name appears in a notice.

Patch management means identifying available fixes, deciding where they are needed, applying them safely, and confirming that the affected system is actually corrected. NIST SP 800-40 Revision 4 describes planning and operating an enterprise patch management process. Small firms can adapt its inventory, prioritization and verification principles without adopting all of the infrastructure used by large organizations.

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Owners and managers working with IT providers |
| Difficulty | Beginner planning with technical support |
| Tools | Approved software inventory, vendor notices, spreadsheet, AI assistant |
| Last reviewed | 2026-12-20 |

## Start with software the business actually uses

Ask the technology provider for an inventory of the applications, devices and hosted services that support business work. Include employee laptops, point-of-sale equipment, internet-facing websites, routers, booking services and administrative accounts. For each, record the responsible supplier and where to confirm its version or update status.

A notice about a product the business does not own may need only a documented “not applicable” decision. A notice about a vulnerable service exposed to the internet may require urgent attention. The actual decision depends on installed versions, affected configurations, available mitigations and business consequences.

Keep one row per advisory and affected system combination where necessary. If ten devices use the same application, one advisory may create ten implementation tasks. Avoid interpreting a vendor's single product notice as evidence that all ten devices have the same installed build.

## Find trustworthy advisory information

Use the software vendor's official security advisory or the appropriate government vulnerability catalog as the starting point. CISA's Known Exploited Vulnerabilities catalog identifies vulnerabilities with evidence of exploitation in the wild. Its inclusion can inform prioritization, but the catalog alone does not prove that a particular small business is affected.

Record the advisory identifier, affected versions, publisher, publication date, relevant product, and any required preconditions. If a vendor posts a correction or new update, retain the link and note the change. An AI summary should not replace the original advisory when staff are deciding whether to patch a production system.

If the organization uses an AI assistant to summarize advisories, give it a limited extract or verified public source link. Ask it to distinguish confirmed product facts from uncertainty about the business's own environment. Never provide administrator passwords, private network diagrams or customer data merely to classify a public notice.

![Original illustration of an approved advisory register with inventory matching](media/business-patch-advisory-review.svg)

*Figure 1. Match documented product versions with verified advisories before assigning work. AIWiki original diagram with fictional examples; CC BY 4.0.*

## Prioritize with impact and exposure

The highest published severity score is not always the first item a small firm should change. Ask whether the affected feature is enabled, whether an attacker can reach it, whether exploitation is documented, and what the service does for the business. A remotely exploitable issue in an exposed customer portal may be more urgent than an issue in disabled optional software.

Consider a hypothetical bakery with an internet-facing booking website, two office laptops and an unused testing application. The booking system has an actively exploited vulnerability confirmed by its provider. The testing application carries a severe advisory but is not installed. The owner should escalate the booking system's patch decision rather than treat the unused product as an emergency.

Record who can approve temporary downtime and what the business would do if the update breaks a necessary service. Staff may accept a short scheduled outage for a website while requiring a different procedure for a checkout system during business hours. Those operational choices belong to the business owner and the authorized provider.

## Use AI to prepare a review queue

Create a sanitized table with advisory identifier, affected product, installed-version evidence, exposure category, business owner, vendor mitigation and planned action. An assistant can group records by owner or missing evidence. Ask it to flag rows where no installed version is known instead of guessing that every advisory applies.

A useful prompt might say: “Using only these approved advisory facts, produce a review table. Do not infer installed versions. Put unknown applicability in a separate column. Identify which cases require the system owner to confirm exposure. Do not issue commands or change device settings.”

Compare the draft with the source advisories and the inventory. If it mismatches a version range or silently changes a date, correct the register and investigate why. The assistant may help prepare questions but cannot approve an operational risk decision.

## Plan and test an authorized update

Have the responsible provider obtain the patch from its authorized channel and confirm compatibility with the affected version. Identify backup or rollback needs, dependencies, a permitted maintenance window and the person who will confirm that essential services still work.

Use a representative test system where possible, especially for updates affecting accounting, customer communication or other critical workflows. A rollback plan is not automatically available for every update. Ask the vendor whether reversal is supported and how data changes will be handled.

Do not direct a general-purpose chatbot to execute administrator commands on production equipment. If an AI-enabled platform can perform updates, its service permissions and human approval process must be reviewed independently of its written explanations.

![Original illustration of patch testing, deployment and evidence review](media/business-patch-release-check.svg)

*Figure 2. A completion notification is followed by verification of the installed version and business operation. AIWiki original diagram; CC BY 4.0.*

## Verify that the vulnerability was addressed

A patch job that reports “completed” does not establish that the running application is protected. The provider should confirm the installed version, whether the affected service restarted, and that the application behaves correctly. Record the evidence and the date of the check.

Some systems require firmware updates, service restarts or configuration changes in addition to an installer. A managed platform might patch automatically but provide a separate release record. The owner needs sufficient evidence to distinguish a completed deployment from a pending or failed change.

When a vulnerability cannot be patched promptly, assign a named owner to the exception. Record the compensating safeguards, operational consequence, next review date and who accepted the residual risk. A silent “deferred” label is not an adequate replacement for a decision.

## Maintain the register after the emergency

Review outstanding advisories and software changes regularly. Remove duplicate entries only after linking them to the same underlying product and system. Retain historical evidence showing what was done, when, and by whom; an incident may require reconstructing which version was running earlier.

A monthly review can identify unsupported software, abandoned integrations and recurring patch failures. Emergency advisories require a separate escalation route rather than waiting for the next calendar review. NIST SP 1800-31 provides additional practices for improving enterprise patching with existing tools and processes.

An AI assistant can prepare a summary of open items, but the source inventory, vendor advisories and deployment results remain authoritative. The useful output is a register in which every important update has a specific owner, decision, action and observed outcome.

## See also

- [Protecting business backups from deletion and ransomware](Protecting-business-backups-from-deletion-and-ransomware.md)
- [Limiting AI access to business systems](Limiting-AI-access-to-business-systems.md)

## References

Cybersecurity and Infrastructure Security Agency. (n.d.). *[Known exploited vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)*.

National Institute of Standards and Technology. (2022). *[Guide to enterprise patch management planning: Preventive maintenance for technology (SP 800-40 Rev. 4)](https://doi.org/10.6028/NIST.SP.800-40r4)*.

National Institute of Standards and Technology. (2022). *[Improving enterprise patching for general IT systems (SP 1800-31)](https://doi.org/10.6028/NIST.SP.1800-31)*.
