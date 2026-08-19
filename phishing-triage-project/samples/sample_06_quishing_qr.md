# Sample 06 — Quishing (QR Code Phishing)

**Channel:** Physical poster / PDF flyer with embedded QR code
**Category:** Quishing

## The Message

```
[Flyer posted near office elevator bank]

"⚠️ Account Recovery Required
Your workspace account will be suspended due to a security policy
update. Scan the QR code below with your phone to verify your
identity and restore access before end of day."

           [QR CODE]

  IT Security Team
```

*(QR code, when decoded, resolves to:* `hxxps://workspace-secure-recovery[.]com/verify?id=4471` *— fictional/defanged for this exercise.)*

## Suspicious Links or Keywords

- QR-encoded URL uses a domain (`workspace-secure-recovery.com`) unrelated to the real company or any real identity provider (Okta, Google Workspace, Microsoft Entra, etc.).
- The phrase **"scan with your phone"** is itself a red flag in a workplace setting — legitimate IT security changes are communicated via email/intranet, not printed posters with QR codes.
- No named point of contact, no ticket number, no way to verify the poster's origin.
- Deliberately vague authority (**"IT Security Team"**) with no named individual or extension to call back.

## Red Flags Found

| Flag | Present? | Notes |
|---|---|---|
| Lookalike / Spoofed Domain | ✅ | Domain unrelated to real IdP |
| QR Code Redirect | ✅ | Defining characteristic |
| Fabricated Activity Alert | ✅ | Invented "security policy update" |
| Emotional/Authority Pressure | ✅ | Vague "IT Security" authority, deadline pressure |

**Score: 3 + 2 + 2 + 2 = 9**

## Why It's Unsafe

**Quishing** deliberately pushes the victim from a well-defended desktop environment (with URL previews, corporate DNS filtering, and antivirus) onto a personal mobile device, where link previews are often truncated or absent and security tooling is typically lighter. A QR code also can't be "hovered" to preview the destination the way a desktop link can, removing one of the most basic self-defense habits people rely on. Because it's posted physically, it also bypasses email security gateways entirely.

## Verdict

🛑 **Malicious** — Do not scan. Report the physical poster to building security/facilities and to IT. Verify any account-suspension claim by logging into the account portal directly (typed manually, not scanned) or contacting IT through a known internal channel.
