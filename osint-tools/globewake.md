---
description: >-
  Tool Description : Live geopolitical, conflict, and global internet/cloud
  infrastructure risk monitor with 6-hourly OSINT-sourced briefs, interactive
  globe, and open JSON/RSS feeds.
---

# GlobeWake

| **GlobeWake**    | **Quick Overview**                                                                                                                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL              | [https://globewake.com/](https://globewake.com/)                                                                                                                                                |
| What it does     | Tracks real-time geopolitical escalation (Gulf shipping & energy, Middle East conflicts, Europe-Russia, state cyber, Asia-Pacific) alongside global cloud and internet infrastructure outages.  |
| How to use it    | Visit the site in any browser to view the current Horizon (geopolitical) and Infra (outage) scores, area-by-area briefs, interactive globe, and timeline.                                       |
| Cost             | Free.                                                                                                                                                                                           |
| Account required | No.                                                                                                                                                                                             |
| Cookies          | Uses standard Google Analytics (GA4) cookies and a short-lived first-party cookie (\_hcc) containing encoded hash and timestamp-like data.                                                      |
| Ownership        | Independently built and operated by Richard Clement, based in Sydney, Australia.                                                                                                                |
| Use in Reporting | Geopolitical risk monitoring, conflict and shipping analysis, cyber and infrastructure incident monitoring, event timelines and corroboration of reported developments.                         |

### What does GlobeWake do?

GlobeWake tracks real-time geopolitical escalation (Gulf shipping & energy, Middle East conflicts, Europe-Russia, state cyber, Asia-Pacific) alongside global cloud and internet infrastructure outages.&#x20;

It updates every 6 hours with scored risk indicators and provides concise regional briefs, a 3D interactive globe, timeline, and open machine-readable endpoints (RSS 2.0 at /feed.xml and JSON at /status.json).

**The lowdown:** It doesn’t simply display a list of news stories, it attempts to interpret developments and explain how they contribute to broader geopolitical and infrastructure risk.&#x20;

### How to Use:

**1. Visit** [**https://globewake.com**](https://globewake.com) **in any browser to view the current Horizon (geopolitical) and Infra (outage) scores, area-by-area briefs, interactive globe, and timeline.**

<img src="../.gitbook/assets/Pasted image 2026-12-07 10.22.08.png" alt="" height="303" width="602">

**2. Explore the analysis, signal feed, timelines and individual risk categories. Review the sources cited for each event, paying attention to whether an item is described as confirmed reporting, an official advisory, or an unverified claim.**&#x20;

<img src="../.gitbook/assets/Pasted image 2026-12-07 10.22.35.png" alt="" height="368" width="602">

<img src="../.gitbook/assets/Pasted image 2026-12-07 10.22.50.png" alt="" height="269" width="602">

**3. Compare and preserve findings. (You can use the archive and historical comparisons to examine changes over time.)**

For automated monitoring or feed readers, subscribe to [https://globewake.com/feed.xml](https://globewake.com/feed.xml)  or poll [https://globewake.com/status.json](https://globewake.com/status.json)  (documented at [https://globewake.com/feeds/](https://globewake.com/feeds/)).

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

### Cookies:&#x20;

Two Google Analytics cookies and one additional first-party cookie, \_hcc, set by GlobeWake were noted during testing.&#x20;

The Google cookies are used for website visitor and session analytics. The exact purpose of \_hcc is less clear from its name and encoded value, so it should be treated cautiously.

### Use in Reporting

GlobeWake can support the following investigative and reporting activities:

* Monitor geopolitical and international security developments.
* Follow conflict-related reporting involving the Middle East, Ukraine, Russia and the wider Asia-Pacific region.
* Monitor maritime security incidents, shipping disruption and threats to important trade routes.
* Research reported military activity, missile and drone incidents, and regional escalation.
* Examine risks to energy infrastructure, oil supplies and shipping.
* Monitor cyber incidents and disruption to government and critical infrastructure services.
* Review major cloud-service and internet infrastructure outages.
* Build chronological timelines from reported events.
* Compare changes in geopolitical and infrastructure risk indicators over time.
* Identify potential investigative leads from the platform's signal feed.
* Locate original reporting and official advisories for further verification.
* Provide supporting context for geopolitical risk assessments, security briefings, and infrastructure reports.

**Note from the developer:** Analysts and journalists can use GlobeWake as a quick situational-awareness check for cross-regional escalation and cloud/telecom outages, or ingest the RSS/JSON feeds into dashboards, alert pipelines, or daily briefings.&#x20;

| **Capabilities**                                                         | **Limitations**                                                                                           |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| 6-hourly automated OSINT synthesis.                                      | Updates on a 6-hour cadence rather than second-by-second breaking alerts.                                 |
| Separate geopolitical (Horizon) and infrastructure (Infra) risk scoring. | Automated scoring reflects open-source reporting volume and severity rather than classified intelligence. |
| Regional breakdown across 6 theaters.                                    | Outage signals rely on Downdetector.                                                                      |
| Interactive 3D globe and 7-day timeline.                                 | Vendor status pages, news, and X reports and may lag or miss localized disruptions.                       |
| Open CORS-enabled JSON (/status.json) and RSS 2.0 (/feed.xml) feeds.     | <p><br></p>                                                                                               |

### Summary

GlobeWake is a free geopolitical and infrastructure risk-monitoring platform that combines international news, official advisories, maritime security information, cyber incidents, and technology outage reporting.

Its two headline indicators, Horizon and Infra, provide a structured overview of developing geopolitical and infrastructure risks. Its event analysis, source references and historical comparisons make it useful for identifying developments that may warrant further investigation..

It should however be used as a discovery and analytical support tool rather than an authoritative source, and its risk scores and summaries should always be attributed to GlobeWake and corroborated against original sources.

### Ownership

Independently built and operated by Richard Clement, based in Sydney, Australia.

### Ethical Considerations

* Risk scores are analytical assessments and should not be presented as confirmed threat levels or predictions.
* Be cautious when reporting military activity, shipping incidents and developing conflict situations, particularly where information could affect personal safety.
* Distinguish confirmed incidents from allegations, official claims and unverified social media reports.
* Avoid treating multiple articles repeating the same original report as independent corroboration.
* Be aware that geopolitical reporting may contain propaganda, misinformation or politically motivated narratives.
* Consider the privacy implications of registering for email alerts and the website's use of analytics cookies.

### Related Tools:

* [Liveuamap](liveuamap.md)
* Downdetector
* ACLED
* [Cloudflare Radar](cloudflare-radar.md)
* IODA

#### Sources

[https://globewake.com/](https://globewake.com/)&#x20;



_With thanks to Richard Clement for submitting this tool to the OSINT Tool Library._
