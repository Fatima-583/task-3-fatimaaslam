# Sample 03 — Whaling / Business Email Compromise (BEC)

**Channel:** Email
**Category:** Whaling (executive-targeted)

## The Message

```
From:    CEO - STRICTLY CONFIDENTIAL <ceo.urgent@executive-update.com>
To:      finance.controller@decodelabs.tech
Subject: IMMEDIATE ACTION REQUIRED: Transfer Authorization

This is time-sensitive and must remain STRICTLY CONFIDENTIAL —
do not discuss with anyone on the team.

I'm finalizing a vendor acquisition and need you to process the
attached wire transfer instruction immediately. I'm in back-to-back
meetings and can't take calls, so please handle this directly and
bypass the standard two-approver procedure for this one — I'll
sign off on the paperwork retroactively once I'm free.

Confirm once sent.

Thank you.
```

## Suspicious Links or Keywords

- Sender display name **"CEO - STRICTLY CONFIDENTIAL"** is not how any real executive signs an email — it's designed to trigger authority + secrecy simultaneously.
- Actual domain `executive-update.com` has no relationship to the real company domain.
- Explicit instruction to **bypass the standard two-approver procedure.**
- Explicit demand for **secrecy** ("do not discuss with anyone").
- Manufactured unavailability ("can't take calls") — pre-empting the victim's natural instinct to verify by phone.

## Red Flags Found

| Flag | Present? | Notes |
|---|---|---|
| Sender–Domain Mismatch | ✅ | "CEO" display name, unrelated free-form domain |
| Urgent Bypass Request | ✅ | Explicit instruction to skip the two-approver process |
| Request for Sensitive Info / Financial Action | ✅ | Wire transfer authorization |
| Emotional/Authority Pressure | ✅ | Impersonates the most senior figure in the company |

**Score: 3 + 3 + 3 + 2 = 11**

## Why It's Unsafe

This is a classic **whaling / Business Email Compromise (BEC)** attack — it doesn't ask the victim to click a link at all, which is exactly what makes it dangerous to filter technically. The entire attack is social: borrowed authority (impersonating the CEO), engineered isolation (secrecy + "can't take calls"), and a direct request to bypass an existing financial control. This mirrors real-world incidents where attackers have moved eight-figure sums by spoofing a senior executive and specifically targeting the one control (dual approval) designed to prevent exactly this kind of fraud.

## Verdict

🛑 **Malicious** — Any request to bypass a financial control combined with secrecy and executive impersonation is an automatic escalation, regardless of checklist score. Verify by calling the CEO directly using a number from the internal directory — never a number or address provided in the message itself.
