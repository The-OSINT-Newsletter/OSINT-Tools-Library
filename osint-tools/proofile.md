---
description: >-
  Tool Description : A browser-based public-records and social OSINT dossier
  platform for cross-checking people, handles, emails, founders, and companies
  using live public sources.
---

# Proofile

| **Proofile**     | **Quick Overview**                                                                                                                                                                                                    |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL              | [https://proofile.ai](https://proofile.ai) (Business Due Diligence: [https://proofile.ai/diligence](https://proofile.ai/diligence))                                                                                   |
| What it does     | Runs live parallel public-web, social-handle, Gravatar, archive, and corporate-registry lookups by name, @handle, email, or company and compiles an entity-locked dossier with source citations and PDF export.       |
| How to use it    | Enter a full name, @username, email address, or founder/company name plus optional city or domain context. Review the free live preview (matched platforms, source counts, highlights) before deciding to unlock.     |
| Cost             | Partially Free (free live search and preview; pay-per-report one-time unlocks at $4.99 consumer / $29 10-dossier pack / $49 Business Due Diligence + Executive PDF; no subscriptions).                                |
| Account required | No (no signup required to search, preview, or unlock a report).                                                                                                                                                       |
| Cookies          | Minimal local storage (`proofile_user_id` for credit/report continuity) plus standard privacy-preserving analytics; payment processing is handled by Stripe.                                                          |
| Ownership        | Developed and operated independently by Abdelhadi Azzouni (Proofile).                                                                                                                                                 |
| Use in Reporting | Useful for rapid first-layer OSINT triage on individuals, reused handles, corporate counterparties, founders, agencies, and vendors before deeper manual pivoting or formal investigative engagements.                 |

### What does Proofile do?

Proofile automates initial public-source OSINT collection and entity-locked synthesis across social platforms, web indexes, archives, and corporate registries so investigators and analysts can build a baseline lead sheet in roughly 30 to 60 seconds.

* **People & Handle OSINT ([proofile.ai](https://proofile.ai)):** Searches names, `@handles`, and email prefixes/stems across Instagram, TikTok, X/Twitter, LinkedIn, Facebook, Reddit, GitHub, YouTube, Linktree, Gravatar, news, and web archives, flagging identity consistency and cross-platform links.
* **Business Due Diligence ([proofile.ai/diligence](https://proofile.ai/diligence)):** Targets founders, business partners, agencies, and suppliers across corporate registries (including OpenCorporates), dissolved entities, civil litigation/bankruptcy mentions, regulatory enforcement records, Wayback Machine domain longevity, and customer dispute signals, outputting an evidence-backed Risk Grade and printable white-paper Executive PDF.

### How to use it

1. Open [proofile.ai](https://proofile.ai) for personal/social lookups or [proofile.ai/diligence](https://proofile.ai/diligence) for corporate/founder due diligence.
2. Enter a name, `@handle`, email address, or company name, plus optional disambiguation context (city, state, employer, or website domain).
3. Review the free preview showing matched platforms, source counts, and summary highlights. If the match is relevant, optionally unlock the full cited dossier and PDF export as a one-time purchase (no recurring subscription).

### Cost

* [ ] Free
* [x] Partially Free
* [ ] Paid

## Data Processing

### Account Required:

* [ ] Yes
* [x] No

### Cookies:

No login or account creation is required. The site stores a local browser UUID (`proofile_user_id`) to associate unlocked reports and optional prepaid credit packs with the browser session. Stripe handles payment checkout.

### Use in Reporting

Proofile is best used at the triage and scoping stage to:

* Check handle reuse across major social networks, developer sites, and forums from a single name, username, or email.
* Cross-check claimed executive roles, prior entities, domain longevity, and public press or complaint mentions before committing time to manual courthouse or registry pulls.
* Generate a structured source list and baseline timeline to guide deeper manual verification.

| **Capabilities**                                                                                         | **Limitations**                                                                                                |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Combines live social handle enumeration, Gravatar, corporate registries, Wayback, and web probes in ~45s.| Relies strictly on publicly indexed information; private accounts, sealed dockets, and behind-login data are excluded. |
| Free preview displays matched platforms, source counts, and confidence level before any payment.         | Automated synthesis can miss niche local registries or non-indexed filings and requires primary-source verification. |
| Strict one-time pricing ($4.99 consumer / $49 B2B Executive PDF) with zero recurring subscriptions.      | Full profile links, handle details, and PDF export require a one-time unlock fee.                              |
| No account signup required and passive lookups do not notify the subject.                                | Not a consumer reporting agency; must not be used for FCRA-regulated employment, housing, or credit decisions. |

### Summary

Proofile is a practical rapid-triage OSINT utility for investigators, journalists, founders, and analysts who want a fast, no-subscription baseline across social handles, web mentions, and public corporate records before pivoting manually into primary sources.

### Ownership

Proofile is independently developed and operated by Abdelhadi Azzouni. This entry was submitted by the founder for independent editorial review by the OSINT Tools Library team.

### Ethical Considerations

* Proofile uses publicly available information only and must not be used for stalking, harassment, doxxing, or unlawful surveillance.
* Proofile is not a consumer reporting agency and reports must not be used for employment, tenant screening, credit, or insurance decisions covered by the FCRA or equivalent local regulations.
* Always corroborate automated OSINT leads directly against original primary sources (official registries, court dockets, and live pages) before publishing or acting on findings.

### Related Tools:

* [OpenCorporates](opencorporates.md)
* [Wayback Machine](wayback-machine.md)
* [Domain Dossier](domain-dossier.md)

#### Sources

[https://proofile.ai](https://proofile.ai)

[https://proofile.ai/diligence](https://proofile.ai/diligence)

[https://proofile.ai/how-it-works](https://proofile.ai/how-it-works)

[https://proofile.ai/is-it-legal](https://proofile.ai/is-it-legal)
