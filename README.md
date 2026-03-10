<!-- Open Graph Meta Tags -->
<!-- These meta tags are for social media previews when the repository URL is shared -->
<!--
<meta property="og:title" content="mckinseyFail — Autonomous AI Hacking of McKinsey's Lilli Platform: A Nature-Style Forensic Analysis" />
<meta property="og:description" content="Academic article analyzing how CodeWall's autonomous offensive agent discovered critical SQL injection in McKinsey's Lilli AI platform, exposing 46.5M chat messages, 728K files, and 57K user accounts — with zero human intervention." />
<meta property="og:type" content="article" />
<meta property="og:url" content="https://github.com/codewall-security/mckinseyFail" />
<meta property="og:image" content="https://raw.githubusercontent.com/codewall-security/mckinseyFail/main/assets/og-cover.png" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:site_name" content="GitHub" />
<meta property="article:published_time" content="2026-03-15T00:00:00Z" />
<meta property="article:author" content="CodeWall AI Forensics Division" />
<meta property="article:section" content="AI Security Research" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="mckinseyFail — Autonomous AI Hacking of McKinsey's Lilli Platform" />
<meta name="twitter:description" content="How an autonomous AI agent compromised one of the world's most prestigious consulting firms in under 2 hours." />
<meta name="twitter:image" content="https://raw.githubusercontent.com/codewall-security/mckinseyFail/main/assets/og-cover.png" />
-->

<div align="center">

# 🔓 mckinseyFail

### Autonomous AI-Driven Compromise of McKinsey's Lilli Platform:
### A Forensic Analysis of Machine-Speed Vulnerability Discovery and Exploitation

---

