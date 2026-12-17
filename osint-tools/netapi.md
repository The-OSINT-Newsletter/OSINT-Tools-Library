---
description: >-
  Tool Description : A free domain and reverse IP lookup built on an index of
  registered domains, with daily domain lists, a Top 1M ranking and free
  compromised domain and IP feeds.
---

# NetAPI

| **NetAPI**       | **Quick Overview**                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL              | [https://netapi.com/](https://netapi.com/)                                                                                                                          |
| What it does     | Shows what is known about a domain (nameservers, hosting IP and network, registrar, registration and expiry dates) and lists the other domains hosted on an IPv4 address. |
| How to use it    | Enter a domain into the domain lookup or an IPv4 address into the reverse IP lookup, then pivot from the results to the hosting address, nameservers or registrar.   |
| Cost             | Partially free. Lookups on the website, the Top 1M and the compromised feeds are free. Full domain lists and datasets are paid.                                     |
| Account required | No for the website lookups. A free account gives an API token.                                                                                                      |
| Cookies          | Analytics and advertising cookies (Google, Microsoft, Meta), Cloudflare bot-protection cookies, and a session cookie for signed-in users.                          |
| Ownership        | Operated by CodeRockers LTD, a company registered in Cyprus.                                                                                                        |
| Use in Reporting | Finding co-hosted websites, checking a domain's registration and hosting details, and spotting newly registered look-alike domains.                                |

### What does NetAPI do?

NetAPI collects the registered domains of more than 1,500 domain zones every day, from registry zone files and other sources, and visits the websites to record their hosting details. Its two free lookups are built on that index: the domain lookup returns a domain's nameservers and DNS provider, hosting IP with its country and network, registrar, registration and expiry dates and its rank in the NetAPI Top 1M, and the reverse IP lookup lists the domains hosted on an IPv4 address, most popular first, with each one's registrar and dates.

Both lookups also say whether the domain or IP is in NetAPI's compromised feeds, which are published for free: IP addresses that attacked NetAPI's own honeypot sensors in the last 48 hours, and phishing and malware domains.

**The lowdown:** a quick way to see who hosts a website, what else runs on the same server and when the domain was registered, with an API and daily lists behind it when one lookup is not enough.

### How to Use:

**1. Open the** [**Domain lookup**](https://netapi.com/lookup-domain/) **and enter a domain, or open the** [**Reverse IP lookup**](https://netapi.com/lookup-ip/) **and enter an IPv4 address. No account is needed.**

**2. Review the nameservers, hosting address, registrar and dates of the domain, or the list of domains on the address. Each result links to the next lookup, so a domain leads to its IP and the IP to its neighbours.**

**3. For repeated lookups, a free account gives an API token for the JSON API and the MCP server for AI assistants.**

### Cost

* [ ] Free
* [x] Partially Free
* [ ] Paid

The website lookups, the NetAPI Top 1M, the most visited websites of each country and the compromised domain and IP feeds are free. The reverse IP lookup shows the first 100 domains of an address for free and up to 1,000 with a plan. Full lists and datasets of all, newly registered and deleted domains of a zone, by DNS provider or by registrar are paid.

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

No for the website lookups and the free feeds. A free account gives an API token with daily limits.

### Cookies:&#x20;

Google Analytics cookies to measure site usage, advertising cookies (Google Ads, Microsoft Advertising, Meta) to measure campaigns, Cloudflare bot-protection cookies, and a session cookie when a user signs in. The privacy policy lists them by category.

### Use in Reporting

NetAPI can support reporting by helping investigators:

* Find other websites hosted on the same IP address.
* Check when a domain was registered, when it expires and with which registrar.
* Identify the hosting network and DNS provider of a domain.
* Check a domain or IP against a compromised domain and IP feed.
* Find newly registered domains that contain a brand name.

| **Capabilities**                                       | **Limitations**                                                          |
| ------------------------------------------------------ | ------------------------------------------------------------------------ |
| Domain lookup: nameservers, hosting, registrar, dates. | No DNS history and no subdomain enumeration.                             |
| Reverse IP lookup of IPv4 addresses.                   | IPv4 only; shared hosting and CDNs put unrelated sites on one address.   |
| Free compromised domain and IP feeds (CC BY 4.0).      | The reverse IP lookup shows up to 1,000 domains of an address.           |
| Daily lists of new and deleted domains per zone.       | Full domain lists and datasets require a paid plan.                      |
| JSON API and MCP server for automation.                | Registration dates are only available where the registry publishes them. |

### Summary

NetAPI is a practical starting point for domain and hosting questions: one lookup shows who hosts a site and how it is registered, and the reverse IP lookup shows what shares its server. Like any hosting-based pivot, shared hosting and CDNs mean co-hosted domains need checking before they are treated as connected.

### Ownership

[NetAPI](https://netapi.com/) is operated by CodeRockers LTD, a company registered in Cyprus (European Union).

### Ethical Considerations

* Respect privacy and legal boundaries.
* Verify findings before publication.
* Do not assume that domains on one IP address share an owner.
* Treat a listing in a compromised feed as a lead, not as proof.

### Related Tools:

* [Host.io](host.io.md)
* [DNS Dumpster](dns-dumpster.md)
* [WHOIS API](whois-api.md)
* ViewDNS

#### Sources

[https://netapi.com/](https://netapi.com/)&#x20;

[https://netapi.com/lookup-domain/](https://netapi.com/lookup-domain/)&#x20;

[https://netapi.com/lookup-ip/](https://netapi.com/lookup-ip/)&#x20;

[https://netapi.com/help/api/](https://netapi.com/help/api/)&#x20;

[https://netapi.com/privacy/](https://netapi.com/privacy/)&#x20;
