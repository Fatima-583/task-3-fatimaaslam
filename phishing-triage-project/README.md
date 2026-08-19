# 🎣 Phishing Awareness Analysis — Project 3
### DecodeLabs Cyber Security Internship | Detection Phase

> **Goal:** Analyze sample emails/messages to identify phishing attempts — spotting suspicious links/keywords, listing red flags, and explaining *why* each message is unsafe — then package the findings into a reusable triage toolkit.

---

## 📌 Project Overview

The modern attack surface isn't the network firewall — it's the human inbox. This project builds a **non-expert phishing triage system**: a set of analyzed sample messages, a scored red-flag checklist, and a decision tree that turns "something feels off about this email" into a clear, repeatable action (Close / Warn / Escalate).

**Role simulated:** Cybersecurity Analyst, Detection & Awareness track
**Key skills demonstrated:** Threat analysis, social-engineering pattern recognition, email header inspection, URL/domain forensics, security documentation

---

## 📁 Repository Structure

```
phishing-triage-project/
│
├── README.md                     ← you are here
├── docs/
│   ├── 01_threat_taxonomy.md     ← phishing types explained (mass/spear/whaling/smishing/vishing/quishing)
│   ├── 02_red_flag_checklist.md  ← master 11-point red flag checklist + scoring rubric
│   ├── 03_decision_tree.md       ← triage decision tree (Mermaid diagram + text SOP)
│   └── 04_lessons_learned.md     ← reflection / what I'd add next
│
├── samples/
│   ├── sample_01_mass_phishing.md
│   ├── sample_02_spear_phishing.md
│   ├── sample_03_whaling_bec.md
│   ├── sample_04_smishing.md
│   ├── sample_05_vishing_toad.md
│   └── sample_06_quishing_qr.md
│
└── assets/
    └── decision_tree.png          ← (optional) rendered diagram, see docs/03
```

Each file in `/samples` follows the same **analysis template**:

1. **The Message** (reconstructed/fictional sample — safe to view, no live links)
2. **Suspicious Links or Keywords** identified
3. **Red Flags Found** (mapped to the master checklist in `docs/02`)
4. **Why It's Unsafe** — plain-language explanation of the attacker's technique and psychology
5. **Verdict** — Safe / Suspicious / Malicious, per the triage decision tree

> ⚠️ **Note on samples:** All sample messages in this repo are original, fictional reconstructions written for training purposes. No real company credentials, real victims, or functional malicious links/domains are included anywhere in this repository.

---

## 🧠 Methodology

Every sample was evaluated against three layers, matching real-world triage practice:

| Layer | What's Checked |
|---|---|
| **Technical** | Sender/domain mismatch, header spoofing (SPF/DKIM/DMARC gaps), lookalike domains (typosquatting, homoglyphs, combosquatting), attachment types |
| **Psychological** | Which cognitive trigger is being exploited — Authority, Urgency, Curiosity, or Fear/Greed |
| **Contextual** | Does the request match how this sender normally communicates? Is it asking to bypass a normal process? |

---

## ✅ Deliverables Checklist (maps to project requirements)

- [x] Analyzed 6 sample phishing messages across email, SMS, voice, and QR vectors
- [x] Identified suspicious links/keywords in each sample
- [x] Listed red flags per sample, tied back to a master checklist
- [x] Explained *why* each message is unsafe (technique + psychology)
- [x] Built a reusable triage decision tree (Safe → Close / Suspicious → Warn / Malicious → Block & Escalate)
- [x] Documented a "Pause, Verify, Report" SOP for end users

---

## 🚀 How to Use This Repo

1. Read `docs/01_threat_taxonomy.md` for the background on phishing categories.
2. Walk through each file in `/samples` — each is a self-contained mini case study.
3. Use `docs/02_red_flag_checklist.md` as a scoring rubric for any *new* message you want to triage.
4. Follow `docs/03_decision_tree.md` to reach a final Safe/Suspicious/Malicious verdict and action.

---

## 🛠️ Tech/Tools

- Markdown for documentation (portable, diff-friendly, GitHub-renders natively)
- [Mermaid.js](https://mermaid.js.org/) for the decision-tree diagram (renders directly in GitHub)
- No live URLs, no real malware, no executable payloads — this is an **analysis and awareness** project, not a red-team toolkit

---

## 👤 Author

Batch 2026 · DecodeLabs Industrial Training Kit · Project 3 of the Cyber Security track

---

## 📄 License

MIT — feel free to reuse this checklist/decision-tree structure for your own security awareness training.
