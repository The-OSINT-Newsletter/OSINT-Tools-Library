---
description: >-
  Tool Description : A free internet intelligence and threat monitoring platform
  that provides insights into global internet traffic, cybersecurity threats,
  network performance, DNS activity, and more.
---

# Cloudlfare Radar

| **Cloudflare Radar** | **Quick Overview**                                                                                                                                                    |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL                  | [https://radar.cloudflare.com/](https://radar.cloudflare.com/)                                                                                                        |
| What it does         | Provides global internet traffic statistics, cybersecurity threat intelligence, DNS and domain information, network performance data, and internet outage monitoring. |
| How to use it        | Explore the Radar dashboard and use its search and investigation features to examine domains, IP addresses, autonomous systems (ASNs), URLs and internet trends.      |
| Cost                 | Free for the public Radar platform.                                                                                                                                   |
| Account required     | No for general public dashboard access. Yes for certain API functionality or other Cloudflare services.                                                               |
| Cookies              | A Cloudflare Bot Management cookie.                                                                                                                                   |
| Ownership            | Operated by Cloudflare, Inc., an American internet infrastructure and cybersecurity company.                                                                          |
| Use in Reporting     | Supports investigations into suspicious domains, IP addresses, network infrastructure, internet outages, cyber threats and wider online activity trends.              |

### What does Cloudflare Radar do?

Cloudflare Radar provides publicly accessible information about the state of the internet, using data from Cloudflare's global network and other sources.

It allows users to investigate internet traffic patterns, identify reported cybersecurity threats, examine domain and IP-related information, and monitor internet disruptions. Its data can help provide context when researching suspicious websites, potentially malicious infrastructure or unusual online activity.

Radar also provides information on DNS, routing, autonomous systems, internet usage trends and network performance.

**The lowdown:** It’s particularly useful for establishing context around online infrastructure and internet activity.

### How to Use:

**1. Explore the dashboard to view global internet traffic, cybersecurity activity, outages, and technology trends**.

Use the location and date filters, where available, to examine particular countries, regions or time periods.

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.20.41.png" alt="" height="335" width="602">

**2. Enter the URL you wish to examine into the search bar at the top and initiate a scan. Review the resulting report for information about the website's security, performance, technologies, network connections and redirects.**

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.21.21.png" alt="" height="145" width="602">

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.21.32.png" alt="" height="348" width="602">

**3. Where available, download the scan report in HAR or JSON format for further examination.**      &#x20;

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

Free for the public Radar platform. Some related Cloudflare products and API services may have separate pricing or usage limits.

## Data Processing

### Account Required:

* [x] Yes
* [x] No

No for general public dashboard access. Yes for certain API functionality or other Cloudflare services.

### Cookies:&#x20;

A cookie named \_\_cf\_bm was identified during testing. This is a first-party Cloudflare Bot Management cookie used to support the detection and mitigation of automated traffic.

### Use in Reporting

Cloudflare Radar can be used to:

* Investigate domain names and IP addresses to identify associated network and infrastructure information.
* Examine domain categorisation and identify how a website has been classified by Cloudflare.
* Review available passive DNS records to identify historical or associated DNS activity.
* Identify autonomous systems (ASNs) and organisations associated with IP address ranges.
* Examine URL scan reports to identify website redirects, contacted IP addresses, domains and network connections.
* Identify website technologies and other technical characteristics that may assist with infrastructure research.
* Review potential security threats and malicious activity associated with websites or online infrastructure.
* Monitor internet outages and network disruptions that may affect particular countries, regions or service providers.
* Examine global and regional internet traffic trends to provide context for wider investigations.
* Support investigations into phishing, suspicious websites, malicious infrastructure and potential cybercrime activity.

As a real-world example, the UK Home Office's [Country Bulletin Iran: Security Situation, March 2026](https://www.gov.uk/government/publications/iran-country-policy-and-information-notes/country-bulletin-iran-security-situation-march-2026-accessible--2), references Cloudflare Radar when discussing internet connectivity during the conflict in Iran.

Paragraph 1.2.5 refers to a Human Rights Watch article published on 7 March 2026, which used Cloudflare Radar data to report that Iranian internet traffic had dropped by approximately 98%, indicating a near-total internet blackout.

| **Capabilities**                                                                        | **Limitations**                                                                                                                   |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Provides information about domains, IP addresses, URLs and autonomous systems.          | Information available depends on Cloudflare's data sources and coverage.                                                          |
| Offers URL scanning to examine website technologies, redirects and network connections. | A scan represents the website's behaviour at the time of scanning and may not reflect previous or future activity.                |
| Provides passive DNS and domain categorisation information where available.             | Passive DNS records may be incomplete and do not necessarily establish domain ownership.                                          |
| Provides global and regional internet traffic, DNS and cybersecurity trends.            | Much of the wider traffic information is aggregated and does not identify individual internet users.                              |
| Offers free access to Radar data and API functionality.                                 | API data and downloads have licensing conditions; certain advanced features may require additional permissions or authentication. |

### Summary

Cloudflare Radar is a useful OSINT resource for investigating internet infrastructure, domain activity, IP addresses and wider cybersecurity trends. It’s particularly useful after identifying a website or domain during initial research, when you want to investigate its underlying infrastructure and potential security risks.&#x20;

However, the platform should be used as a supporting intelligence source rather than definitive evidence of malicious activity or website ownership. Findings should be corroborated using additional sources, such as WHOIS records, DNS lookup services, certificate transparency logs and independent threat intelligence platforms.

### Ownership

Cloudflare Radar is operated by Cloudflare, Inc., an American internet infrastructure and cybersecurity company.

### Ethical Considerations

* Only use for legitimate research, security investigations and other lawful purposes.
* IP address information should be handled carefully, as an IP address alone does not reliably identify an individual.
* Domain categorisation and threat indicators should be treated as intelligence leads rather than definitive proof of malicious activity.
* URL Scanner reports may be retained by Cloudflare and may be made publicly accessible depending on the scan's visibility settings. Avoid submitting URLs containing passwords, authentication tokens, private documents or other sensitive information.
* Ensure that personal data is handled in accordance with applicable data protection legislation.

### Related Tools:

* SecurityTrails
* [VirusTotal](virustotal.md)
* [URLScan.io](urlscan.md)
* ViewDNS
* [Shodan](shodan.md)

#### Sources

[https://radar.cloudflare.com/](https://radar.cloudflare.com/)&#x20;

[https://developers.cloudflare.com/radar/](https://developers.cloudflare.com/radar/)&#x20;

[https://developers.cloudflare.com/security-center/investigate/investigate-threats/](https://developers.cloudflare.com/security-center/investigate/investigate-threats/)&#x20;

[https://www.cloudflare.com/privacypolicy/](https://www.cloudflare.com/privacypolicy/)&#x20;

[https://www.gov.uk/government/publications/iran-country-policy-and-information-notes/country-bulletin-iran-security-situation-march-2026-accessible--2](https://www.gov.uk/government/publications/iran-country-policy-and-information-notes/country-bulletin-iran-security-situation-march-2026-accessible--2)&#x20;
