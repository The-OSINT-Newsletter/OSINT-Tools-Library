---
description: >-
  Tool Description :  A browser-based workspace that reduces repeated username &
  email account checks and keeps candidate profiles, source links, &
  inconclusive results together for manual verification.
---

# Discover Profile

| **Discover Profile** | **Quick Overview**                                                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL                  | [https://discoverprofile.tools/](https://discoverprofile.tools/)                                                                                        |
| What it does         | Finds candidate public accounts by username and account-registration signals by email, with source links and a categorised response log.                |
| How to use it        | Enter an exact username or full email, choose Privacy Mode if needed, start the scan, then verify results at their original sources.                    |
| Cost                 | Free web interface.                                                                                                                                     |
| Account required     | No.                                                                                                                                                     |
| Cookies              | Several cookies associated with Google Analytics, Google's advertising and consent infrastructure, and the website's own browser identification system. |
| Ownership            | LIjksw / Discover Profile; independent operator based in Canada.                                                                                        |
| Use in Reporting     | Identifying potential online accounts and generating investigative leads.                                                                               |

### What does Discover Profile do?

Discover Profile is a browser interface for public-source account research. It accepts one exact username or complete email address and organizes returned source responses into candidate-match cards and a categorized log. The methodology currently lists 2,539 configured username checks in 17 categories and 220 configured email-service checks in 20 categories (reviewed 8 November 2026); these are configured checks, not guaranteed successful detections.

Username results can include public profile routes and available names, aliases, email addresses, or other source metadata. Email results are service-specific registration signals and may have no direct profile URL. The interface separates positive, negative, unknown, skipped, and error states, exposes returned fields and reasons, and shows live scan progress. When available, exact-phrase web results and Google Dorks links provide additional research routes. Standard mode can save browser-linked positive results; Privacy Mode skips application search-history writes.&#x20;

**The lowdown:** It’s particularly useful during the early stages of an OSINT investigation when you have a known username or email address and want to identify other online accounts potentially associated with it.&#x20;

### How to Use:

**1. Define a lawful, authorised research question and record where the identifier came from.  Open https://discoverprofile.tools/ for username research or https://discoverprofile.tools/email for email checks.**

<img src="../.gitbook/assets/Pasted image 2026-11-16 11.14.38.png" alt="" height="232" width="602">

<img src="../.gitbook/assets/Pasted image 2026-11-16 11.15.07.png" alt="" height="232" width="602">

**2. Enter the exact handle without @ or a profile URL, or enter one complete email address. (Set Privacy Mode before starting if you want to exclude this run from application history; scan providers still receive the identifier.)**

<img src="../.gitbook/assets/Pasted image 2026-11-16 11.15.25.png" alt="" height="337" width="602">

**3. Select Start scan and follow the category progress. Pause prevents subsequent requests; it does not cancel requests already sent. Then review possible-match cards and expand All returned site rows, reasons, extra details, and returned fields. Keep negative, unknown, skipped, and error responses distinct.**

<img src="../.gitbook/assets/Pasted image 2026-11-16 11.16.12.png" alt="" height="268" width="602">

<img src="../.gitbook/assets/Pasted image 2026-11-16 11.16.19.png" alt="" height="291" width="602">

<img src="../.gitbook/assets/Pasted image 2026-11-16 11.16.24.png" alt="" height="295" width="602">

**4. Open original sources, verify the visible handle and context, and corroborate any proposed link between accounts. Record source URLs, observation times, and unresolved coverage gaps.**

Illustrated walkthrough: [https://discoverprofile.tools/blog/how-to-use-discover-profile](https://discoverprofile.tools/blog/how-to-use-discover-profile)

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

No sign-up required; Google connection is optional. Standard searches create browser-linked history.

### Cookies:&#x20;

Several cookies associated with Google Analytics, Google's advertising and consent infrastructure, and the website's own browser identification system were noted.

The osinttools\_user\_id cookie is particularly noteworthy because it provides a persistent first-party browser identifier that can associate activity with a browser-based user record. This may allow searches to be linked to the same browser across multiple visits.

Additional cookies, including \_ga and \_ga\_EVTZV7L3TN, support Google Analytics tracking and website usage measurement. The FCCDCF and FCNEC cookies are associated with Google's advertising consent infrastructure.

Privacy Mode skips search-history saving but not provider requests.

### Use in Reporting

Discover Profile is useful for:

* The lead-discovery and verification-planning stages of an investigation.
* Locating candidate profiles from a known public handle.
* Reviewing service-registration signals for an authorized email address.
* Identifying public biographies or cross-links to inspect manually.&#x20;

The published illustrated walkthrough demonstrates username cards, email registration signals, raw response fields, and error interpretation: [https://discoverprofile.tools/blog/how-to-use-discover-profile](https://discoverprofile.tools/blog/how-to-use-discover-profile). Its masked examples demonstrate the workflow but they are not an independently documented real-world reporting case. No such case is claimed in this submission.

| **Capabilities**                                                                                                                      | **Limitations**                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Browser-based username and email research without installing a local toolkit.                                                         | A positive response does not establish identity, account ownership, activity, or a relationship between profiles; reused handles can identify unrelated people. |
| Configured coverage of 2,539 username checks across 17 categories and 220 email checks across 20 categories, per current methodology. | False positives, false negatives, renamed/deleted/private accounts, generic pages, and changed platform behavior require source verification.                   |
| Candidate-account cards with source URLs and available platform-specific metadata.                                                    | Shared-server IP reputation, rate limits, CAPTCHAs, regional restrictions, outages, and timeouts can leave checks incomplete.                                   |
| Grouped names, aliases, and discovered email leads from positive username responses.                                                  | Configured coverage is not guaranteed live availability; errors and missing rows are not evidence of absence. Failed API pages are not automatically retried.   |
| Categorized live response logs retaining positive, negative, unknown, skipped, and error states, with reasons and returned fields.    | Email registration signals may not expose usernames or direct profile links and do not verify mailbox delivery or control.                                      |
| Live category progress, pause/continue controls, and restart.                                                                         | Email registration signals may not expose usernames or direct profile links and do not verify mailbox delivery or control.                                      |
| Optional browser-linked history and optional Google account connection.                                                               | Privacy Mode limits application history storage but does not make scans anonymous or prevent provider processing, connection metadata, or page analytics.       |
| Privacy Mode to skip application search-history writes; optional web-search results and inspectable Google Dorks shortcuts.           | <p><br></p>                                                                                                                                                     |

### Summary

Discover Profile is most useful for early-stage account discovery and organizing leads for manual verification. Its browser interface, categorized response log, source links, and separate failure states make cross-site checks easier to review.&#x20;

Its usefulness is limited by shared scanning infrastructure, changing source behavior, and ambiguous identifiers. Email signals can reveal a service relationship without identifying a public profile. Treat results as research leads, corroborate attribution independently, and assess the documented data flows before submitting identifiers.

### Ownership

Operator-provided ownership information: LIjksw / Discover Profile, based in Canada.&#x20;

Public contact: support@discoverprofile.tools.&#x20;

The methodology also directs users to the separate open-source User Scanner project maintained at [https://github.com/kaifcodec/user-scanner](https://github.com/kaifcodec/user-scanner) for local command-line research; ownership of that upstream project is separate from this submission.

### Ethical Considerations

* Research only identifiers and sources within a lawful, authorized scope and a defined public-interest or legitimate research purpose.
* Minimise submitted identifiers, retained personal data, and unnecessary aggregation; protect browser-linked history and research notes.
* Consider provider disclosure before entering an identifier. Privacy Mode does not prevent third-party scanning or all logging.
* Verify original sources and independent evidence before linking accounts or attributing conduct to a person; preserve uncertainty and alternative explanations.
* Respect source restrictions and skipped checks; do not bypass controls or manually trigger recovery notifications to obtain a result.
* Avoid harassment, doxxing, or publishing sensitive account relationships without a proportionate justification; redact unnecessary personal details.

### Related Tools:

* User Scanner
* Sherlock
* Holehe

#### Sources

[https://discoverprofile.tools/](https://discoverprofile.tools/) <br>

_With thanks to LIjksw for submitting this tool to the OSINT Tool Library._
