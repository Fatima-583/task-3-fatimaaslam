# Threat Taxonomy: Understanding Phishing Categories

Before triaging individual messages, it helps to classify *what kind* of phishing attempt you're looking at. Each category targets a different volume/precision trade-off and a different channel.

## By Targeting Precision

| Type | Description | Typical Engagement |
|---|---|---|
| **Mass Phishing** | Generic lures impersonating widely-used brands (banks, delivery services, SaaS logins). High volume, low personalization, blasted to thousands of addresses at once. | ~1% |
| **Spear Phishing** | Targeted at a specific individual or team using open-source intelligence (LinkedIn, company website, press releases) to reference real project names, coworkers, or internal jargon. | Higher — trust is borrowed from real context |
| **Whaling** | Spear phishing aimed specifically at executives/finance staff (C-suite, controllers) to authorize wire transfers or leak sensitive M&A/financial documents. | Low volume, high dollar value per success |

## By Delivery Channel

| Channel | Name | How It Works |
|---|---|---|
| Email | Phishing | Malicious links/attachments sent via email |
| SMS | **Smishing** | Text messages disguised as delivery notices, bank alerts, or 2FA prompts |
| Voice call | **Vishing** | Live or recorded calls using spoofed caller ID to impersonate IT support, banks, or law enforcement |
| QR Code | **Quishing** | Malicious QR codes on posters, parking meters, or PDFs that push victims to mobile devices where URL previews are harder to inspect |
| Search Results | **SEO Poisoning** | Fake ads/listings placed above legitimate login pages in search engines |
| Callback | **TOAD** (Telephone-Oriented Attack Delivery) | An email with *no* malicious link — just a phone number urging the victim to call a fake "support" line |

## Core Technical Deception Techniques

- **Display Name Spoofing** — the visible sender name says "IT Support" but the underlying email address is an unrelated free-mail domain.
- **Domain Spoofing** — the sending domain visually or structurally resembles a trusted one.
  - *Typosquatting*: `amaz0n.com` (zero for "o")
  - *Homoglyphs*: substituting a Cyrillic character that looks identical to a Latin one
  - *Combosquatting*: adding trust words to a real brand, e.g. `yourcompany-secure-login.com`
  - *Subdomain stacking*: burying the real (malicious) root domain at the end of a long, legitimate-looking string — always read a URL's domain right-to-left from the first single `/`.
- **Header Manipulation** — the visible "From" name is trusted, but expanding the full header reveals a mismatched Reply-To or Return-Path.
- **Dangling DNS Takeover** — attackers claim an abandoned cloud resource (e.g. an S3 bucket) whose DNS record was never removed, inheriting a legitimate-looking corporate subdomain.

## Core Psychological Triggers

| Trigger | How It's Exploited |
|---|---|
| **Authority** | Impersonating a CEO, IT admin, or law enforcement to demand unquestioned compliance |
| **Urgency** | Artificial deadlines ("account locked in 30 minutes") to short-circuit careful thinking |
| **Curiosity** | Vague teasers ("see what was said about you") that exploit the need to close an information gap |
| **Fear / Greed** | Threats of legal action or promises of unearned rewards |

These two dimensions — **channel/technical method** and **psychological trigger** — are how every sample in `/samples` is broken down.
