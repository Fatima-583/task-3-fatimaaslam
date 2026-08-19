# Sample 01 — Mass Phishing (Generic Brand Impersonation)

**Channel:** Email
**Category:** Mass Phishing

## The Message

```
From:    Account Services <no-reply@secure-account-verify.net>
To:      undisclosed-recipients
Subject: Your Account Has Been Temporarily Limited

Dear Valued Customer,

We detected unusual activity on your account. Your access has been
temporarily limited for your protection.

To restore full access, please verify your information within
24 hours by clicking the link below:

>> Verify My Account Now <<
(link displays as: account-verify.net/restore, actual href:
http://acc0unt-secure-restore.net/login.php?id=88213)

Failure to verify within 24 hours will result in permanent
suspension of your account.

Thank you,
Account Services Team
```

## Suspicious Links or Keywords

- **Displayed vs. actual URL mismatch**: the visible text reads `account-verify.net/restore` but the real hyperlink target is `acc0unt-secure-restore.net` (zero substituted for "o" — typosquatting).
- Generic greeting **"Dear Valued Customer"** — no name, no account-specific detail.
- Urgency keywords: **"temporarily limited," "within 24 hours," "permanent suspension."**
- Sender domain `secure-account-verify.net` does not match any real, known company domain.

## Red Flags Found (per master checklist)

| Flag | Present? | Notes |
|---|---|---|
| Sender–Domain Mismatch | ✅ | Generic sender, unrelated domain |
| Lookalike / Spoofed Domain | ✅ | `acc0unt-secure-restore.net` typosquats a "secure account" theme |
| Urgent Bypass Request | ✅ | 24-hour countdown, "permanent suspension" threat |
| Fabricated Activity Alert | ✅ | "Unusual activity" claim funnels straight to login page |
| Emotional/Authority Pressure | ✅ | Fear of losing account access |

**Score: 3 + 3 + 3 + 2 + 2 = 13**

## Why It's Unsafe

This is a textbook **mass phishing** attempt: no personalization, addressed to "undisclosed recipients," and designed to be blasted at scale. The attacker relies on two things — a believable but fabricated urgency ("your account is limited") and a URL that *looks* plausible at a glance but routes to a different domain entirely. The link text and href intentionally diverge, a classic credential-harvesting setup: clicking would land the victim on a fake login page designed to capture their username and password.

## Verdict

🛑 **Malicious** — Block sender domain, do not click, report to security team.
