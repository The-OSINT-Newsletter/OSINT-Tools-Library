---
description: >-
  Tool Description : Instagram viewer, tracker and analyzer for public accounts,
  combining follower changes, public stories and AI insights.
---

# PenguinRadar

| **PenguinRadar** | **Quick Overview**                                                                                                                                                                  |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL              | [https://penguinradar.com/](https://penguinradar.com/)                                                                                                                              |
| What it does     | Views public Instagram profiles, stories, highlights, followers, and following lists, and tracks detected new follows, new followers, and unfollows across recorded checks.         |
| How to use it    | Enter a public Instagram username or profile link in the browser to preview available stories or lists, export lists to CSV, or track changes over time without an Instagram login. |
| Cost             | Partially Free.                                                                                                                                                                     |
| Account required | No for basic public previews. Free account for continuous tracking, exports, and API/MCP access.                                                                                    |
| Cookies          | A first-party traffic-source attribution cookie.                                                                                                                                    |
| Ownership        | Operated by PenguinRadar (support@penguinradar.com).                                                                                                                                |
| Use in Reporting | Social media intelligence, follower and following analysis, network mapping, monitoring public accounts and identifying changes in online connections.                              |

### What does PenguinRadar do?

PenguinRadar is a browser-based Instagram viewer, tracker, and analyzer built for public accounts. Analysts and researchers can inspect public stories, highlights, followers, following, and post likes without logging into Instagram, export lists to CSV, and run periodic checks to detect new follows, new followers, and unfollows in a dated timeline.&#x20;

Paid plans add ongoing tracking, mutual-follow relationship analysis, email alerts, AI Analyst summaries, and programmatic access via REST API, MCP server, and CLI.

**The lowdown:** It’s particularly useful for monitoring changes in the public Instagram activity of individuals, organisations, brands, and other public-facing accounts.&#x20;

### How to Use:

**1. Open the platform in a web browser and enter any public Instagram username or profile URL to inspect current stories, highlights, or follower/following previews.**

<img src="../.gitbook/assets/Pasted image 2026-12-07 10.39.13.png" alt="" height="292" width="602">

**2. Sign in with a PenguinRadar account (never an Instagram password) to export public lists to CSV or start tracking a public profile over time.**

<img src="../.gitbook/assets/Pasted image 2026-12-07 10.39.48.png" alt="" height="224" width="602">

**3. Review detected additions and removals in the activity timeline, or connect via REST API / MCP / CLI (https://penguinradar.com/docs) for research workflows.**                                                        &#x20;

### Cost

* [ ] Free
* [x] Partially Free
* [ ] Paid

Free viewers with daily credits and one-time Free Track trial. Paid plans start at $4.90/7 days or $9.90/month.

## Data Processing

### Account Required:

* [x] Yes
* [x] No

No for basic public previews. Free account required for continuous tracking, exports, and API/MCP access (no Instagram login required).

### Cookies:&#x20;

An isv\_src cookie was noted which is a first-party attribution cookie associated with PenguinRadar. Its encoded value records Google as the referring website.

### Use in Reporting

PenguinRadar can support the following investigative and reporting activities:

* Monitor publicly accessible Instagram accounts over time.
* Identify newly gained followers and accounts that a profile has recently followed.
* Detect accounts that have unfollowed a particular profile.
* Compare follower and following lists to identify changes in social media connections.
* Identify mutual followers and potential connections between public Instagram accounts.
* Examine publicly available follower and following information relating to individuals, organisations, businesses and public figures.
* Monitor changes in the social media networks of influencers, brands, campaigns and organisations.
* Identify potential links between accounts for further investigation.
* Establish timelines of detected changes in Instagram account connections.
* Export available follower information into CSV format for further analysis.
* Support social media intelligence (SOCMINT), network analysis and online relationship research.

**Note from the developer:** Because Instagram does not expose exact follow timestamps and paginated lists can be incomplete, PenguinRadar records when changes were detected between reconciled snapshots rather than claiming exact action times. Analysts can cite observation windows and export CSV records for verification.

| **Capabilities**                                                                 | **Limitations**                                                                         |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Public profile and story/highlight viewer (no IG login)                          | Works strictly on public Instagram accounts (private accounts are not accessible).      |
| Follower and following list preview and CSV export.                              | Change dates reflect detection between scheduled scans rather than exact follow times.  |
| Periodic snapshot diffing for detected new follows, new followers, and unfollows | Large lists may have partial coverage when upstream pagination omits entries.           |
| Mutual-follow and relationship analyzer.                                         | AI summaries and detected relationships require independent verification.               |
| AI Analyst Q\&A on tracked activity.                                             | Some advanced features require paid credits or subscriptions.                           |
| REST API, MCP server, and CLI integration.                                       | <p><br></p>                                                                             |

### Summary

PenguinRadar is a useful social media intelligence tool, particularly during the information collection and analysis stages of the OSINT workflow, helping investigators identify changes in public Instagram accounts, examine follower networks, and develop leads about potential online connections

However, its findings are dependent on publicly accessible Instagram information retrieved through HikerAPI. It is also not an official Meta service, and detected changes should not automatically be treated as evidence of a relationship, endorsement or coordinated activity.

### Ownership

Independently operated by PenguinRadar ([https://penguinradar.com/about](https://penguinradar.com/about)) &#x20;

Contact: support@penguinradar.com

### Ethical Considerations



### Related Tools:

* [DolphinRadar](dolphin-radar.md)
* Snoopreport
* Instaloader
* Social Blade

#### Sources

[https://penguinradar.com/](https://penguinradar.com/)&#x20;

[https://penguinradar.com/how-tracking-works](https://penguinradar.com/how-tracking-works)

&#x20;[https://penguinradar.com/docs](https://penguinradar.com/docs)

&#x20;[https://penguinradar.com/removal](https://penguinradar.com/removal)&#x20;



_With thanks to the PenguinRadar team for submitting this tool to the OSINT Tool Library._
