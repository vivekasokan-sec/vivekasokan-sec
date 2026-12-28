<h1 align="center">Vivek Asokan</h1>
<p align="center"><b>Security researcher and red teamer at a Fortune 500 company</b><br/>I build free, tested, open-source security tools and write short, sourced notes on current attacks.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vivek-asokan-02185a2b/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Vivek%20Asokan-0A66C2?logo=linkedin&logoColor=white"/></a>
  <a href="#the-12-tools"><img alt="12 tools" src="https://img.shields.io/badge/open--source%20tools-12-2ea44f"/></a>
  <a href="https://github.com/vivekasokan-sec/field-notes"><img alt="16 field notes" src="https://img.shields.io/badge/field%20notes-16-2ea44f"/></a>
  <img alt="15+ years" src="https://img.shields.io/badge/experience-15%2B%20years-555555"/>
  <img alt="OSCP, CRTE, CRTO" src="https://img.shields.io/badge/OSCP%20%C2%B7%20CRTE%20%C2%B7%20CRTO-555555"/>
</p>

> **Authorized use only.** Every tool here is for defence, research, or testing you are authorized to perform. Each repo has a disclaimer, a `VALIDATION.md` describing its methodology, and a "known limits" section.

## What I work on

My career runs from **infrastructure penetration testing** to **web and API testing**, then **IoT and OT security**, and now **red teaming**. Attackers do not care which layer a weakness sits in, so my work follows the attack path across layers.

The tools on this page cover four areas where I see a gap between attacker tradecraft and defender tooling:

- **AI agent and MCP security**: what an agent is allowed to do, and what a poisoned tool can make it do.
- **Post-quantum and crypto agility**: finding where classical cryptography lives, and making migration possible.
- **Identity and Active Directory**: attack paths, Kerberos telemetry, and the non-human accounts nobody owns.
- **Detection engineering and response**: proving detections work, triaging CVEs, and merging scanner output.

Every tool ships with tests, a one-command check (`make verify`), a demo, and plain-English notes for beginners.

## The 12 tools

### AI agent and MCP security

