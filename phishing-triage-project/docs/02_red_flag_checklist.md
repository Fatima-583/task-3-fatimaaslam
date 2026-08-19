# Master Red-Flag Checklist & Scoring Rubric

Use this checklist to triage **any** incoming email, text, call, or QR code. Each flag that applies adds points toward a final verdict. This is the rubric every sample in `/samples` was scored against.

## The 11-Point Checklist

| # | Red Flag | What to Look For | Points |
|---|---|---|---|
| 1 | **Sender–Domain Mismatch** | Display name says one thing (e.g. "Microsoft Support"), actual address is unrelated (`support@logins-updates.com`) | 3 |
| 2 | **Fake Forwarded Chains** | `FW:` subject with pasted headers and timestamps for a conversation you were never part of | 2 |
| 3 | **Lookalike / Spoofed Domain** | Typosquatting, homoglyphs, combosquatting, or a nested subdomain burying the real root domain | 3 |
| 4 | **Urgent Bypass Request** | Explicit instruction to skip normal approval/verification steps, or demand for secrecy | 3 |
| 5 | **Request for Sensitive Info** | Unprompted ask for MFA codes, passwords, or payment-detail changes over email/text | 3 |
| 6 | **Fabricated Activity Alert** | "Unusual sign-in" or "account locked" messaging that funnels straight to a login page instead of suggesting manual navigation | 2 |
| 7 | **MFA Fatigue Pattern** | Multiple unprompted authenticator push notifications in a short window | 3 |
| 8 | **Dangerous Attachment** | Uncommon extensions (`.iso`, `.js`, `.scr`, `.html` masquerading as a PDF) | 3 |
| 9 | **Callback-Only Lure (TOAD)** | No link at all — just a phone number and pressure to call it | 2 |
| 10 | **QR Code Redirect** | Unsolicited QR code demanding a scan, especially pushing you onto a mobile device | 2 |
| 11 | **Emotional/Authority Pressure** | Message impersonates a senior figure or uses fear/urgency/curiosity language disproportionate to the actual request | 2 |

## Scoring & Verdict

| Total Score | Verdict | Action |
|---|---|---|
| 0–2 | **Safe** | Close — no action needed |
| 3–6 | **Suspicious** | Warn the user, do not click/reply, verify out-of-band before acting |
| 7+ | **Malicious** | Block sender/domain, escalate to security team, do not interact further |

> This scoring is a **decision aid, not a courtroom verdict** — a single very strong flag (e.g. #5, a live MFA-code request) can justify an immediate "Malicious" call even below 7 points. Human judgment still overrides the rubric.

## Quick Reference: The Golden Rule

**PAUSE → VERIFY → REPORT**

1. **Pause** — recognize the trigger (urgency, fear, authority) and stop interacting with the message. Apply a five-minute rule before responding to anything alarming.
2. **Verify** — confirm the request through a *second, independent channel*. If it came by email, call a known number from the company directory — never a number listed in the suspicious message itself.
3. **Report** — forward to your security/IT team using the official reporting tool. Don't just delete it; reporting lets the team purge the same threat from every other inbox.
