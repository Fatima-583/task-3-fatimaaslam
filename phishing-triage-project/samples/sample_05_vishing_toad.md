# Sample 05 — Vishing / TOAD (Telephone-Oriented Attack Delivery)

**Channel:** Email → Voice Call
**Category:** Vishing (Callback Phishing)

## The Message

```
From:    Billing Department <billing@subscription-notice-team.com>
Subject: Payment Overdue — Action Needed

Your Microsoft 365 subscription renewal of $349.99 has failed to
process. If this charge was not authorized by you, call our
support line immediately to cancel:

   1-800-XXX-XXXX

Reference Number: MS-2026-88213

Failure to respond within 48 hours will result in automatic
renewal and non-refundable charge.
```

*(No embedded hyperlink — the entire attack path runs through a phone call.)*

## Suspicious Links or Keywords

- **No malicious link at all** — this is the defining trait of a TOAD (Telephone-Oriented Attack Delivery) attempt. It's built to bypass email URL scanners and link-reputation filters entirely.
- Fabricated high-dollar charge (**$349.99**) designed to provoke an immediate emotional reaction (panic about an unauthorized charge).
- A phone number with **no verifiable connection** to the real vendor (Microsoft support numbers are published and consistent — this one only appears in the email).
- Fake reference number formatted to look like an internal ticket ID, adding false legitimacy.

## Red Flags Found

| Flag | Present? | Notes |
|---|---|---|
| Sender–Domain Mismatch | ✅ | Domain has no relation to Microsoft |
| Callback-Only Lure (TOAD) | ✅ | Defining characteristic of this sample |
| Fabricated Activity Alert | ✅ | Invented charge to provoke a reaction |
| Emotional/Authority Pressure | ✅ | Fear of an unauthorized high-value charge |

**Score: 3 + 2 + 2 + 2 = 9**

## Why It's Unsafe

Once the victim calls the number, the attack moves to a live, adaptive human operator — far more dangerous than a static webpage because the scammer can improvise, build rapport, and walk the victim step-by-step through installing remote-access software or reading out a one-time MFA code "to verify their identity." Because there's no link, this format also evades most automated email security scanning, which is precisely why TOAD attacks are seeing sharper growth even as link-based filtering improves.

## Verdict

🛑 **Malicious** — Do not call the number in the email. Verify any subscription concern by logging into the account directly through the official app/website, or by calling a support number sourced independently (e.g. from the billing statement or the provider's official site).
