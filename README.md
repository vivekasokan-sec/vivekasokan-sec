### Hi, I'm Vivek Asokan 👋

**Security researcher and red teamer** at a Fortune 500 company, 15+ years in offensive security.

My path: **infrastructure pentesting → web and API → IoT and OT → red teaming.** This profile is where I publish free, open-source tools, each one built to be tested, reproducible and clear about its scope.

> **Authorized use only.** Every tool here is for defence, research, or testing you are authorized to perform. Each repo has a disclaimer, a VALIDATION.md describing its methodology, and a "known limits" section.

## 12 tools in 4 themes

### AI agent security
_The agent attack surface: MCP servers, agent permissions and the CI pipelines around them._

- [**mcp-abuse-harness**](https://github.com/vivekasokan-sec/mcp-abuse-harness): A lab harness that tests MCP servers for tool poisoning, hidden instructions and unsafe tool behaviour.
- [**agent-permission-lint**](https://github.com/vivekasokan-sec/agent-permission-lint): Lints AI agent and MCP configs for wide filesystem scopes, plaintext secrets, unpinned packages and cleartext endpoints.
- [**gha-permission-audit**](https://github.com/vivekasokan-sec/gha-permission-audit): Audits GitHub Actions workflows for risky settings: unpinned actions, broad permissions, `pull_request_target`, script injection.

### Post-quantum readiness
_Find where classical crypto lives, check hybrid TLS, and make migration possible._

- [**cbom-quantum-scan**](https://github.com/vivekasokan-sec/cbom-quantum-scan): Builds a cryptography bill of materials (CBOM) and flags quantum-vulnerable and weak crypto, with harvest-now-decrypt-later priority.
- [**pqc-handshake-check**](https://github.com/vivekasokan-sec/pqc-handshake-check): Checks whether TLS endpoints negotiate hybrid post-quantum key exchange (X25519MLKEM768).
- [**crypto-agility-lint**](https://github.com/vivekasokan-sec/crypto-agility-lint): Lints code for hard-coded crypto that blocks migration.

### Identity and Active Directory
_Attack paths, Kerberos telemetry and the non-human accounts nobody owns._

- [**ad-attack-path-audit**](https://github.com/vivekasokan-sec/ad-attack-path-audit): Finds risky AD ACL and AD CS attack paths.
- [**kerberos-telemetry-map**](https://github.com/vivekasokan-sec/kerberos-telemetry-map): Maps Kerberos attacks to the telemetry that detects them.
- [**nhi-sprawl-audit**](https://github.com/vivekasokan-sec/nhi-sprawl-audit): Audits non-human identities (service accounts, keys) for staleness, no rotation and over-privilege.

### Detection and response
_Triage faster, prove detections work, and merge scanner output._

- [**rapid-response-kit**](https://github.com/vivekasokan-sec/rapid-response-kit): Offline CVE triage using NVD, CISA KEV and EPSS.
- [**sigma-test-bench**](https://github.com/vivekasokan-sec/sigma-test-bench): Tests Sigma detection rules against labelled logs, with lint, JUnit and SARIF output.
- [**sarif-merge**](https://github.com/vivekasokan-sec/sarif-merge): Merges and de-duplicates SARIF results from multiple scanners.

Each repo ships `make verify`, SHA-pinned CI, CodeQL, Scorecard, an SBOM and attestations, a demo and beginner notes. See each repo's VALIDATION.md for the evaluation methodology.

## Field notes

[**field-notes**](https://github.com/vivekasokan-sec/field-notes): 16 short, sourced notes on recent attacks and how to defend against them (AI agents, post-quantum, identity, detection). New notes every week.

## Certifications

OSCP · CRTE · CRTO · and 12+ more

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vivek%20Asokan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vivek-asokan-02185a2b/)

