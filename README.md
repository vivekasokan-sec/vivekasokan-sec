### Hi, I'm Vivek Asokan 👋

**Security researcher and red teamer** at a Fortune 500 company, 15+ years in offensive security.

My path: **infrastructure pentesting → web and API → IoT and OT → red teaming.** This profile is where I publish free, open-source tools, each one built to be tested, validated and honest about its limits.

> **Authorized use only.** Every tool here is for defence, research, or testing you are authorized to perform. Each repo has a disclaimer, a VALIDATION.md and a "known limits" section.

## 12 tools in 4 themes

### AI agent security
_The agent attack surface: MCP servers, agent permissions and the CI pipelines around them._

- [**mcp-abuse-harness**](https://github.com/vivekasokan-sec/mcp-abuse-harness): Tests MCP servers for tool poisoning and abuse. **13 lab findings · 1/24 false positives · 2 known misses**
- [**agent-permission-lint**](https://github.com/vivekasokan-sec/agent-permission-lint): Lints AI agent permission configs. **45 public-corpus findings · 1 false positive**
- [**gha-permission-audit**](https://github.com/vivekasokan-sec/gha-permission-audit): Audits GitHub Actions workflows for risky settings: unpinned actions, broad permissions, `pull_request_target`, script injection. **39/39 labelled · pin rule: 0 misses, 0 false positives on 743 public workflows**

### Post-quantum readiness
_Find where classical crypto lives, check hybrid TLS, and make migration possible._

- [**cbom-quantum-scan**](https://github.com/vivekasokan-sec/cbom-quantum-scan): Builds a cryptography bill of materials (CBOM) and flags quantum-vulnerable crypto. **82/82 labelled · 0 false positives · 4 misses on 635 public files**
- [**pqc-handshake-check**](https://github.com/vivekasokan-sec/pqc-handshake-check): Checks whether TLS endpoints negotiate hybrid post-quantum key exchange (X25519MLKEM768). **49/49 labelled · lab 10/10**
- [**crypto-agility-lint**](https://github.com/vivekasokan-sec/crypto-agility-lint): Lints code for hard-coded crypto that blocks migration. **46/46 labelled · 0/24 false positives · 23/32 on a public hand check**

### Identity and Active Directory
_Attack paths, Kerberos telemetry and the non-human accounts nobody owns._

- [**ad-attack-path-audit**](https://github.com/vivekasokan-sec/ad-attack-path-audit): Finds risky AD ACL and AD CS attack paths. **Samba AD lab 12/12 · 0 false positives**
- [**kerberos-telemetry-map**](https://github.com/vivekasokan-sec/kerberos-telemetry-map): Maps Kerberos attacks to the telemetry that detects them. **20/20 labelled · false positives 7/32 (21.9%), disclosed**
- [**nhi-sprawl-audit**](https://github.com/vivekasokan-sec/nhi-sprawl-audit): Audits non-human identities (service accounts, keys) for staleness, no rotation and over-privilege. **32/32 labelled · 0/45 false positives · lab 8/8**

### Detection and response
_Triage faster, prove detections work, and merge scanner output._

- [**rapid-response-kit**](https://github.com/vivekasokan-sec/rapid-response-kit): Offline CVE triage using NVD, CISA KEV and EPSS. **AUROC 0.82 (0.64 without EPSS) · 0 false “act now” calls · recall 0.30**
- [**sigma-test-bench**](https://github.com/vivekasokan-sec/sigma-test-bench): Tests Sigma detection rules against labelled logs. **28/28 labelled · 0 false positives · lab 6/6**
- [**sarif-merge**](https://github.com/vivekasokan-sec/sarif-merge): Merges and de-duplicates SARIF results from multiple scanners. **lab precision 55/55 · recall 0.90**

Every number above is from the repo's own VALIDATION.md, including the misses and false positives. Each repo ships `make verify`, SHA-pinned CI, CodeQL, Scorecard, an SBOM and attestations, a demo and beginner notes.

## Field notes

[**field-notes**](https://github.com/vivekasokan-sec/field-notes): 16 short, sourced notes on recent attacks and how to defend against them (AI agents, post-quantum, identity, detection). New notes every week.

## Certifications

OSCP · CRTE · CRTO · and 12+ more

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vivek%20Asokan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vivek-asokan-02185a2b/)

---
_Built with AI assistance; designed, reviewed and validated by Vivek Asokan, security researcher and red teamer._
