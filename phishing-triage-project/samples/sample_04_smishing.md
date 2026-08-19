# Sample 04 — Smishing (SMS Phishing)

**Channel:** SMS / Text Message
**Category:** Smishing

## The Message

```
From: +1 (555) 019-2847
"USPS: Your package could not be delivered due to an incomplete
address. Update your delivery details within 24hrs to avoid
return-to-sender: usps-redelivery-track.info/upd8"
```

## Suspicious Links or Keywords

- Sender is a random 10-digit mobile number, not a verified short code that legitimate carriers/postal services typically use for automated alerts.
- Domain `usps-redelivery-track.info` — combosquatting (real brand name "USPS" combined with a plausible-sounding but unofficial phrase) on an `.info` TLD, which real postal services do not use for tracking.
- Leetspeak shortener **"upd8"** — common in SMS phishing to fit character limits while still reading as urgent.
- Time pressure: **"within 24hrs"** and loss-aversion framing: **"avoid return-to-sender."**

## Red Flags Found

| Flag | Present? | Notes |
|---|---|---|
| Lookalike / Spoofed Domain | ✅ | Combosquatted "USPS" brand on unofficial domain |
| Urgent Bypass Request | ⚠️ Partial | Time pressure without a bypass of internal process (not applicable to consumer SMS) |
| Fabricated Activity Alert | ✅ | Fake delivery failure notice |
| Emotional/Authority Pressure | ✅ | Loss aversion (package returned) |

**Score: 3 + 1 + 2 + 2 = 8**

## Why It's Unsafe

**Smishing** exploits the fact that mobile browsers often truncate or hide full URLs, and that people are conditioned to expect delivery texts. The domain doesn't belong to any postal carrier, and the request to "update delivery details" is actually a credential/payment-harvesting page in disguise — many smishing kits ask for a small "redelivery fee" via card details once the victim lands on the page. The urgency (24-hour window) is calibrated to prevent the recipient from pausing to check the tracking number against the carrier's real app.

## Verdict

⚠️ **Suspicious → escalates to Malicious on click.** Do not tap the link. Verify directly through the carrier's official app or website using the tracking number from the original purchase confirmation — never a link inside the text itself.
