<div align="center">

<img src="assets/profile-banner.jpg" alt="Worldsleaks — cybersecurity and creative engineering" width="100%">

# Worldsleaks

### 🛡️ Cybersecurity Analyst · SOC · DFIR · Incident Response

**Evidence-driven investigations. Open-source tools. Local-first AI workflows.**

[![GitHub](https://img.shields.io/badge/GitHub-Worldsleaks-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Worldsleaks)
[![X](https://img.shields.io/badge/X-%40Worldsleaks-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Worldsleaks)
[![Achievements](https://img.shields.io/badge/Achievements-GitHub-8957e5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Worldsleaks?tab=achievements)

[🛠️ Projects](#projects) · [🧰 Tech stack](#tech-stack) · [🇯🇵 Japanese learning](#japanese-learning) · [🌸 Beyond cybersecurity](#beyond-cybersecurity)

</div>

---

## 🎯 What I do

| 🛡️ Security operations | 🔎 Digital forensics | ⚙️ Security engineering |
| :--- | :--- | :--- |
| Incident response, threat hunting, SIEM, EDR and network telemetry | Evidence acquisition, timeline reconstruction, artifact analysis and custody | Python, Go, PowerShell, automation, reproducible testing and AI-assisted investigations |

<a name="projects"></a>

## 🛠️ Featured projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Worldsleaks/ArtifactHog"><img src="https://raw.githubusercontent.com/Worldsleaks/ArtifactHog/main/assets/artifacthog-banner.png" alt="ArtifactHog — cross-platform digital forensics" width="100%"></a>

### 🐗 [ArtifactHog](https://github.com/Worldsleaks/ArtifactHog)

**Cross-platform DFIR & Enterprise Incident Response**

[![Release](https://img.shields.io/github/v/release/Worldsleaks/ArtifactHog?style=flat-square&label=release&color=2ea44f)](https://github.com/Worldsleaks/ArtifactHog/releases/latest)
[![Windows CI](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-windows.yml/badge.svg)](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-windows.yml)
[![Linux CI](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-linux.yml/badge.svg)](https://github.com/Worldsleaks/ArtifactHog/actions/workflows/validate-linux.yml)

- Independent Windows & Linux collectors.
- Verified evidence, SHA-256, custody and encrypted archives.
- Offline analyst CLI, desktop workspace and multi-host investigations.
- AI-ready exports, Sigma, threat intelligence and read-only MCP.
- Advanced Windows artifact readers, enterprise Linux app/container metadata and ChronoForge interoperability.
- Reproducible forensic corpus and evidence-bound AI hypothesis corroboration.

**v3.35.0 stable** · 22/22 release jobs passed; signed custody checkpoints, independent role-bound trust, two-party handoffs, restricted AI sharing and exact private citation binding. Not enterprise certification.

**[⬇️ Download v3.35.0](https://github.com/Worldsleaks/ArtifactHog/releases/tag/v3.35.0)** · [🛡️ Forensic Governance](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/GOVERNANCE_GUIDE.md) · [🔗 ChronoForge integration](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/CHRONOFORGE_GUIDE.md) · [📖 User guide](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/USER_GUIDE.md) · [🖥️ Multi-host investigation](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/MULTIHOST_GUIDE.md) · [🧭 Adaptive IR](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/ADAPTIVE_IR_GUIDE.md) · [🔎 Evidence quality](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/EVIDENCE_QUALITY_GUIDE.md)

</td>
<td width="50%" valign="top">

<a href="https://github.com/Worldsleaks/chronoforge"><img src="https://raw.githubusercontent.com/Worldsleaks/chronoforge/main/assets/chronoforge-banner.jpg" alt="ChronoForge — forensic timeline engineering" width="100%"></a>

### ⏱️ [ChronoForge](https://github.com/Worldsleaks/chronoforge)

**Forensic Investigation & Signed Case Review**

[![Version](https://img.shields.io/badge/version-0.9.0-2ea44f?style=flat-square)](https://github.com/Worldsleaks/chronoforge/blob/main/CHANGELOG.md)
[![CI](https://github.com/Worldsleaks/chronoforge/actions/workflows/ci.yml/badge.svg)](https://github.com/Worldsleaks/chronoforge/actions/workflows/ci.yml)
[![MIT](https://img.shields.io/badge/license-MIT-0d9488?style=flat-square)](https://github.com/Worldsleaks/chronoforge/blob/main/LICENSE)

- Indexed UTC timelines, native artifacts and 17 enterprise evidence profiles.
- Interactive multi-host graphs and evidence-linked ATT&CK candidates.
- Case comparison, executive/technical reporting and structured hypothesis checks.
- Eight local read-only MCP tools and privacy-minimized AI exports.
- Multi-signer Ed25519 analyst journal, signed checkpoints and review packages.
- Offline CLI and graphical investigation workspace.

**[🚀 Explore](https://github.com/Worldsleaks/chronoforge)** · [📖 Documentation](https://github.com/Worldsleaks/chronoforge/blob/main/README.md)

</td>
</tr>
</table>

## 🔗 My DFIR ecosystem

<div align="center">

**🐗 ArtifactHog — Collect & Verify** → **⏱️ ChronoForge — Investigate & Correlate** → **🧠 AI — Review & Explain**

</div>

Designed for authorized investigations: offline by default, verified source records, explicit consent, and no automatic upload of evidence. Analysts can work with individual artifacts, sealed cases, or independently usable AI-ready exports.

### 🛡️ BASTION Analyst — v0.6.0 (private development)

Local-first SOC/DFIR workstation for structured evidence intake, timeline and indicator triage, evidence-linked investigation planning, and explicitly approved local ArtifactHog/ChronoForge integration. Local read-only MCP with ten bounded tools, session pseudonyms, exact evidence lineage and local audit; Windows portable design. Development build, not a certified forensic or enterprise release.

<details>
<summary><b>📚 Technical documentation & research</b></summary>

- **ArtifactHog:** [Forensic Governance](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/GOVERNANCE_GUIDE.md) · [Advanced ChronoForge Integration](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/CHRONOFORGE_GUIDE.md) · [Multi-Host Forensic Investigation](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/MULTIHOST_GUIDE.md) · [Adaptive Incident Response](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/ADAPTIVE_IR_GUIDE.md) · [Evidence Quality & AI Intelligence](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/EVIDENCE_QUALITY_GUIDE.md) · [Advanced Forensics & Evidence Corroboration](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/ADVANCED_FORENSICS_GUIDE.md) · [AI-ready evidence](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/AI_READY_GUIDE.md) · [Deep forensics](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/DEEP_FORENSICS_GUIDE.md) · [Enterprise IR](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/ENTERPRISE_GUIDE.md) · [Artifact review](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/ARTIFACT_GUIDE.md) · [Case management](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/CASE_GUIDE.md) · [Desktop & reports](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/GUI_GUIDE.md)
- **Integrity & interoperability:** [Verifier](https://github.com/Worldsleaks/ArtifactHog/tree/main/verify) · [Evidence contract](https://github.com/Worldsleaks/ArtifactHog/tree/main/schemas) · [Analyst & MCP](https://github.com/Worldsleaks/ArtifactHog/tree/main/analyst) · [Microsoft connectors](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/MICROSOFT_GUIDE.md) · [Linux replay](https://github.com/Worldsleaks/ArtifactHog/blob/main/analyst/LINUX_REPLAY_GUIDE.md)
- **SOC & threat intelligence:** MISP, Google SecOps, VirusTotal/Google Threat Intelligence, Microsoft Sentinel and Defender XDR (opt-in, read-only, authorized integrations).
- **Release engineering:** [ArtifactHog roadmap](https://github.com/Worldsleaks/ArtifactHog/blob/main/ROADMAP.md) · [Build instructions](https://github.com/Worldsleaks/ArtifactHog/blob/main/RELEASING.md) · [CI downloads](https://github.com/Worldsleaks/ArtifactHog/actions)
- **ChronoForge:** [Enterprise evidence](https://github.com/Worldsleaks/chronoforge/blob/main/docs/ENTERPRISE_EVIDENCE.md) · [Attack reconstruction](https://github.com/Worldsleaks/chronoforge/blob/main/docs/ATTACK_RECONSTRUCTION.md) · [Signed case review](https://github.com/Worldsleaks/chronoforge/blob/main/docs/FORENSIC_CASE_MANAGEMENT.md) · [MCP](https://github.com/Worldsleaks/chronoforge/blob/main/docs/MCP.md) · [AI analysis](https://github.com/Worldsleaks/chronoforge/blob/main/docs/AI_ANALYSIS.md) · [Roadmap](https://github.com/Worldsleaks/chronoforge/blob/main/docs/ROADMAP.md)
- **Research direction:** controlled local MCP access, reproducible detection testing, evidence-bound AI review and privacy-preserving multi-host correlation.

</details>

<a name="tech-stack"></a>

## 🧰 Tech stack

**Languages & systems**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-343434?style=flat-square&logo=linux&logoColor=white)

**Engineering & creative development**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-222222?style=flat-square&logo=supabase&logoColor=3ECF8E)

<a name="japanese-learning"></a>

## 🇯🇵 Japanese learning ecosystem

<table>
<tr>
<td width="50%" valign="top">

### かな [KanaForge](https://github.com/Worldsleaks/kanaforge)

<a href="https://github.com/Worldsleaks/kanaforge"><img align="right" src="https://raw.githubusercontent.com/Worldsleaks/kanaforge/main/assets/kanaforge-logo.png" alt="KanaForge logo: an ivory anvil and vermilion brushstroke" width="108"></a>

**Open-source Japanese learning engine · MIT**

[![Version](https://img.shields.io/badge/version-0.32.1-2ea44f?style=flat-square)](https://github.com/Worldsleaks/kanaforge/blob/main/CHANGELOG.md)
[![MIT](https://img.shields.io/badge/license-MIT-0d9488?style=flat-square)](https://github.com/Worldsleaks/kanaforge/blob/main/LICENSE)

- 208 core hiragana/katakana entries and phonetics analysis.
- 2,561 active original Spanish-language practice exercises (2,191 in the initial kana stage), covering 12 lesson groups, 36 mastery anchors and 77 supplementary grammar subtopics.
- Versioned adaptive N5 diagnostics, 192 conjugation exercises and relative forgetting-priority estimates.
- 544 vocabulary records, 37 readings, 29 conversations, 36 optional listening scripts and 114 contextual kanji.
- 36 guided grammar topics with 72 annotated examples and common pitfalls; study is separate from scored practice.
- Editor-stage safeguards, curated answer alternatives, optional local feedback and 24 context variants linked to recent unresolved mistakes; historical banks and IDs preserved.
- Dependency-free JavaScript, Node.js CLI and offline-friendly library.
- 0.32.1: consistent explicit unaided competence evidence, cumulative ledger reconstruction and isolated native/reader stack pilot with KotobaBridge 0.9.1. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.32.1.md).
- 0.32.0: unified read-only competency evidence across 36 concepts, 144 anchors, 12 contextual targets and 8 held-out probes; independent recognition/production and separate denominators, no composite proficiency score. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.32.0.md).
- 0.31.1: host-owned outcome ledger, atomic conflict-safe cross-batch replay and bounded capacity, no automatic persistence or credit. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.31.1.md).
- 0.31.0: portable context handoff and outcome contracts, bounded conflict-safe batch normalization and indexed native Godot interoperability; ordinary catalogue and grading unchanged. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.31.0.md).
- 0.30.1: deterministic synthetic history audit (2,108 matrix/mixed histories), malformed-grade and assisted-recall evidence hotfixes, indexed KotobaBridge 0.7.2 parity; normal catalogue and cf-270 bank unchanged. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.30.1.md).
- 0.30.0: eight isolated first-recorded contextual transfer probes (four recognition/four production), same-skill prerequisites and 1/7/30-day family exposure gaps; normal catalogue and cf-270 bank unchanged. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.30.0.md).
- 0.29.0: separate foundation/context recall evidence at 1, 7 and 30 days; due-only contextual checks, no automatic credit, native KotobaBridge 0.7.0 interoperability; catalogue and cf-270 bank unchanged. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.29.0.md).
- 0.28.0: eight curated adaptive context routes covering 25 existing targets, schedule/reservation-aware proposals, conflict-safe outcome evidence; cf-270 bank and active catalogue unchanged. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.28.0.md).
- 0.27.0: five original everyday dialogues and 18 new beginner contextual reading/grammar exercises; strict verbatim reading evidence and subtitle context interoperability with KotobaBridge 0.6.0. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.27.0.md).
- 0.26.0: thirteen contextual vocabulary and grammar corrections; 192 conjugation forms checked against golden answers, 184 shared with KotobaBridge 0.5.2. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.26.0.md).
- 0.25.0: ten targeted Japanese/Spanish editorial revisions, two added valid answer alternatives, current bank `cf-250`; active totals and previous scoring preserved. [Deep scan](https://github.com/Worldsleaks/kanaforge/blob/main/docs/AUDIT-0.25.0.md).
- 0.24.0: deterministic portable curriculum manifest (12 lessons, 36 concepts, 144 anchors) and strict KotobaBridge v1 context request validation, using the existing planner without changing grades or scheduling. [Interop contract](https://github.com/Worldsleaks/kanaforge/blob/main/docs/INTEROPERABILITY.md).

- Repeatable editorial and grading audit covering active and historical exercises; append-only prompt corrections and canonical kana contrast diagnostics.

- Opt-in delayed transfer evidence across 24 original context pairs; independent practice, assistance, exam exposure and first recorded contextual checks remain distinct.

- Editorial contrast explanations for 48 exact distractors across 24 anchors, with outcome-only conceptual reinforcement recommendations.

- Cumulative evidence across 144 immutable course anchors at 1, 7 and 30 days, with optional diversified recall checks.
- Read-only evidence and optional reading-related practice selector for KotobaBridge: canonical, new or due targets, shared reservations and no reading credit.

**[Explore KanaForge](https://github.com/Worldsleaks/kanaforge)** · [Documentation](https://github.com/Worldsleaks/kanaforge/blob/main/README.md)

</td>
<td width="50%" valign="top">

### 光 [Hikari Academy](https://hikari-academy.vercel.app)

**Japanese study companion for Spanish-speaking beginners**

[![Production](https://img.shields.io/badge/production-4.0.0-2ea44f?style=flat-square)](https://hikari-academy.vercel.app)
[![Practice](https://img.shields.io/badge/practice-guest-52529b?style=flat-square)](https://hikari-academy.vercel.app/practice.html)

- 12 guided N5 lessons and 204 route steps linked to KanaForge 0.23.0, with integrated grammar, vocabulary, reading and optional listening practice.
- 36 guided grammar topics with 144 base practice targets, adaptive study recommendations, optional prerequisite support, and resumable focused practice based on shared readiness evidence.
- 97 contextual study materials (37 readings, 24 conversations, 36 listening scripts) with turn-by-turn rehearsal, recorded audio, and assistance-aware comprehension practice.
- Personalized 5/10/15/30-minute sessions, 7/30/90-day comparisons and adaptive diagnostic exams.
- Hikari 4.0: new Japanese editorial design across daily study, guided lessons, review, progress, reading and account screens; responsive desktop rail, tablet navigation and mobile bottom bar, with local WebP artwork and offline practice.
- Versioned exam replay and conflict-aware cross-device progress without storing typed answers.
- Tested direct PWA upgrades from 1.5.0, 2.9.2, 2.12.0 and 3.2.0 to 4.0.0 in Chromium and WebKit, preserving study history, retired paused items and offline sessions.
- Explicit feedback on valid alternatives and allowed formatting, with 24 contextual variants and no stored typed responses.
- Optional delayed context checks distinguish recognition, production and independent practice after at least 24 hours; no changes to the review scheduler or existing progress.

- Device-local study text enlargement, Japanese IME composition protection and accessible Japanese text spans.

- Optional concept-specific reinforcement, private immediate contrast feedback and resumable targeted practice.

- Cumulative checks over 144 grammar anchors, with distinct recognition/production evidence and 24-hour, 7-day and 30-day horizons.

- Unified optional study recommendations, shared exercise reservations and a four-stage learning methodology: understand, practice, recall and apply.
- Local KotobaBridge reader with explicit contextual reinforcement, Spanish glosses and read-only course evidence. New/due canonical practice requires confirmation; no stored reading text or automatic credit.

**[Open Hikari](https://hikari-academy.vercel.app)** · [Try without an account](https://hikari-academy.vercel.app/practice.html)

</td>
</tr>
</table>

**KanaForge** supplies the reusable learning logic; **Hikari Academy** applies it in a guided web learning experience. Both use independently written practice aligned approximately with GENKI I objectives, without affiliation or reproduction of the textbook.

### 言葉 [KotobaBridge](https://github.com/Worldsleaks/KotobaBridge)

<a href="https://github.com/Worldsleaks/KotobaBridge"><img align="right" src="https://raw.githubusercontent.com/Worldsleaks/KotobaBridge/main/assets/kotobabridge-logo.png" alt="KotobaBridge logo: red Japanese bridge connecting reading and conversation" width="108"></a>

**Local-first Japanese text analysis · v0.9.1 · MIT**

[![Version](https://img.shields.io/badge/version-0.9.1-2ea44f?style=flat-square)](https://github.com/Worldsleaks/KotobaBridge/blob/main/CHANGELOG.md)
[![CI](https://github.com/Worldsleaks/KotobaBridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Worldsleaks/KotobaBridge/actions/workflows/ci.yml)

- Lossless Japanese word segmentation with UTF-16 and Unicode code-point offsets; original v1 API preserved.
- 286 authored form records / 197 sense IDs, 1,119 normalized lookup forms and 1,174 indexed candidates. Explicit Japanese verb/adjective inflection classes, readings, ambiguity and overlapping ranges.
- 0.9.1: reviewed polite copula variants, locative topics, conservative quoted/bracketed scope and 216 deterministic quotation/span regressions.
- 0.9.0: eleven conservative whole-clause N5 grammar frames, contextual particle roles, exact Unicode spans and explicit abstention; no automatic credit or curriculum-map changes.
- 0.8.1: strict bounded UTF-8/JSON handoff ingress, duplicate decoded-key rejection and canonical portable context.
- 0.8.0: versioned portable context handoff, opaque host request identity, native indexed Godot and JS parity; no automatic learner credit.
- 0.7.2: opt-in native indexed snapshots, isolated repeated-text projections and maximum-budget native/Node load tests; v1 contracts retained.
- 0.7.1: strict bounded native JSON preflight, duplicate decoded-key rejection, and expanded linguistic/Unicode parity tests; v1 contracts retained.
- 0.7.0: native Godot build-time dialogue packs with exact spans, authored hints and explicit minimal practice envelopes; tested in headless Godot, no runtime Node process or game integration yet.
- 0.6.1: optional common SRT/WebVTT compatibility, everyday expressions and conservative suppression of misleading course hints within fixed formulae.
- 0.6.0: strict local plain-text SRT/WebVTT subtitle import, timeline lookup, exact source spans and selected-cue reading; no playback, upload or automatic study credit.
- 0.5.1: separate 何 and 日本 reading candidates, reviewed beginner conjugation vectors and stricter explicit selection validation.
- Opt-in rich schema v2 plus selected local JMdict-simplified import with recorded source hash, usage tags and separate CC BY-SA 4.0 attribution. No upstream dictionary bundled; pinned Spanish JMdict snapshot smoke verified 19 target words and 151 allowed candidate rows.
- Dependency-free JavaScript library and CLI; strict UTF-8 reader import, lossless text partitions, conservative or explicitly selected whole-span furigana and portable reader schema. Legacy Godot interchange smoke-tested; native UI integration remains future work.
- 13 explicit course concept associations; bounded, non-overlapping candidate selections produce minimal topic requests. KanaForge proposes optional canonical reinforcement and Hikari revalidates before practice. Nihongo Life remains planned; no contextual parser or proficiency assessment.

**[Explore KotobaBridge](https://github.com/Worldsleaks/KotobaBridge)** · [Rich contract](https://github.com/Worldsleaks/KotobaBridge/blob/main/docs/RICH-ANALYSIS.md) · [Roadmap](https://github.com/Worldsleaks/KotobaBridge/blob/main/docs/ROADMAP.md) · [Deep scan](https://github.com/Worldsleaks/KotobaBridge/blob/main/docs/AUDIT-0.9.1.md) · [Godot packs](https://github.com/Worldsleaks/KotobaBridge/blob/main/docs/GODOT-PACK.md) · [Subtitles](https://github.com/Worldsleaks/KotobaBridge/blob/main/docs/SUBTITLES.md) · [Reader](https://github.com/Worldsleaks/KotobaBridge/blob/main/docs/READER.md) · [Context practice](https://github.com/Worldsleaks/KotobaBridge/blob/main/docs/CONTEXT-PRACTICE.md)

<a name="beyond-cybersecurity"></a>

## 🌸 Beyond cybersecurity

| Project | Focus |
| :--- | :--- |
| 🌸 **Nihongo Life · 日本語ライフ** | Offline 2D Japanese language-learning life simulator · Godot · private, in development |
| 光 **Hikari Academy** | Spanish-speaking JLPT N5 learners, guided study and spaced repetition · private, in development |
| 🐛 **[Bug Bounty Hub](https://github.com/Worldsleaks/BugBountyHub)** | Public web application security, auditing and defensive hardening resources |

---

<div align="center">

**Curiosity. Evidence. Continuous learning.**

[📂 All repositories](https://github.com/Worldsleaks?tab=repositories) · [🏆 Achievements](https://github.com/Worldsleaks?tab=achievements) · [𝕏 Connect with me](https://x.com/Worldsleaks)

</div>
