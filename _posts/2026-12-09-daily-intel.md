---
layout: post
title: "Critical Enterprise Flaws Under Active Exploitation"
date: 2026-12-09
categories: [threat-intel]
sources: [CISA Advisories, CISA KEV, The Hacker News]
---

Recent threat intelligence highlights active exploitation of a high-severity Microsoft vulnerability and urgent enterprise patching requirements.

### Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts

A newly patched critical security flaw impacting classic ASP.NET is already witnessing active exploitation efforts in the wild, less than 24 hours after public disclosure. The vulnerability allows unauthenticated remote code execution on Microsoft Internet Information Services servers that have ASP.NET enabled. Microsoft addressed the flaw in monthly security updates.

**Why it matters:** The vulnerability allows unauthenticated remote attackers to execute code via a single HTTP request and is actively being exploited in the wild.

**What to do:**

- Apply available Microsoft security updates immediately
- Monitor Internet Information Services and ASP.NET environments for anomalous traffic

*Source: [Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html), The Hacker News, Dec 09, 2026*

### CISA Adds Six Known Exploited Vulnerabilities to Catalog

CISA has added six new vulnerabilities to its Known Exploited Vulnerabilities Catalog based on evidence of active exploitation. The additions include flaws affecting Meta Platforms WhatsApp, the Linux Kernel, Cisco Secure Email Gateway, Microsoft .NET Framework, and F5 products. These entries reflect active exploitation risks that organizations must mitigate.

**Why it matters:** These vulnerabilities are actively targeted by threat actors in the wild, increasing the risk of compromise for organizations utilizing the affected software.

**What to do:**

- Review the CISA Known Exploited Vulnerabilities Catalog
- Prioritize patching or mitigating the listed vendor products

*Source: [CISA Adds Six Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog), CISA Advisories, Dec 09, 2026*

### Ivanti, SAP, and WatchGuard Patch Critical Flaws

Ivanti, SAP, and WatchGuard released patches for critical flaws in their enterprise software and firewalls. This includes three maximum-severity CVSS 10.0 bugs that require no login to exploit, impacting Ivanti IT Service Management and SAP Commerce Cloud. Organizations are urged to apply these updates promptly.

**Why it matters:** Maximum-severity unauthenticated vulnerabilities in enterprise infrastructure allow attackers to easily compromise core business applications and networks.

**What to do:**

- Apply vendor patches for Ivanti, SAP, and WatchGuard products
- Audit internet-exposed enterprise management platforms

*Source: [Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html), The Hacker News, Dec 09, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-23871](https://nvd.nist.gov/vuln/detail/CVE-2026-23871) | Meta Platforms WhatsApp | Meta Platforms WhatsApp Improper Input Validation Vulnerability | 2026-12-23 |
| [CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910) | Linux Kernel | Linux Kernel BPF Reuseport Race Condition Vulnerability | 2026-12-12 |
| [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) | Microsoft .NET Framework | Microsoft .NET Framework Code Injection Vulnerability | 2026-12-12 |
| [CVE-2026-145717](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) | F5 BIG-IP APM | F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability | 2026-12-12 |
| [CVE-2026-144435](https://nvd.nist.gov/vuln/detail/CVE-2026-144435) | F5 AI Guardrails and Red Team | F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability | 2026-12-23 |
| [CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) | Cisco Secure Email Gateway | Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability | 2026-12-12 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
