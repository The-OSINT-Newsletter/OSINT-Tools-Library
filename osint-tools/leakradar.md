---
description: >-
  Tool Description : A search engine for leaked credentials that indexes
  infostealer logs, combolists, raw leak files & dark web forum posts.
---

# LeakRadar

| LeakRadar        | Quick Overview                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| URL              | [https://leakradar.io/en](https://leakradar.io/en)                                                                                         |
| What it does     | Searches leaked credentials by email address, username or domain across stealer logs, combolists, raw leak files and dark web forum posts. |
| How to use it    | Create an account, enter an email address, a username or a domain, then review the results, which stay masked until unlocked.              |
| Cost             | Partially Free.                                                                                                                            |
| Account required | Yes for searching. Public domain report pages can be read without an account.                                                              |
| Cookies          | A mixture of first-party cookies belonging to LeakRadar and third-party cookies belonging to Google.                                       |
| Ownership        | Owned and operated by Radar Forge SASU, a privately held company based in Paris, France.                                                   |
| Use in Reporting | Useful for identifying exposed email addresses, compromised credentials and potential infostealer-related exposures.                       |

### What does LeakRadar is?

LeakRadar is a search engine for leaked credentials. It indexes four kinds of sources: infostealer logs (credentials captured on infected devices), combolists, raw leak files, and posts from dark web forums.

**Key features:**

* Search by email address or username.
* Search by domain, with results sorted into employees, third parties and customers.
* Advanced search with boolean operators, wildcards and field filters.
* Raw search: full-text search inside the leak files themselves.
* Dark web search across forum posts.
* Monitoring of email addresses, domains or keywords, with alerts by email, Slack, Discord, Telegram or webhook.
* Exports in CSV, TXT or JSON, a REST API and a Python client.

**The lowdown:** Results are masked by default. A free account shows that exposure exists and how much; reading the full credentials requires a paid plan.

### How to Use:

**1. Create an account then choose a search type: email or username, domain, advanced, raw files, or dark web.**

<img src="../.gitbook/assets/Pasted image 2026-11-23 11.07.18.png" alt="" height="427" width="247">

**2. Enter the term. (For a domain, results are grouped into employees, third parties and customers.)**



<img src="../.gitbook/assets/Pasted image 2026-11-23 11.07.49.png" alt="" height="304" width="602">

**3. Review the masked results: the service concerned, the source type, and the number of matches are visible.**

<img src="../.gitbook/assets/Pasted image 2026-11-23 11.09.24.png" alt="" height="287" width="602">

**4. To read full records, unlock them with points (paid plans), one by one or in bulk.**

Optionally add the domain or address to monitoring to be alerted when new matching credentials are indexed.

### Cost

* [ ] Free
* [x] Partially Free
* [ ] Paid

Searching is free with masked results. Unlocking, monitoring, exports and the API require a paid plan.

## Data Processing

### Account Required:

* [x] Yes
* [x] No

Yes for searching. Public domain report pages can be read without an account.

### Cookies:&#x20;

LeakRadar uses several first-party cookies, including lr\_consent\_prod, lr\_visitor\_prod and NEXT\_LOCALE. These support cookie-consent management, visitor identification and language preferences.

The browser capture also identified Google cookies (NID, SAPISID, SID and SSID) associated with .google.co.uk. These are generally used for Google preferences, authentication, session management and security.

### Use in Reporting

LeakRadar can be used to:

* Establish whether an email address, a username or a domain appears in stealer logs, combolists or leaked files.
* Assess the exposure of an organisation from its domain, separating employee accounts, third-party accounts and customer accounts.
* Identify which services are concerned by the exposed accounts of an organisation.
* Find the leak file or forum post in which a piece of data appears.
* Follow new exposure over time through monitoring alerts.

| **Capabilities**                                                                   | **Limitations**                                                                                                                    |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Search by email address, username or domain.                                       | Results are masked on a free account; full records require a paid plan.                                                            |
| Domain results sorted into employees, third parties and customers.                 | An account is required to search.                                                                                                  |
| Coverage of infostealer logs, combolists, raw leak files and dark web forum posts. | Leaked data can be outdated, incomplete or wrong, and must be verified.                                                            |
| Advanced search with boolean operators, wildcards and field filters.               | A credential in a stealer log shows that a device was infected at some point; it does not prove a breach of the service concerned. |
| Full-text search inside raw leak files.                                            | Linking a record to a real person requires corroboration from other sources.                                                       |
| Monitoring with alerts by email, Slack, Discord, Telegram or webhook.              | The API is available on paid plans only.                                                                                           |
| Exports (CSV, TXT, JSON), REST API, Python client                                  | <p><br></p>                                                                                                                        |

### Summary

LeakRadar is a credential-exposure search engine centred on infostealer logs. Its strong points are domain-level search with results sorted by type of account, full-text search in raw leak files, and monitoring. Its main drawback for occasional users is that full records are behind a paid plan, and that an account is needed to search.&#x20;

It’s most useful in the collection and analysis stages of the OSINT workflow, when assessing the exposure of a person or an organisation.

### Ownership

LeakRadar (leakradar.io) is owned and operated by Radar Forge SASU, a privately held French company based in Paris, France (60 rue François 1er, 75008 Paris). The service is hosted in the European Union and operated under the GDPR.

### Ethical Considerations

* Only search domains and accounts you are authorised to assess.
* Never use exposed credentials to access an account or a system.
* Handle leaked personal data in line with the law of your jurisdiction (GDPR in the EU) and keep only what the investigation needs.
* Verify findings before reporting: leaked data can be outdated or misattributed.
* Avoid publishing credentials or personal data of individuals; report exposure in aggregate where possible.
* Consider the harm to the people concerned before sharing any result.

### Related Tools:

* [Have I Been Pwned](have-i-been-pwned.md)
* [OSINT Industries](osint-industries.md)
* DeHashed
* [Intelligence X](intelligencex.md)
* LeakCheck
* Hudson Rock

#### Sources

[https://leakradar.io/en](https://leakradar.io/en)&#x20;

[https://leakradar.io/en#pricing-plans](https://leakradar.io/en#pricing-plans)&#x20;

[https://leakradar.io/en/privacy](https://leakradar.io/en/privacy)&#x20;

[https://leakradar.io/en/cookies](https://leakradar.io/en/cookies)&#x20;

[https://leakradar.io/en/trust](https://leakradar.io/en/trust)&#x20;

[https://docs.leakradar.io](https://docs.leakradar.io)&#x20;

[https://pypi.org/project/leakradar/](https://pypi.org/project/leakradar/) <br>

_With thanks to the LeakRadar Team for submitting this tool to the OSINT Tool Library._&#x20;
