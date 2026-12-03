---
description: Free browser tool for checking whether a domain is known to provide disposable email addresses and whether it publishes MX records.
---

# BounceNot Disposable Email Checker

| **BounceNot Disposable Email Checker** | **Quick Overview** |
| --- | --- |
| URL | [BounceNot Disposable Email Checker](https://bouncenot.com/disposable-email-checker) |
| What it does | Checks for known disposable-email domains and looks up MX records. |
| How to use it | Enter the domain and select Check. |
| Cost | Free for the standalone browser checker. |
| Account required | No. |
| Cookies | The vendor documents first-party functional cookies and cookie-free page analytics. |
| Ownership | Oddbench. |
| Use in Reporting | Record the domain result and time as a preliminary indicator. |

### What does the tool do?

The checker compares the input's domain and its parent domains with a community-maintained list of disposable email providers. It also checks DNS for MX records. A domain absent from the list could be a disposable provider that the list has yet to capture.

### How to use

1. Open the checker and enter a domain. The page includes example inputs, such as `mailinator.com`.
2. Select **Check** and read the returned classification and mail-server information.
3. Record the domain, result, tool URL, and date if the result is relevant to your report.

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

The standalone checker is free. BounceNot also offers a separate paid bulk verification service.

## Data processing

### Account required

* [ ] Yes
* [x] No

### Cookies

BounceNot's privacy notice describes functional cookies for sessions and form protection, among other purposes. Its public pages use cookieless page-view analytics. The checker accepts a domain by itself, so a full address is unnecessary for this task.

### Use in reporting

Use the result when triaging a domain from an authorized case. Corroborate important findings through independent records.

| **Capabilities** | **Limitations** |
| --- | --- |
| Checks a domain and its parent domains against a list of known providers. | A list can miss new, recently changed, or unlisted providers. |
| Looks up published MX records. | A domain-level result cannot establish whether a specific mailbox exists or who controls it. |

### Summary

The checker can help decide whether a domain warrants further review. Keep the reported claim at the domain level and record when the check was run.

### Ownership

Oddbench builds BounceNot. This entry was submitted by the BounceNot team at Oddbench.

### Ethical considerations

* Prefer the domain alone to avoid sending unnecessary personal information.
* Treat the classification as a lead and verify it independently before acting on it.

### Related tools

* [Email Checker](email-checker.md)

#### Sources

* [Checker and methodology](https://bouncenot.com/disposable-email-checker)
* [BounceNot Privacy Notice](https://bouncenot.com/privacy)
