# Classifying business records before sharing them with AI

A business may use an AI assistant to summarize a shift report but decide that the same service must never receive customer payment details. That decision depends on the information being shared, the consequences of a mistake, and the controls available in the chosen product. A usable classification system connects those facts to a short set of handling rules.

The labels in this guide are examples for a small business, not legal categories. An owner should adapt them to contracts, local privacy law, insurance requirements, and the systems already used by staff. The method draws from the confidentiality, integrity, and availability distinctions in NIST FIPS 199, a federal standard whose principles can inform private organizations without automatically becoming their compliance obligations (NIST, 2004).

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Owners, managers, staff responsible for documents |
| Difficulty | Beginner |
| Tools | Existing shared folders, spreadsheet, approved AI service |
| Last reviewed | 2026-12-20 |

## Begin with the decision the record supports

Start with five real document types, not a complete inventory. A small shop might select a public menu, a supplier price list, staff schedules, customer repair notes, and payment instructions. For each, record who owns the information, where it resides, who may use it, and why another service might need it. This creates a manageable first pass that staff can check against their actual work.

A file name is insufficient evidence of sensitivity. A document called “store-hours.xlsx” might contain only opening times or might embed employee availability and phone numbers on a hidden tab. Inspect the content before assigning a handling rule. Include copies sent through email, exported spreadsheets, old attachments, and backups. A record kept in three places has three opportunities for unauthorized disclosure or change.

Assign a responsible person to approve exceptions. A folder administrator can set access permissions, but the person who understands the business purpose should decide whether an outside tool needs a field. In a very small firm the owner may hold both roles; the decision still deserves a dated record.

![Original figure showing how a business record moves from identification to handling](media/business-record-classification-steps.svg)

*Figure 1. Identify the document, assess harm, assign a handling rule, and check copies. AIWiki original explanatory illustration, CC BY 4.0.*

## Assess three different kinds of damage

Confidentiality concerns who can see the record. Integrity concerns whether incorrect or altered content could cause harm. Availability concerns whether staff can use the record when they need it. NIST FIPS 199 organizes potential impacts around these three objectives (NIST, 2004). A small business can ask the same questions without adopting the federal impact scale as its own policy.

A public restaurant menu has limited confidentiality needs, but altered allergen information could seriously mislead customers. An unreleased promotional plan may need confidentiality before launch, while a morning packing list may need high availability because deliveries stop without it. Do not assume one label describes every risk.

Write the consequence in ordinary language: “If prices are changed without approval, the checkout system might charge the wrong amount.” The statement is more useful than “critical.” Compare the consequence with a second person's interpretation. If staff disagree, refine the definition or escalate the classification instead of letting the AI assign its own importance.

## Turn labels into actions people can follow

A four-level scheme can be practical when the business defines each level precisely. For example, **public** material may be released after accuracy review. **Internal** material stays in approved business tools. **Confidential** material requires a named purpose, limited access, and an authorized service. **Restricted** material, such as payment credentials, should not enter ordinary conversational AI tools. These names are local conventions; NIST does not mandate this four-level list.

| Example label | Example record | Typical AI handling |
|---|---|---|
| Public | Published shop opening hours | May be used after checking accuracy |
| Internal | Fictional staff training script | Use approved work account |
| Confidential | Named customer repair histories | Remove identifiers or obtain specific authorization |
| Restricted | Banking credentials and account recovery codes | Do not submit to a chatbot |

The table is a starting rule, not permission to disclose information to every provider. Review product account settings, retention terms, access permissions, data location, and applicable contract restrictions. A business-approved service may offer controls that a personal account does not, but product claims need verification against the current plan and agreement.

![Original visual comparing consequences of disclosure, incorrect content, and unavailable records](media/business-record-impact-matrix.svg)

*Figure 2. Confidentiality, integrity, and availability can have different impacts for the same record. AIWiki original diagram; illustrative examples, CC BY 4.0.*

## Make a limited copy for the AI task

Suppose a repair shop wants help grouping repair complaints. It has twenty customer notes containing names, telephone numbers, serial numbers, symptoms, and technician observations. The immediate task is to identify common problem categories, not contact customers. A manager can prepare a working table containing a temporary case code, generic device category, symptom summary, and a date range when useful.

The manager keeps a separate restricted mapping between the temporary codes and original cases. Before sharing, inspect the whole working file, including hidden sheets and metadata. Replace identifying information in free-text comments rather than assuming that deleting a visible name column removes every identifier. A description containing a customer's address remains personal information.

Ask the assistant to organize the fictional or approved sanitized notes by recurring symptom and give a count per category. It must identify ambiguous cases rather than invent missing labels. Compare its counts with the spreadsheet and inspect at least the uncertain examples. The original source remains authoritative; the AI summary is a working aid.

The FTC's business guidance recommends limiting the sensitive information collected and retained, and knowing where it is held. Those are sensible boundaries for designing limited AI inputs as well as traditional document storage (FTC, 2016).

## Follow the document beyond the first upload

A working copy can reappear in a saved chat, shared conversation, exported report, helpdesk ticket, or screenshot. Record which approved account produced the result, where the output is stored, who can open it, and when the temporary copy should be deleted. If a copied result includes confidential details, the output inherits appropriate handling restrictions.

Staff should not use a public link simply because the underlying document is labeled internal. Permissions attach to actual shared files and links. Inspect a sample from an account that should not have access. Confirm that links expire or can be revoked where required, and ensure old exports do not remain in a broadly shared folder.

Review the classification after substantial changes. New fields, merged datasets, different recipients, or moving a workflow to another vendor can alter the consequences of disclosure. A quarterly review may work for stable records; sensitive operational changes deserve review when they happen.

![Original illustration of an authorized source, reduced working copy and protected output](media/business-record-minimum-copy.svg)

*Figure 3. An AI working copy includes only fields required for the authorized task; access to original records remains separate. AIWiki original diagram, CC BY 4.0.*

## Test the rules with one real workflow

Select an existing non-sensitive task and conduct a short trial. First, classify the source record and describe its purpose. Second, prepare a minimum working copy and verify the fields. Third, run the approved AI task. Fourth, check the output and all locations where it was stored. Finally, ask a second employee to follow the procedure using the written instructions alone.

Note every step where the person had to guess about labels, permissions, or deletion. Revise those instructions before expanding to more record types. The practical result is not a colorful inventory but a repeatable answer to three questions: can this information be shared, with which service, and under whose approval?

## See also

- [Deciding what business information can enter an AI service](Deciding-what-business-data-to-share-with-AI.md)
- [Using fictional customer records to test AI workflows](Using-fictional-customer-records-to-test-AI-workflows.md)

## References

Federal Trade Commission. (2016). *[Protecting personal information: A guide for business](https://www.ftc.gov/business-guidance/resources/protecting-personal-information-guide-business)*.

National Institute of Standards and Technology. (2004). *[Standards for security categorization of federal information and information systems (FIPS 199)](https://csrc.nist.gov/pubs/fips/199/final)*.