| Tool | What it does |
|---|---|
| [mcp-abuse-harness](https://github.com/vivekasokan-sec/mcp-abuse-harness) | Tests MCP servers for tool poisoning and abuse in a lab you control. |
| [agent-permission-lint](https://github.com/vivekasokan-sec/agent-permission-lint) | Lints AI agent permission configs for over-broad tool access and risky defaults. |
| [gha-permission-audit](https://github.com/vivekasokan-sec/gha-permission-audit) | Audits GitHub Actions workflows: unpinned actions, broad permissions, `pull_request_target`, script injection. |

### Post-quantum and crypto agility

| Tool | What it does |
|---|---|
| [cbom-quantum-scan](https://github.com/vivekasokan-sec/cbom-quantum-scan) | Builds a cryptography bill of materials (CBOM) and flags quantum-vulnerable crypto. |
| [pqc-handshake-check](https://github.com/vivekasokan-sec/pqc-handshake-check) | Checks whether TLS endpoints negotiate hybrid post-quantum key exchange (X25519MLKEM768). |
| [crypto-agility-lint](https://github.com/vivekasokan-sec/crypto-agility-lint) | Finds hard-coded cryptography that blocks migration. |

### Identity and Active Directory

| Tool | What it does |
|---|---|
| [ad-attack-path-audit](https://github.com/vivekasokan-sec/ad-attack-path-audit) | Finds risky AD ACL and AD CS attack paths. Read-only. |
| [kerberos-telemetry-map](https://github.com/vivekasokan-sec/kerberos-telemetry-map) | Maps Kerberos attacks to the telemetry that detects them. |
| [nhi-sprawl-audit](https://github.com/vivekasokan-sec/nhi-sprawl-audit) | Audits non-human identities (service accounts, keys) for staleness, missing rotation and over-privilege. |

### Detection engineering and response

| Tool | What it does |
|---|---|
| [sigma-test-bench](https://github.com/vivekasokan-sec/sigma-test-bench) | Tests Sigma detection rules against labelled logs before they ship. |
| [rapid-response-kit](https://github.com/vivekasokan-sec/rapid-response-kit) | Offline CVE triage using NVD, CISA KEV and EPSS. |
| [sarif-merge](https://github.com/vivekasokan-sec/sarif-merge) | Merges and de-duplicates SARIF results from several scanners. |

## Latest field notes

[**field-notes**](https://github.com/vivekasokan-sec/field-notes) holds 16 short notes on recent attacks. Each one covers what happened, how the attack works at a conceptual level, how to detect it, how to reduce the risk, and a MITRE mapping, with every claim sourced.

Newest set (detection and response):

- [ClickFix: the user runs the payload, so detect the Run dialog](https://github.com/vivekasokan-sec/field-notes/blob/main/2027-m04-detection-response/01-clickfix-run-dialog-detection.md)
- [Device code phishing: the user signs in on the real page, the attacker gets the token](https://github.com/vivekasokan-sec/field-notes/blob/main/2027-m04-detection-response/02-device-code-phishing-storm-2372.md)
- [EDR killers and vulnerable drivers: when the blocklist matches hashes and the attacker changes them](https://github.com/vivekasokan-sec/field-notes/blob/main/2027-m04-detection-response/03-byovd-edr-killer-truesight.md)
- [SesameOp: a backdoor that used an AI platform's Assistants API as its command channel](https://github.com/vivekasokan-sec/field-notes/blob/main/2027-m04-detection-response/04-sesameop-ai-api-as-c2.md)

Earlier sets: [AI agent security](https://github.com/vivekasokan-sec/field-notes/tree/main/2027-m01-ai-agent-security) · [post-quantum](https://github.com/vivekasokan-sec/field-notes/tree/main/2027-m02-post-quantum) · [identity and AD](https://github.com/vivekasokan-sec/field-notes/tree/main/2027-m03-identity-ad)

## Certifications

21 industry certifications and training credentials across offensive security, red teaming, AI and cloud. The main ones:

| Area | Certifications |
|---|---|
| **Red teaming and offensive** | OSCP (OffSec, 2017) · CRTE (Altered Security, 2025) · CRTO · Malware Development Essentials (SEKTOR7, 2026) · ECSA (EC-Council) · CEH (EC-Council) |
| **AI, cloud and DevSecOps** | Proofpoint Certified AI Agent Security Specialist (2026) · Azure Fundamentals (Microsoft) · Attacking CI/CD Environments (Nullcon) · Container Security (INE) |
| **IoT, OT and mobile** | Certified IoT Penetration Tester (Attify) · Advanced Mobile Exploitation, Android and iOS (Attify) · ICS/SCADA Cyber Security (EC-Council) |
| **AppSec and purple team** | CASE Java (EC-Council) · Foundations of Breach & Attack Simulation (AttackIQ) |

Recognition: Hall of Fame, NCIIPC India bug hunting (2019). Full list on [LinkedIn](https://www.linkedin.com/in/vivek-asokan-02185a2b/).

## What's coming in 2027

- **Every month:** 3 new open-source tools and 4 field notes, plus upgrades that take today's tools to v1.0.
- **Book:** [Hands-On Ethical Hacking](https://www.amazon.in/dp/B0HWLJ9F8D) — available on Amazon.
- **A personal website:** coming soon.

## Get in touch

- **Questions, ideas and feedback on a tool:** open a thread in that repo's **Discussions** tab, for example [mcp-abuse-harness Discussions](https://github.com/vivekasokan-sec/mcp-abuse-harness/discussions).
- **Professional contact:** [LinkedIn](https://www.linkedin.com/in/vivek-asokan-02185a2b/).
- **Security issue in one of my tools:** use the repo's private vulnerability reporting (Security tab, "Report a vulnerability").
