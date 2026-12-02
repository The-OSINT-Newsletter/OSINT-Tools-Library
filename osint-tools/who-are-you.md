---
description: >-
  Tool Description : A browser and network privacy-testing tool that shows what
  information a website can obtain about a visitor without requesting special
  permissions.
---

# Who Are You

| **Statsnet**     | **Quick Overview**                                                                                                                                                                     |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL              | [https://who.1ms.dog](https://who.1ms.dog)                                                                                                                                             |
| What it does     | Shows exit IP/ASN, timezone and language consistency, WebRTC and DNS leaks, and common fingerprint surfaces, then writes a plain-language portrait of how a site may see that session. |
| How to use it    | Open it in the browser profile you plan to use, allow checks to run, and read the portrait and mismatch flags before logging into a target site.                                       |
| Cost             | Free.                                                                                                                                                                                  |
| Account required | No.                                                                                                                                                                                    |
| Cookies          | Google Analytics 4 (GA4) first-party analytics cookies.                                                                                                                                |
| Ownership        | Independent project by Yang (yt1988), author of the 1ms.dog toolset. MIT-licensed source: [https://github.com/yt1988/who-are-you](https://github.com/yt1988/who-are-you)               |
| Use in Reporting | Browser and device profiling, VPN/proxy assessment, fingerprinting research, DNS/WebRTC leak checks and examination of potential network-routing inconsistencies.                      |

### What does Who Are You do?

Who Are You is a free, MIT-licensed, browser-based self-check. It collects signals a typical website can already read without a permission prompt, including exit IP and ASN, whether timezone and language match that IP, WebRTC and DNS leaks, and common fingerprint surfaces such as canvas, WebGL, audio and fonts (the project currently describes 134 checks).&#x20;

It compares those readings with each other, as a site might, and presents a plain-language portrait plus mismatched flags often associated with a VPN, proxy, or spoofed user-agent. This is an OPSEC and pre-investigation diagnostic, not a tool for discovering information about a third-party target. A clean result is not anonymity.&#x20;

The hosted demo runs on Cloudflare Workers, so Cloudflare sees the request. Optional anonymous counts of how common each value is can be turned off.

**The lowdown:** It runs a series of browser-side and server-side tests to demonstrate the information that a website may be able to collect when someone visits it.&#x20;

### How to Use:

**1. Open** [**https://who.1ms.dog**](https://who.1ms.dog) **in the browser profile and VPN or proxy path intended for research and allow the checks to run.**&#x20;

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.54.07.png" alt="" height="221" width="602">

**2. Read the portrait and mismatch flags, such as exit-IP country versus timezone/language or a WebRTC address. After changing settings, reload and compare with the previous run, which stays in the browser.**

<img src="../.gitbook/assets/Pasted image 2026-12-02 11.54.47.png" alt="" height="324" width="602">

**3. Alternatively, self-host from** [**https://github.com/yt1988/who-are-you**](https://github.com/yt1988/who-are-you)<br>

### Cost

* [x] Free
* [ ] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

### Cookies:&#x20;

The website uses two Google Analytics 4 cookies, \_ga and \_ga\_DW87XTFXW0, to distinguish returning browsers and maintain session information for website usage analytics.

### Use in Reporting

Who Are You can support the following investigative and technical reporting activities:

* Assess what browser and device information may be exposed to websites.
* Examine browser fingerprinting and potential visitor recognition across sessions.
* Identify possible DNS and WebRTC leaks when using a VPN or proxy.
* Compare reported IP location with browser language, system language and time zone.
* Examine network characteristics, including ASN, TCP/IP, TLS and HTTP/2 fingerprints.
* Identify possible signs of traffic interception, HTTPS inspection or network intermediaries.
* Assess whether browser settings and privacy protections appear to be working as expected.
* Compare browser and network configurations across different testing sessions.
* Support technical investigations into online anonymity, tracking and privacy exposure.

**Reporting caveat:** The tool reports technical observations and interpretations. A browser fingerprint is not proof of a person's identity, and a location mismatch does not by itself prove VPN use, deception or malicious activity.

| **Capabilities**                                                                           | **Limitations**                                                                                   |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Browser-based self-check of exit IP/ASN, leaks, and fingerprint surfaces.                  | A clean result is not anonymity or a guarantee against platform detection.                        |
| Highlights inconsistencies often associated with VPN, proxy, or spoofed user-agent setups. | Checks are heuristic; no independent security audit is claimed.                                   |
| Provides a plain-language portrait and a list of checks.                                   | Hosted demo is on Cloudflare Workers, so Cloudflare sees the request.                             |
| Free, no account, MIT source, and self-hostable.                                           | Hosted site uses Google Analytics for visit statistics.                                           |
| Previous-run comparison stored only in the browser.                                        | It does not block tracking, change a fingerprint, or act as a VPN.                                |
| <p><br></p>                                                                                | It overlaps with EnvTrace, Cover Your Tracks, and Finger Printer, already listed in this library. |

### Summary

Who Are You is a free browser privacy and network diagnostic tool that demonstrates how websites can gather information about visitors without requesting special permissions.&#x20;

It’s most useful before an investigation: open it in the research profile, review what a site could already see, then adjust the environment before logging in. It’s free, open source, and focuses on mismatches, but is a diagnostic rather than a defence tool, and similar tools already exist.

### Ownership

Who Are You is owned and maintained by Yang, who publishes as yt1988, and is part of the 1ms.dog toolset.&#x20;

The source code is public under the MIT license at: [https://github.com/yt1988/who-are-you](https://github.com/yt1988/who-are-you)

### Ethical Considerations

* Use it to check your own browser and network path, not to collect data about other people.
* Opening the hosted demo sends a request to the site, Cloudflare, and Google Analytics.
* A clean or ordinary-looking result is not anonymity.
* Self-hosting avoids the hosted demo’s analytics and the operator seeing the request.
* Do not use it to disguise activity intended to harm non-consenting people.
* Treat results as a snapshot of one session, not a permanent identity.

### Related Tools:

* [EnvTrace](envtrace.md)
* [Cover Your Tracks](cover-your-tracks.md)
* [Finger Printer](finger-printer.md)
* Browser Leaks

#### Sources

[https://who.1ms.dog](https://who.1ms.dog)&#x20;

[https://github.com/yt1988/who-are-you](https://github.com/yt1988/who-are-you)&#x20;

[https://tools.osintnewsletter.com/osint-tools/envtrace](https://tools.osintnewsletter.com/osint-tools/envtrace)&#x20;

[https://tools.osintnewsletter.com/osint-tools/cover-your-tracks](https://tools.osintnewsletter.com/osint-tools/cover-your-tracks)&#x20;

[https://tools.osintnewsletter.com/osint-tools/finger-printer](https://tools.osintnewsletter.com/osint-tools/finger-printer)



_With thanks to Yang for submitting this tool to the OSINT Tool Library._
