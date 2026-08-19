# Sample 02 — Spear Phishing (Contextual Precision Attack)

**Channel:** Email
**Category:** Spear Phishing

## The Message

```
From:    Priya Nandakumar <p.nandakumar@decodelabs.tech.login-update.com>
To:      raj.mehta@decodelabs.tech
Subject: RE: Project Nightingale — updated vendor invoice

Hey Raj,

Following up from our call at the Q3 offsite — can you take a look
at the revised invoice from the vendor we discussed for the
Nightingale rollout? Finance flagged a discrepancy and wants it
resolved before Friday's steering committee.

Invoice + comparison sheet attached (Invoice_Nightingale_Q3.html).
Let me know if the numbers line up with what you approved.

Thanks,
Priya
```

**Attachment:** `Invoice_Nightingale_Q3.html` (an HTML file, not a real invoice format — commonly used for HTML smuggling / fake login pages)

## Suspicious Links or Keywords

- **Sender domain**: `decodelabs.tech.login-update.com` — reading right-to-left from the first `/`, the *true* root domain is `login-update.com`, not `decodelabs.tech`. The real company name is buried as a fake subdomain.
- Reference to a real-sounding internal project ("Project Nightingale") and a real event ("Q3 offsite") — details an attacker could gather from LinkedIn, a company blog post, or a leaked internal doc, used to manufacture false familiarity.
- **Attachment file type**: `.html` disguised as an invoice — a common vector for HTML smuggling or embedded fake-login forms, not a normal invoice format (`.pdf`, `.xlsx`).
- Time pressure: **"before Friday's steering committee."**

## Red Flags Found

| Flag | Present? | Notes |
|---|---|---|
| Lookalike / Spoofed Domain | ✅ | Subdomain-stacking trick burying `login-update.com` as the real root |
| Dangerous Attachment | ✅ | `.html` file posing as an invoice |
| Urgent Bypass Request | ⚠️ Partial | Deadline pressure, though framed as routine business |
| Emotional/Authority Pressure | ⚠️ Partial | Leverages a real colleague's name and a real-sounding meeting |

**Score: 3 + 3 + 1 + 1 = 8**

## Why It's Unsafe

This is a **spear phishing** attempt — precision-crafted using open-source intelligence about the target's real projects and colleagues to lower suspicion. Unlike mass phishing, there's no generic greeting or obviously broken grammar; the danger is entirely in the technical layer: a nested subdomain trick hides the real, malicious root domain behind what looks like a legitimate company address, and the "invoice" is actually a disguised HTML file capable of hosting a fake credential-entry form. The believability comes from context (a real project name, a real meeting, a plausible ask), which is exactly what makes spear phishing more dangerous than generic blasts — the target's guard is already down.

## Verdict

🛑 **Malicious** — Domain spoofing + suspicious attachment type meets the escalation threshold even though the tone is calm and professional. Verify with Priya via a known phone number or in person; do not open the attachment.
