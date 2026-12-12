---
layout: post
title: "Daily Threat Briefing: Critical Exploits and Active Campaigns"
date: 2026-12-11
categories: [threat-intel]
sources: [BleepingComputer, CISA Advisories, CISA KEV]
---

Today's briefing covers active zero-day exploits, critical supply chain vulnerabilities, and major infrastructure compromises demanding immediate defender attention.

### CISA Adds Vite Vulnerability to Known Exploited Vulnerabilities Catalog

CISA has added one new vulnerability, CVE-2026-140097 in Vite, to its Known Exploited Vulnerabilities Catalog based on evidence of active exploitation. Threat actors have been observed exploiting this critical improper escaping vulnerability in the frontend build tool and development server to deliver a Rust-based shellcode loader deploying the Havoc C2 framework. Binding Operational Directive 26-04 establishes strict vulnerability management requirements for FCEB agencies to prioritize these fixes.

**Why it matters:** Active exploitation of a frontend tool to deploy command-and-control frameworks poses an immediate threat to enterprise networks and federal systems.

**What to do:**

- Review the CISA KEV catalog and apply necessary updates
- Monitor for suspicious shellcode loader activity and Havoc C2 indicators

*Source: [CISA Adds One Known Exploited Vulnerability to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog), CISA Advisories, Dec 11, 2026*

### F5 Warns of BIG-IP APM and AI Security Zero-Days Exploited in Attacks

F5 Networks has issued warnings urging customers to immediately patch vulnerabilities in BIG-IP APM, AI Guardrails, and AI Red Team products. These critical flaws have actively been exploited as zero-days in real-world attacks. Organizations running these specific F5 tools are at immediate risk of compromise.

**Why it matters:** Zero-day exploitation in core gateway and AI security products allows attackers to bypass standard perimeter defenses.

**What to do:**

- Apply F5 security patches immediately
- Inspect BIG-IP APM and AI security infrastructure logs for signs of compromise

*Source: [F5 warns of BIG-IP APM, AI security zero-days exploited in attacks](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days/), BleepingComputer, Dec 11, 2026*

### Exposed Server Exposes 238 Compromised FortiGate Firewalls Worldwide

An exposed ransomware staging server revealed that threat actors successfully compromised 238 Fortinet FortiGate firewalls across 27 countries. The campaign specifically targets these firewalls to steal credentials and breach corporate networks to facilitate subsequent ransomware attacks.

**Why it matters:** Edge device compromises give attackers persistent footholds inside corporate networks, directly preceding ransomware deployment.

**What to do:**

- Audit FortiGate firewall logs for unauthorized access and credential theft
- Ensure all edge networking hardware is fully patched and securely configured

*Source: [Exposed ransomware server reveals 238 compromised FortiGate firewalls](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/), BleepingComputer, Dec 10, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) | Vite Vite | Vite Improper Encoding or Escaping of Output Vulnerability | 2026-12-14 |
| [CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) | JetBrains TeamCity | JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability | 2026-12-13 |
| [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) | Fortinet FortiAnalyzer and FortiManager | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | 2026-12-13 |
| [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) | Palo Alto Networks PAN-OS | Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability | 2026-12-24 |
| [CVE-2026-105519](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) | Microsoft Windows | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | 2026-12-13 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
