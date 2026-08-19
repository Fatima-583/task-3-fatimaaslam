# Phishing Triage Decision Tree

This is the operational flow a non-expert employee (or a Tier-1 analyst) follows for every incoming suspicious message. It converts the red-flag checklist score (`docs/02_red_flag_checklist.md`) into one of three definitive outcomes.

## Diagram (Mermaid — renders natively on GitHub)

```mermaid
flowchart TD
    A[Incoming Suspicious Message] --> B{Check Sender & Domain}
    B -->|Domain matches known-good, no spoofing| C{Check Content & Requests}
    B -->|Lookalike / mismatched / spoofed domain| H[Malicious]

    C -->|No urgency, no sensitive request, no odd attachment| D[Safe]
    C -->|Some pressure language OR unfamiliar attachment, but no credential/payment request| E[Suspicious]
    C -->|Requests MFA code, password, payment change, or bypass of process| H

    D --> D1[Action: Close — no further steps]
    E --> E1[Action: Warn User — verify via secondary channel before any action]
    H --> H1[Action: Block Domain & Escalate to Security Team]

    style D fill:#8fbf8f,color:#000
    style E fill:#7a8fa8,color:#fff
    style H fill:#c76a4d,color:#fff
```

## Text-Based Standard Operating Procedure (SOP)

**Step 1 — Header & Sender Check**
- Expand the full email header. Compare the `From`, `Reply-To`, and `Return-Path` fields.
- Check the domain character-by-character, reading right-to-left from the first `/` to find the true root domain.
- ➜ If spoofed/lookalike → **skip to Malicious.**

**Step 2 — Content & Request Check**
- Does the message ask for credentials, MFA codes, or a payment/banking change? → **Malicious.**
- Does it pressure you to bypass a normal approval process or keep the request secret? → **Malicious.**
- Does it contain an unusual attachment type (`.iso`, `.js`, `.scr`) or a link that doesn't match the claimed destination on hover? → **Suspicious**, escalate if attachment was opened.
- Is it a generic notification with a mismatched but non-critical anomaly (odd formatting, slight urgency)? → **Suspicious.**
- No anomalies found anywhere? → **Safe.**

**Step 3 — Actionable Outcome (every triage event must end here)**

| Verdict | Action |
|---|---|
| ✅ Safe | Close the ticket. No further action. |
| ⚠️ Suspicious | Warn the user. Advise them not to click/reply. Verify intent via a separate, known-good channel. |
| 🛑 Malicious | Block the sending domain at the mail gateway. Escalate to the security team. Purge from other inboxes. Do not engage with the sender under any circumstances. |

## Why This Design

- **No dead ends.** Every branch resolves to one of three concrete actions — nobody is left thinking "I guess I'll just... watch it?"
- **Two checkpoints, not one.** Sender/domain forensics catch technical spoofing; content/request analysis catches social-engineering payloads that ride on an otherwise-clean domain (e.g. a compromised legitimate account).
- **Bias toward escalation.** Any single high-severity flag (credential request, payment change, bypass request) short-circuits straight to Malicious, regardless of how "clean" the rest of the message looks — matching how real BEC (Business Email Compromise) attacks succeed by looking mundane everywhere except one sentence.
