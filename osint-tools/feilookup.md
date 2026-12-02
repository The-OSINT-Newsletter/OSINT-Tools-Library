---
description: >-
  Tool Description : A web-based research tool for investigating companies and
  manufacturers associated with the US Food and Drug Administration (FDA).
---

# FEILookup

| **FEILookup**    | **Quick Overview**                                                                                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| URL              | [https://feilookup.com/](https://feilookup.com/)                                                                                                                         |
| What it does     | Searches device registrations and provides facility-level context for historical import refusals.                                                                        |
| How to use it    | Enter a legal name or FEI, compare facility addresses, then check the relevant source record.                                                                            |
| Cost             | Free public lookup and guides. A prepared historical data pack is sold separately.                                                                                       |
| Account required | No account is required for the public lookup or guides.                                                                                                                  |
| Cookies          | Google Analytics 4 (GA4) analytics cookies.                                                                                                                              |
| Ownership        | Independent project maintained by sens chen in China.                                                                                                                    |
| Use in Reporting | Useful for documenting manufacturer identifiers, historical FDA import refusals, regulatory warning-letter references, recall records and potential supply-chain risks.  |

### What does FEILookup do?

FEILookup queries openFDA device registration and listing data by legal name or establishment identifier (FEI).&#x20;

A separate historical collection groups refused entry lines by the manufacturer FEI, recorded in the FDA archive. Public profiles, charge references and guides explain how those records were counted.

**The lowdown:** It’s a specialist OSINT and regulatory due-diligence resource that’s particularly useful when investigating overseas suppliers, manufacturers, and businesses that export products into the US.

### How to Use:

**1. Type your target e.g. ‘Medtronic’ into the public device registration search.**

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.02.59.png" alt="" height="127" width="602">

**2. Compare the names, locations and FEIs returned. Select the facility matching your source.**

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.03.32.png" alt="" height="276" width="602">

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.03.38.png" alt="" height="365" width="602">

**3. For refusal research, follow the import refusal guide to check the entry line, manufacturer FEI, date and cited charges against the FDA archive.**

### Cost

* [ ] Free
* [x] Partially Free
* [ ] Paid

Public search, selected profiles and guides are free. The prepared historical spreadsheet and CSV compilation is listed at $39 for a one-time purchase. FDA provides the underlying public data for free.

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

### Cookies:&#x20;

The site uses Google Analytics 4 (GA4) first-party analytics cookies.

### Use in Reporting

FEILookup can be used to support reports involving:

* Company identification: Establishing a manufacturer's FDA Establishment Identifier and associated registration information.
* Supply-chain investigations: Identifying overseas suppliers and examining their historical FDA import refusal records.
* Regulatory compliance: Documenting historical FDA refusal reasons and associated statutory charge codes.
* Corporate due diligence: Identifying potential regulatory concerns associated with manufacturers and suppliers.
* Product investigations: Examining product categories associated with particular manufacturers.
* Supporting evidence: Providing leads for further investigation using official FDA databases.

A reporter can check whether several charges in the FDA archive refer to the same refused entry line before publishing a count. This publisher-provided walkthrough explains the method: [https://feilookup.com/guides/how-to-read-an-fda-import-refusal-report](https://feilookup.com/guides/how-to-read-an-fda-import-refusal-report)&#x20;

| **Capabilities**                                                                               | **Limitations**                                                                                                       |
| ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Search device registrations by legal name or FEI.                                              | Registration search covers medical devices and returns a limited set of matches.                                      |
| Compare establishment identifiers and locations.                                               | The refusal snapshot covers November 2021 through October 2026.                                                       |
| Explore selected historical refusal profiles and follow charge references back to FDA sources. | Counts refer to refused entry lines. Current compliance and the share of shipments refused require separate evidence. |
| Filter records by industry, district and charge code.                                          | Coverage depends on the underlying source datasets and their publication dates.                                       |

### Summary

FEILookup is a useful specialist OSINT resource for investigating manufacturers, overseas suppliers, and businesses involved in regulated industries, and is most useful early in a supplier investigation, when the first question is which facility an FDA record identifies.&#x20;

**Note:** It should be used alongside official FDA databases rather than as a standalone verification source.&#x20;

### Ownership

FEILookup is an independent project maintained by sens chen in China. I am submitting the tool as its maintainer. The project offers a paid historical data compilation alongside its free public resources.

### Ethical Considerations

• Confirm the legal name, site address and FEI before attributing a record.

• Date historical findings and distinguish a refused entry line from a finding about an entire company.

• Verify claims against the FDA source and avoid publishing unrelated personal details.

### Related Tools:

• openFDA Device Registration & Listing

• FDA Import Refusal Report

#### Sources

[https://feilookup.com/](https://feilookup.com/)&#x20;

[https://open.fda.gov/apis/device/registrationlisting/](https://open.fda.gov/apis/device/registrationlisting/)&#x20;

[https://www.accessdata.fda.gov/scripts/ImportRefusals/](https://www.accessdata.fda.gov/scripts/ImportRefusals/)&#x20;

[https://feilookup.com/sources](https://feilookup.com/sources)&#x20;

[https://feilookup.com/privacy](https://feilookup.com/privacy)&#x20;



_With thanks to sens chen for submitting this tool to the OSINT Tool Library._