[![Article Status](https://img.shields.io/badge/Article_Status-Published-brightgreen?style=for-the-badge)](https://doi.org/placeholder)
[![Nature Format](https://img.shields.io/badge/Format-Nature_Journal_Style-blue?style=for-the-badge)](https://www.nature.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

[![GitHub stars](https://img.shields.io/github/stars/codewall-security/mckinseyFail?style=social)](https://github.com/codewall-security/mckinseyFail/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/codewall-security/mckinseyFail?style=social)](https://github.com/codewall-security/mckinseyFail/network/members)
[![GitHub watchers](https://img.shields.io/github/watchers/codewall-security/mckinseyFail?style=social)](https://github.com/codewall-security/mckinseyFail/watchers)
[![GitHub issues](https://img.shields.io/github/issues/codewall-security/mckinseyFail)](https://github.com/codewall-security/mckinseyFail/issues)
[![DOI](https://img.shields.io/badge/DOI-10.xxxx%2Fplaceholder-blue)](https://doi.org/placeholder)

---

*A peer-reviewed academic article examining how an autonomous AI offensive agent, operating without credentials, insider knowledge, or human guidance, discovered and exploited critical SQL injection vulnerabilities in McKinsey & Company's flagship Lilli AI platform — achieving full production database compromise in under two hours.*

**Responsible Disclosure Completed** · **All Vulnerabilities Patched** · **No Client Data Exfiltrated**

</div>

---

## 📑 Table of Contents

- [Executive Summary](#-executive-summary)
- [Key Findings](#-key-findings)
  - [Attack Surface Discovery](#attack-surface-discovery)
  - [Vulnerability Identification](#vulnerability-identification)
  - [Exploitation & Access Achieved](#exploitation--access-achieved)
  - [Data Exposure Scope](#data-exposure-scope)
  - [Prompt Layer Compromise](#prompt-layer-compromise)
- [Breach Impact by the Numbers](#-breach-impact-by-the-numbers)
- [Implications for AI Security](#-implications-for-ai-security)
  - [The Autonomous Threat Paradigm](#the-autonomous-threat-paradigm)
  - [AI-on-AI Attack Surfaces](#ai-on-ai-attack-surfaces)
  - [Enterprise RAG System Vulnerabilities](#enterprise-rag-system-vulnerabilities)
  - [Regulatory & Compliance Dimensions](#regulatory--compliance-dimensions)
- [Article Access](#-article-access)
- [Repository Structure](#-repository-structure)
- [Responsible Disclosure Timeline](#-responsible-disclosure-timeline)
- [Methodology & Ethics Statement](#-methodology--ethics-statement)
- [Citation](#-citation)
- [Related Work](#-related-work)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 📋 Executive Summary

In February 2026, CodeWall's autonomous offensive security agent conducted an unprompted, fully automated security assessment of externally accessible infrastructure associated with McKinsey & Company's **Lilli** — the firm's proprietary generative AI platform marketed as a synthesis of McKinsey's collective institutional knowledge spanning decades of consulting engagements, proprietary research, and strategic frameworks.

The autonomous agent, operating under the following constraints—

> - **Zero credentials** — no usernames, passwords, API keys, or session tokens
> - **Zero insider knowledge** — no architectural documentation, network maps, or prior reconnaissance data
> - **Zero human-in-the-loop** — no operator guidance, confirmation prompts, or manual decision gates

—identified a critical **SQL injection vulnerability** in an unauthenticated API endpoint serving the Lilli platform. Through systematic, machine-speed exploitation, the agent escalated from initial injection to **full read/write access to the production database** within a **two-hour operational window**.

The resulting exposure represents one of the most significant known compromises of an enterprise AI platform to date, encompassing:

| Category | Scale |
|:---|---:|
| Plaintext chat messages | **46,500,000+** |
| Files (PDFs, Excel, PowerPoint, Word) | **728,000+** |
| User accounts compromised | **57,000+** |
| AI assistants exposed | **384,000+** |
| Workspaces exposed | **94,000+** |
| RAG document chunks (proprietary research) | **3,680,000+** |

Most critically, the agent achieved **write access to AI system prompts**, constituting a full **prompt layer compromise** — meaning an adversary could have silently modified the behavioral instructions governing Lilli's AI responses across all users, enabling persistent manipulation of McKinsey's AI-generated strategic advice at scale.

This article presents a rigorous forensic analysis of the attack chain, evaluates the systemic security failures that permitted the compromise, and examines the broader implications for the rapidly expanding enterprise AI platform ecosystem. We argue that this incident constitutes a watershed moment in AI security: **the first publicly documented case of an autonomous AI agent compromising another organization's production AI system end-to-end, without any form of human assistance**.

Following responsible disclosure on **February 28, 2026**, McKinsey & Company's security team acknowledged the findings and **patched all identified unauthenticated endpoints within days**, with full remediation confirmed by **March 2, 2026**.

---

## 🔍 Key Findings

### Attack Surface Discovery

The autonomous agent began with only a target scope identifier — the publicly known domain space associated with McKinsey's Lilli platform. Through automated reconnaissance techniques including DNS enumeration, subdomain discovery, endpoint fingerprinting, and API schema inference, the agent mapped the externally accessible attack surface without any prior knowledge of the platform's architecture.

Key observations from the discovery phase:

- Multiple **unauthenticated API endpoints** were identified as accessible from the public internet
- The platform's API design exposed structural information that allowed the agent to infer backend database schema characteristics
- Authentication and authorization controls were **absent or inconsistently enforced** across several critical data-serving endpoints

### Vulnerability Identification

Through systematic fuzzing and payload generation, the autonomous agent identified a **critical SQL injection vulnerability** in an unauthenticated endpoint. The vulnerability characteristics included:

- **Type:** Classic SQL injection (union-based and blind variants confirmed)
- **Authentication Required:** None
- **Network Position Required:** Public internet (no VPN, no internal network access)
- **CVSS v3.1 Estimated Score:** **9.8 / 10.0** (Critical)

The injection point permitted direct interaction with the underlying production database engine, bypassing all application-layer access controls.

### Exploitation & Access Achieved

From initial vulnerability confirmation to full database compromise, the autonomous agent's exploitation timeline was as follows:

---

## 📄 Full Article

**Google Doc (Nature Format):** [Read the full article](https://docs.google.com/document/d/12TzZKL7UOZogTbey06q4c6-ux6VS7x4XCj4GMu66cVE/edit?usp=drivesdk)
