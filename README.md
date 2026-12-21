<div align="center">

![Worldsleaks — cybersecurity and creative engineering](assets/profile-banner.jpg)

# Worldsleaks

### Security Operations · Incident Response · DFIR

*Turning security telemetry into reliable investigations and building tools that make the work better.*

[![GitHub](https://img.shields.io/badge/GitHub-Worldsleaks-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/Worldsleaks)
[![X](https://img.shields.io/badge/X-%40Worldsleaks-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/Worldsleaks)
[![Achievements](https://img.shields.io/badge/GitHub-Achievements-8957e5?style=flat-square&logo=github&logoColor=white)](https://github.com/Worldsleaks?tab=achievements)

</div>

## About me

I'm a cybersecurity professional working across **Security Operations, Incident Response and Digital Forensics**. My focus is evidence-driven investigation, endpoint and network telemetry, threat hunting, detection logic and repeatable security automation.

Beyond cybersecurity, I build software and interactive experiences, especially projects at the intersection of technology, creativity and Japanese language learning.

## Featured cybersecurity projects

### [ArtifactHog](https://github.com/Worldsleaks/ArtifactHog)

**AI-ready Enterprise Incident Response · cross-platform acquisition, verification, detection, threat intelligence, custody and MCP**

[![Windows CI](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-windows.yml/badge.svg)](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-windows.yml)
[![Linux CI](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-linux.yml/badge.svg)](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-linux.yml)
[![Verify CI](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-verify.yml/badge.svg)](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-verify.yml)
[![Analyst CI](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-analyst.yml/badge.svg)](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-analyst.yml)
[![Stable release](https://img.shields.io/github/v/release/Worldsleaks/ArtifactHog?style=flat-square)](https://github.com/Worldsleaks/ArtifactHog/releases/latest)
[![Native desktop CI](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-desktop.yml/badge.svg)](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-desktop.yml)
[![Stars](https://img.shields.io/github/stars/Worldsleaks/ArtifactHog?style=flat-square&logo=github)](https://github.com/Worldsleaks/ArtifactHog/stargazers)

A toolkit for authorized live evidence acquisition and offline forensic analysis. Independent Windows and Linux collectors share a versioned evidence contract. Offline analysis links findings to verified source records, supports local SQLite case investigation, multi-host candidate correlation, detection and threat-intelligence enrichment, and preserves a local read-only MCP interface.

| Component | Capabilities |
| :--- | :--- |
| **Windows collector** | PowerShell 5.1/7; Quick, Standard and Deep profiles; system, process, network, persistence and expanded native EVTX acquisition; UTC timestamps |
| **Linux collector** | Static Go executable; process, CPU tick samples, system, network, services, structured journal and bounded rotated logs; four architecture builds; Quick, Standard and Deep profiles; opt-in socket inode/PID correlation |
| **AI-ready evidence** | Headless offline JSONL export by forensic category, independent chunks with case context, original and derived SHA-256, explicit collection coverage and opt-in real identifiers; no external AI dependency or upload |
| **Enterprise IR** | Additive cryptomining, SSH intrusion, web compromise and ransomware profiles; verified multihost AI bundle with shared pseudonyms, source-time timeline, bilingual HTML and candidate correlation; offline SIEM plans and paginated MCP coverage/findings |
| **Deep Forensics & AI review** | Bounded extracted SCCA/MFT/USN, external normalized registry/ESE CSV, Linux audit and web timeline, verified ChronoForge exchange and evidence-bound offline AI review |
| **ArtifactHog Verify** | Read-only integrity validation of sealed directories and ZIPs on Windows, Linux and macOS; SHA-256, path checks, v1 status-envelope validation and machine-readable results |
| **Analyst engine** | Native EVTX decoding, UTC timelines, candidate socket/PID links, conservative Sigma evaluation with declared MITRE ATT&CK mappings and explicit collection/parser limitations, offline MISP IP enrichment, same-host comparison and HTML/CSV/JSON reports |
| **Case investigations** | Local SQLite case index, verified multi-host imports, bounded shared-IP and registered file-hash candidates, sixteen local persistence/anomaly/authentication candidate rules, analyst review history and executive/technical reports in English and Spanish |
| **Desktop workspace** | Standalone Windows/Linux x64 desktop (Python/Tk bundled), verified acquisition imports, timeline and finding review, IOC registration, bounded cross-host correlation and bilingual report generation |
| **SOC & threat intelligence** | Opt-in authenticated MISP, Google SecOps Chronicle v1 UDM IP pivots and VirusTotal/Google Threat Intelligence (Mandiant), Microsoft Sentinel Logs and Defender XDR advanced hunting IP/SHA-256 pivots; explicit consent and bounded read-only queries |
| **Custody & interoperability** | Native age X25519 archive encryption, detached Ed25519 manifest signatures, Timesketch CSV/JSONL and ECS-compatible NDJSON subset |
| **MCP** | Local stdio, read-only verified case catalogue, paginated timeline search and evidence references; explicit model-access consent |
| **Release engineering** | Native x64 desktop builds, actual-verifier synthetic forensic campaigns, checksums, scoped CycloneDX SBOM, build dependency manifests and gated provenance |

[Explore ArtifactHog](https://github.com/Worldsleaks/ArtifactHog) · [English user guide](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/USER_GUIDE.md) · [Case management guide](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/CASE_GUIDE.md) · [Desktop & bilingual reports](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/GUI_GUIDE.md) · [Analyst & MCP](https://github.com/Worldsleaks/ArtifactHog/tree/main/analyst) · [Verify](https://github.com/Worldsleaks/ArtifactHog/tree/main/verify) · [Evidence contract](https://github.com/Worldsleaks/ArtifactHog/tree/main/schemas) · [Roadmap](https://github.com/Worldsleaks/ArtifactHog/blob/main/ROADMAP.md) · [Microsoft connectors](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/MICROSOFT_GUIDE.md) · [Forensic validation](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/VALIDATION.md) · [Enterprise Linux replay](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/LINUX_REPLAY_GUIDE.md) · [Collector-only and artifact review](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/ARTIFACT_GUIDE.md) · [CI downloads](https://github.com/Worldsleaks/ArtifactHog/actions)

*Public repository · 3.23.0 stable suite · collector/verifier components retain RC versions · PR #31 and all 22 release jobs passed; authorized live tenant and representative enterprise endpoint validation remain pending.*

[Download 3.23.0](https://github.com/Worldsleaks/ArtifactHog/releases/tag/v3.23.0) · [Deep Forensics & AI review](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/DEEP_FORENSICS_GUIDE.md) · [Enterprise Incident Response guide](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/ENTERPRISE_GUIDE.md) · [AI-ready evidence guide](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/AI_READY_GUIDE.md) · [Release source and build instructions](https://github.com/Worldsleaks/ArtifactHog/blob/main/RELEASING.md)

### [ChronoForge](https://github.com/Worldsleaks/chronoforge)

**Evidence-first forensic timeline engineering · local investigation and AI-ready evidence**

<a href="https://github.com/Worldsleaks/chronoforge"><img src="https://raw.githubusercontent.com/Worldsleaks/chronoforge/main/assets/chronoforge-banner.jpg" alt="ChronoForge — forensic timeline engineering" width="520"></a>

[![CI](https://github.com/Worldsleaks/chronoforge/actions/workflows/ci.yml/badge.svg)](https://github.com/Worldsleaks/chronoforge/actions/workflows/ci.yml) [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/Worldsleaks/chronoforge) [![License](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square)](https://github.com/Worldsleaks/chronoforge/blob/main/LICENSE)

An offline DFIR investigation engine that complements ArtifactHog: it normalizes heterogeneous evidence, builds an indexed SQLite timeline and enables source-linked investigation and privacy-minimized AI exports. Use the CLI independently or browse the local graphical workspace.

- **Native artifacts:** EVTX (including an explicit precision-preserving adapter), NTFS MFT with sequence-aware path candidates, standard compressed MAM/Prefetch, browser history and source exports.
- **Investigation:** precise UTC timeline, scoped queries, correlation leads, process lineage, source SHA-256, import coverage and analyst notes stored outside the sealed case.
- **AI-assisted DFIR:** bounded pseudonymized JSONL chunks, coverage, citation IDs and verified ArtifactHog derivative imports; no external API or automatic upload.
- **Validation:** 951 events in a verified seven-source public fixture replay; separate 1.1M-event synthetic benchmark (~2,671 events/s, ~43.5 MiB peak process RSS). See the documented limitations and methodology.

[Explore ChronoForge](https://github.com/Worldsleaks/chronoforge) · [Validation](https://github.com/Worldsleaks/chronoforge/blob/main/docs/VALIDATION.md) · [AI analysis](https://github.com/Worldsleaks/chronoforge/blob/main/docs/AI_ANALYSIS.md) · [Roadmap](https://github.com/Worldsleaks/chronoforge/blob/main/docs/ROADMAP.md)

*Public repository · 0.4.1 · MIT · CLI and local GUI*

## Research direction · Model Context Protocol (MCP)

ArtifactHog includes a local-first read-only MCP server for verified offline evidence. Collection and investigation are separate workflows: native endpoint collectors produce sealed individual files with a SHA-256 catalog, while the optional desktop supports direct artifact review or multi-host cases. Local review copies require explicit privacy review; no automatic AI transfer. Current 3.23.0 workflows include bounded external Linux replay, evidence-linked audit and web observations, conservative source-time handling, limited offline Windows artifact readers, verified ChronoForge export and bilingual offline AI review with exact reference validation. External exports are explicitly unverified. ArtifactHog supports expanded offline Sigma detections with MITRE ATT&CK tags, local MISP enrichment and separate opt-in authenticated MISP, Google SecOps, VirusTotal/Google Threat Intelligence and Microsoft Sentinel/Defender XDR workflows. The separate local case CLI and standalone desktop workspace manage verified multi-host investigations, candidate findings, analyst review history and bilingual reports without exposing write operations through MCP. I'm researching additional MCP workflows for reproducible detection testing and controlled SOC investigation. Provider integrations have synthetic API contract tests and explicit incomplete-result handling; authorized tenant validation is pending. Future projects are research directions, not announced products. The design priorities are least privilege, explicit consent, auditability and synthetic test data.

## Currently building

<table>
<tr>
<td width="50%" valign="top">

### 🌸 Nihongo Life · 日本語ライフ

![Godot](https://img.shields.io/badge/Godot_4-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![In development](https://img.shields.io/badge/In_development-2EA043?style=flat-square)

An offline 2D life simulator set in a fictional Japanese neighborhood, where players learn Japanese through daily activities, conversations, relationships and contextual language practice.

**Focus:** game systems, narrative design, immersive learning and kanji.

*Private repository · PC game*

</td>
<td width="50%" valign="top">

### 光 Hikari Academy

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-222222?style=flat-square&logo=supabase&logoColor=3ECF8E)

A cross-device Japanese learning web application for Spanish-speaking beginners, with guided N5 study, adaptive spaced repetition and interactive exercises.

**Focus:** vocabulary, grammar, listening, handwriting and personal learning progress.

*Private repository · Web application in development*

</td>
</tr>
</table>

## Other cybersecurity work

### [Bug Bounty Hub](https://github.com/Worldsleaks/BugBountyHub)

A public knowledge-sharing project dedicated to web application security, auditing and defensive hardening.

## Technical focus

| Security & DFIR | Engineering & development |
| :--- | :--- |
| Security Operations & alert triage | PowerShell, Go, Python & Bash |
| Incident response & endpoint forensics | Git, CI/CD and reproducible testing |
| Threat hunting & detection logic | Web development and game engineering |
| SIEM, EDR & network telemetry | Automation, MCP integrations & evidence-oriented tooling |

### Toolbox

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-343434?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-222222?style=flat-square&logo=supabase&logoColor=3ECF8E)

---

<div align="center">

**Curiosity. Evidence. Continuous learning.**

[Explore my repositories](https://github.com/Worldsleaks?tab=repositories) · [GitHub achievements](https://github.com/Worldsleaks?tab=achievements) · [Connect on X](https://x.com/Worldsleaks)

</div>
