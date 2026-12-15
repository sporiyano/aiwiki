# Deciding what business information can enter an AI service

| Quick facts | Details |
|---|---|
| Category | Security |
| Audience | Small business owners and staff |
| Difficulty | Beginner |
| Tools | Approved conversational AI; ordinary business applications |
| Cost | Depends on existing service and plan; no paid feature required by the method |
| Last reviewed | 2026-12-15 |

Uploading a document to an AI service gives the service access to the material it needs to process the request. The business must decide whether that access is authorized before sending the file. An employee's ability to open a customer record does not automatically authorize disclosure of that record to an external provider.

The FTC recommends evaluating vendor security and documenting expectations for use, storage and disposal of business information (Federal Trade Commission, n.d.). The NIST generative AI profile also identifies privacy as a distinct area of risk (Autio et al., 2024). A small firm can apply these ideas with a short classification register and an approved service list.

## Classify information before use

| Classification | Example | Default treatment |
|---|---|---|
| Public | Published opening hours | Approved tool may process |
| Internal | Staff procedure without personal data | Check business policy |
| Confidential | Unreleased pricing, customer contract | Specific approval and suitable service |
| Restricted | Password, payment card data, medical record | Do not submit unless specifically authorized under applicable controls |

The classification is a business decision. A customer contract might impose confidentiality requirements beyond a general company policy. Treat mixed documents according to the most sensitive material they contain.

## Prepare a safe working copy

1. Identify the purpose of the request and the fields needed to accomplish it.
2. Check the approved service, account type and its current contractual terms, including retention, use for model improvement, deletion and administrative controls. Ask the responsible owner if these are unclear.
3. Make a separate copy of the input. Remove names, contact details, identifiers, hidden spreadsheet tabs and other unnecessary information. Do not assume replacing a name alone makes a dataset anonymous.
4. Inspect the resulting file and its metadata before uploading. Where possible use a minimal excerpt or synthetic data instead.
5. Start a fresh session in the approved service. Submit only the necessary working copy and verify the output before sharing it.
6. Save approved results in the designated business system and follow the company's retention procedure.

## Example

An independent retailer wants help grouping warranty complaints. The assistant needs issue descriptions and approximate purchase intervals, not full customer names or order addresses. A staff member can prepare a table with complaint codes and generalized descriptions, retain the original customer mapping in the authorized system and check the grouped results locally. The working copy still requires approval if unusual descriptions identify customers.

## Related articles

- [Approval gates for AI workflows](Approval-gates-for-AI-workflows.md)
- [Checking invoice exceptions](Checking-invoice-exceptions-with-AI.md)

## References

Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial intelligence risk management framework: Generative artificial intelligence profile* (NIST AI 600-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.600-1

Federal Trade Commission. (n.d.). *Cybersecurity for small business*. https://www.ftc.gov/business-guidance/small-businesses/cybersecurity
