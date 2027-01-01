---
description: >-
  Tool Description : Searches Internet Archive Wayback Machine captures across
  twitter.com, x.com, and mobile.twitter.com for public X accounts or single
  tweet links, verifies which archived posts are deleted on live X, and recovers
  saved snapshot text and media.
---

# Deleted Tweets Finder

| **Deleted Tweets Finder** | **Quick Overview** |
| ------------------------- | ------------------ |
| URL | [https://deletedtweetsfinder.com/wayback-machine-twitter](https://deletedtweetsfinder.com/wayback-machine-twitter) |
| What it does | Aggregates Wayback Machine CDX captures across `twitter.com`, `x.com`, and `mobile.twitter.com`, checks live X availability, decodes Snowflake timestamps, and parses saved snapshot text/media. |
| How to use it | Enter any public `@username`, profile URL, or single tweet URL/ID to run a free archive count, year timeline, and up to 3 recovered deleted proof posts; unlock larger reports if needed. |
| Cost | Free archive scan, year histogram, up to 3 recovered deleted posts per account, 1 free single-tweet recovery/day, and a full `@GoogleEarth` sample. Full account reports cost $4.99 (1 account) or $14.99 (5 accounts). |
| Account required | No X login required. Free scans and one-time passes work without creating an account. |
| Cookies | Anonymous session/visitor cookie for daily free-trial rate limiting and optional checkout state. No X credentials are requested. |
| Ownership | Deleted Tweets Finder Research Team (independent web utility; not affiliated with X Corp. or the Internet Archive). |
| Use in Reporting | Verify whether a public X account removed specific statements, check UTC posting timestamps from Snowflake IDs, and export printable PDF/CSV/Markdown evidence reports with source Wayback URLs. |

### What does Deleted Tweets Finder do?

Deleted Tweets Finder queries the Internet Archive's Wayback Machine CDX API across three historical Twitter/X hostnames (`twitter.com`, `x.com`, and `mobile.twitter.com`), deduplicates captures by numeric status ID, checks live post availability via X's public embed endpoint, and extracts preserved text and thumbnails from four archived payload formats (captured API JSON, legacy `.js-tweet-text` HTML, Open Graph tags, and title metadata).

**The lowdown:** Manually querying Wayback Machine CDX indexes across legacy Twitter and modern X domains is tedious and mixes still-live posts with removed ones. Combining multi-host deduplication with automated live-vs-deleted checks helps investigators quickly confirm whether public archives preserved deleted posts before investing time in manual snapshot review.

### How to Use:

**1. Open [Deleted Tweets Finder (Wayback Machine Twitter Search)](https://deletedtweetsfinder.com/wayback-machine-twitter) and enter a public `@username` or paste a specific tweet URL / numeric ID.**

**2. Review the free proof scan: total unique archived posts, year-by-year capture timeline, and up to 3 full recovered deleted posts (or test the full interactive `@GoogleEarth` sample with 872 archived posts and 34 removed posts at zero cost).**

**3. Inspect the UTC Snowflake timestamp and direct Wayback Machine source URL on each recovered card, or check linked fallback archives (`archive.today`, `Ghostarchive`) if a capture was not saved by the Internet Archive.**

### Cost

* [ ] Free
* [x] Partially Free
* [ ] Paid

Archive counts, year timelines, up to 3 recovered deleted posts per handle, 1 single-tweet recovery per day, Snowflake ID timestamp decoding, and the full `@GoogleEarth` sample are free. Unlocking an entire account report with full live checks and PDF/CSV/Markdown/ZIP exports starts at $4.99 one-time (no subscription required). Empty searches (`0` archived posts) are never paywalled.

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

No X login is ever requested, and free scans plus one-time passes work without creating a site account.

### Cookies:

Uses a lightweight anonymous identifier cookie (`gf_vid`) for daily free single-tweet trial metering and standard session storage for report state. You can review the [privacy policy here](https://deletedtweetsfinder.com/privacy) and [methodology here](https://deletedtweetsfinder.com/about).

### Use in Reporting

Deleted Tweets Finder can be used to:

* Verify whether a public figure, organization, or news source deleted specific X/Twitter posts by comparing archived captures against live X status.
* Reconstruct pre-suspension or pre-deactivation timelines for removed public X accounts using merged `twitter.com` and `x.com` Wayback captures.
* Decode exact UTC publication timestamps from 64-bit Snowflake tweet IDs (for posts from November 2010 onward) even when no text snapshot survives.
* Export verifiable evidence packages (printable PDF, CSV, JSON, Markdown, offline HTML, and image ZIP) carrying exact Wayback Machine source URLs and UTC check dates.

| **Capabilities** | **Limitations** |
| ---------------- | --------------- |
| Merges `twitter.com`, `x.com`, and `mobile.twitter.com` Wayback CDX captures into one deduplicated timeline. | Cannot recover posts that were never saved by a public web archive prior to deletion. |
| Automatically distinguishes still-live posts from deleted or unavailable posts. | Never accesses private, protected, or logged-in-only X accounts. |
| Shows archive totals and up to 3 recovered deleted posts free before any payment; zero charge on empty results. | Some Wayback snapshots only captured X's login wall, leaving text unrecoverable from that capture. |
| Includes an open-source MIT companion helper (`x-snowflake-wayback-kit`) for independent Snowflake & CDX verification. | Large accounts can take several minutes while Wayback Machine shards respond. |

### Summary

Deleted Tweets Finder streamlines a common OSINT and newsroom verification task: checking whether public web archives captured deleted posts from an X/Twitter account and separating removed posts from live ones. Its transparent free-proof scan and honest empty-state handling make it practical for rapid triage, though—as with any archive-based tool—coverage is strictly bounded by what public crawlers archived before deletion.

### Ownership

Built and maintained by the independent Deleted Tweets Finder Research Team. Not affiliated with X Corp., the Internet Archive, archive.today, or Ghostarchive.

**Note:** The submitter is affiliated with Deleted Tweets Finder.

### Ethical Considerations

* Respect privacy, safety, and local legal rules before publishing archived statements from private individuals.
* Archived snapshots prove only what a crawler captured at a specific timestamp; absence of a capture does not prove a post never existed.
* Always corroborate recovered text against the underlying Wayback Machine capture URL and secondary sources before publication.

### Related Tools:

* [Wayback Machine](wayback-machine.md)
* [Tweet Lens](tweet-lens.md)
* [Nitter](nitter.md)

#### Sources

[https://deletedtweetsfinder.com/wayback-machine-twitter](https://deletedtweetsfinder.com/wayback-machine-twitter)

[https://deletedtweetsfinder.com/about](https://deletedtweetsfinder.com/about)

[https://deletedtweetsfinder.com/privacy](https://deletedtweetsfinder.com/privacy)

[https://deletedtweetsfinder.com/terms](https://deletedtweetsfinder.com/terms)

[https://github.com/liuyan-wjy/x-snowflake-wayback-kit](https://github.com/liuyan-wjy/x-snowflake-wayback-kit)
