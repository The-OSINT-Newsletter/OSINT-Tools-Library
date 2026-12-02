---
description: >-
  Tool Description : A conflict-monitoring dashboard that puts a live map next
  to multi-viewpoint news feeds and live video channels.
---

# ARGUS

| **ARGUS**        | **Quick Overview**                                                                                                                                                                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL              | [https://argus.prototipo.nl/](https://argus.prototipo.nl/)                                                                                                                                            |
| What it does     | Aggregates public live layers on one map, next to 165 news feeds grouped by viewpoint and 46 live video channels, with per-situation pages.                                                           |
| How to use it    | Open the site, pick a situation page or the world map, toggle layers, click markers for the underlying source, and read the news columns side by side (West / Russia / Ukraine / Middle East / Asia). |
| Cost             | Free.                                                                                                                                                                                                 |
| Account required | No.                                                                                                                                                                                                   |
| Cookies          | ARGUS sets no cookies of its own and runs no analytics or tracking scripts. Third-party cookies from Ko-fi were observed.                                                                             |
| Ownership        | Built and run by Leander Bloot, independent developer, Netherlands (prototipo.nl). Closed source, self-hosted.                                                                                        |
| Use in Reporting | Monitoring conflicts, tracking developing geopolitical situations, identifying breaking-news leads, following sanctions and arms-related developments, and building event timelines.                  |

### What does ARGUS do?

ARGUS is a hosted dashboard that aggregates publicly available live data for conflict and crisis monitoring.&#x20;

Map layers: ADS-B aircraft positions with a flag list of notable military aircraft; AIS vessel positions at maritime chokepoints; NASA FIRMS thermal (fire) detections; the DeepState frontline map for Ukraine; NGA navigational warnings; Ukraine air-raid alerts per oblast; USGS earthquakes; Cloudflare internet outages.&#x20;

News: 165 feeds in tiers, grouped by viewpoint (Western, Russian, Ukrainian, Middle Eastern, Asian) so framing differences are visible at a glance.&#x20;

Video: 46 live channels (news and webcams).&#x20;

Situation pages (for example /s/europe-airspace-drones) collect the relevant layers, feeds and channels for one developing crisis. A hybrid-warfare dossier for Europe is built on Leiden University's CC BY dataset. National terror threat levels are shown for several countries.&#x20;

Everything is read-only and refreshes automatically; nothing is hosted or republished as original data.

**The lowdown:** It’s a real-time global intelligence dashboard designed to reduce the need to monitor numerous separate news and intelligence sources.

### How to Use:

**1. Open the site and choose a situation page from the top bar or stay on the world view.**

<img src="../.gitbook/assets/Pasted image 2026-11-16 10.57.27.png" alt="" height="204" width="602">

**2. Toggle map layers (flights, ships, fires, frontline, alerts, warnings, quakes) and click a marker to see the source record.**&#x20;



<img src="../.gitbook/assets/Pasted image 2026-11-16 10.57.50.png" alt="" height="320" width="602">

<img src="../.gitbook/assets/Pasted image 2026-11-16 10.58.01.png" alt="" height="136" width="263">

**3. Read the news columns next to the map; each feed is labelled with its viewpoint group and tier.**&#x20;

<img src="../.gitbook/assets/Pasted image 2026-11-16 10.58.23.png" alt="" height="415" width="471">

**4. Open a live channel to watch next to the map.**

<img src="../.gitbook/assets/Pasted image 2026-11-16 10.58.50.png" alt="" height="455" width="349">

**5. Verify anything you intend to use against the original source linked from the marker or feed item.**

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

### Cookies:&#x20;

ARGUS sets no cookies of its own and runs no analytics or tracking scripts. Third-party cookies from Ko-fi were observed, associated with advertising measurement and cookie-consent management.

### Use in Reporting

ARGUS is useful for:

* Monitoring a developing incident: when an airspace closure, strike or naval incident is reported, ARGUS shows aircraft and vessel movements, fire detections and alerts in the same area on one map, with the news feeds that cover it next to it.&#x20;
* Framing analysis: the viewpoint grouping shows how Western, Russian, Ukrainian and Middle Eastern outlets report the same event, useful for disinformation and narrative work.&#x20;
* Situational awareness for Ukraine: air-raid alerts, DeepState frontline and live channels on one screen.&#x20;
* Europe hybrid warfare: the dossier page lists incidents from Leiden University's dataset with sources. Every marker and feed item links to its original source so findings can be cited from the primary record rather than from ARGUS.

| **Capabilities**                                                                                                                                                                                                                | **Limitations**                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Live map with aircraft (ADS-B, flagged military aircraft), ships at chokepoints (AIS), NASA FIRMS fire detections, DeepState frontline, NGA navigational warnings, Ukraine air-raid alerts, earthquakes and Cloudflare outages. | Aggregator only: it hosts no original data and is only as reliable as its upstream feeds.                                |
| 165 news feeds in tiers, grouped by viewpoint.                                                                                                                                                                                  | DeepState is a Ukrainian source; viewpoint groups deliberately include state-aligned media.                              |
| 46 live video channels next to the map.                                                                                                                                                                                         | Aircraft and vessel positions are near-real-time public data; coverage gaps and transponder-off movements are not shown. |
| Per-situation pages that bundle layers, feeds and channels for one crisis.                                                                                                                                                      | Single self-hosted server; occasional downtime.                                                                          |
| Hybrid-warfare dossier for Europe (Leiden University CC BY dataset) and national terror threat levels.                                                                                                                          | No archive, history or export; it is a live screen, not a database.                                                      |
| Free, no account, no ads, no tracking; works on phone and desktop.                                                                                                                                                              | Closed source.                                                                                                           |
| Every item links to its original source.                                                                                                                                                                                        | English only.                                                                                                            |

### Summary

ARGUS is most useful at the very start of the OSINT workflow: discovery and situational awareness when something breaks, and a quick read on how different media blocks frame it.

Be sure to treat it as a first screen and a lead generator, as well as verifying and citing from the primary sources it links to.

### Ownership

Owned and operated by Leander Bloot, an independent developer based in the Netherlands, under the prototipo.nl label.&#x20;

This is a solo project with no company behind it, no investors, no advertising.&#x20;

Contact: info@leanderbloot.nl.&#x20;

**Disclosure:** this submission is made by the author.

### Ethical Considerations

* Aircraft and vessel positions are near-real-time: consider operational risk to crews before republishing a position or track.
* Viewpoint grouping surfaces state-aligned and propaganda outlets on purpose; read them as positions, not as facts.
* DeepState and air-raid data come from Ukrainian sources with their own perspective
* Fire detections (FIRMS) show heat, not cause; do not infer strikes from a detection alone.
* Verify against primary sources before attribution; ARGUS links to them for that reason.

### Related Tools:

* [LiveUAMap](liveuamap.md)
* [Monitor the Situation](monitor-the-situation.md)
* [WorldEye](worldeye.md)
* OSINT War Room (open source, GitHub)
* [Flightradar24](flightradar24.md) / [ADS-B Exchange](global-ads-b-exchange.md) (aircraft layer only)
* NASA FIRMS (fire layer only)

#### Sources

[https://argus.prototipo.nl/](https://argus.prototipo.nl/)&#x20;

[https://argus.prototipo.nl/s/europe-airspace-drones](https://argus.prototipo.nl/s/europe-airspace-drones)&#x20;

[https://github.com/cipher387/osint\_stuff\_tool\_collection](https://github.com/cipher387/osint_stuff_tool_collection)  (ARGUS listed under Politics, conflicts and crisis)

[https://prototipo.nl](https://prototipo.nl)&#x20;



_With thanks to Leander Bloot for submitting this tool to the OSINT Tool Library._
