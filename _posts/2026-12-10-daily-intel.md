---
layout: post
title: "Active Exploitation Affects Fortinet, Cisco, and ASP.NET Servers"
date: 2026-12-10
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, The Hacker News]
---

Defenders face active exploitation campaigns targeting critical vulnerabilities across enterprise infrastructure and web services.

### Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation

A critical authentication bypass vulnerability impacting Fortinet FortiManager and FortiAnalyzer has come under active exploitation in the wild. Tracked as CVE-2026-147577 with a CVSS score of 9.6, the flaw allows unauthenticated access to the administrative interface.

**Why it matters:** Active exploitation of an authentication bypass on core management servers presents a severe risk of unauthorized access and system compromise.

**What to do:**

- Apply available patches from Fortinet immediately
- Monitor administrative interfaces for unauthorized access

*Source: [Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html), The Hacker News, Dec 10, 2026*

### Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts

A newly patched critical ASP.NET vulnerability codenamed NemesIIS is under widespread exploitation following public disclosure. Tracked as CVE-2026-142748 with a CVSS score of 9.8, the code-injection flaw affects the ASP.NET Framework and Microsoft's Internet Information Services web server.

**Why it matters:** Mass exploitation indicates that attackers are rapidly weaponizing this remote code execution flaw against exposed web servers.

**What to do:**

- Patch affected ASP.NET and IIS installations immediately
- Review web server logs for suspicious requests

*Source: [Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html), The Hacker News, Dec 10, 2026*

### Cisco warns of new Secure Email Gateway zero-day exploited in attacks

Cisco warned customers to patch an actively exploited zero-day flaw in its AsyncOS software. The vulnerability allows attackers to gain root-level command execution on Secure Email Gateways.

**Why it matters:** Email gateways are critical perimeter defenses, and root-level compromise gives attackers deep access to organizational communications.

**What to do:**

- Apply the patches provided by Cisco for Secure Email Gateways
- Monitor email gateway logs for anomalous administrative actions

*Source: [Cisco warns of new Secure Email Gateway zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/), BleepingComputer, Dec 10, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) | JetBrains TeamCity | JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability | 2026-12-13 |
| [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) | Fortinet FortiAnalyzer and FortiManager | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | 2026-12-13 |
| [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) | Palo Alto Networks PAN-OS | Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability | 2026-12-24 |
| [CVE-2026-105519](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) | Microsoft Windows | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | 2026-12-13 |
| [CVE-2026-23871](https://nvd.nist.gov/vuln/detail/CVE-2026-23871) | Meta Platforms WhatsApp | Meta Platforms WhatsApp Improper Input Validation Vulnerability | 2026-12-23 |
| [CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910) | Linux Kernel | Linux Kernel BPF Reuseport Race Condition Vulnerability | 2026-12-12 |
| [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) | Microsoft .NET Framework | Microsoft .NET Framework Code Injection Vulnerability | 2026-12-12 |
| [CVE-2026-145717](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) | F5 BIG-IP APM | F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability | 2026-12-12 |
| [CVE-2026-144435](https://nvd.nist.gov/vuln/detail/CVE-2026-144435) | F5 AI Guardrails and Red Team | F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability | 2026-12-23 |
| [CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) | Cisco Secure Email Gateway | Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability | 2026-12-12 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
