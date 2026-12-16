---
layout: post
title: "Daily Threat Intelligence Briefing: Active Exploitation and Critical Flaws"
date: 2026-12-16
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, The Hacker News]
---

Recent threat intelligence highlights active exploitation of critical vulnerabilities in Cisco firewalls and SAP NetWeaver systems, alongside a newly disclosed Linux kernel privilege escalation flaw.

### Cisco Warns of Maximum-Severity ASA and FTD Firewall Flaw Under Active Attack

Cisco is warning of a maximum-severity remote code execution vulnerability in its Secure Firewall ASA and FTD software that is being actively exploited in the wild. The bug could allow attackers to take complete control of affected devices, run code as root, or crash the system.

**Why it matters:** Active exploitation of a CVSS 10.0 remote code execution flaw in perimeter security devices poses an immediate risk of complete network compromise.

**What to do:**

- Apply available security patches or updates provided by Cisco immediately.
- Monitor firewall devices for signs of unauthorized access or unexpected reboots.

*Source: [Cisco warns of max severity ASA, FTD firewall flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/), BleepingComputer, Dec 16, 2026*

### New Linux 'Dirty Wrap' Exploit Allows Local Root Privilege Escalation

A newly disclosed flaw tracked as CVE-2026-145930 in the Linux kernel allows unprivileged local users to gain root access across major distributions. The vulnerability resides in kTLS, the kernel component handling TLS encryption, and can also be used to escape Docker containers under certain conditions.

**Why it matters:** Local privilege escalation and container escape vulnerabilities provide attackers with a direct path to total system compromise once initial access is achieved.

**What to do:**

- Update Linux kernel packages as soon as patches become available for your distribution.
- Restrict unprivileged user access and review container security configurations.

*Source: [New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root Across Major Distributions](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html), The Hacker News, Dec 16, 2026*

### Max-Severity SAP NetWeaver Vulnerability Actively Exploited in the Wild

Threat actors are actively exploiting a now-patched maximum-severity security flaw impacting SAP NetWeaver AS ABAP and ABAP Platform. Tracked as CVE-2026-120017 with a CVSS score of 10.0, the vulnerability stems from a missing authentication issue that allows unauthenticated attackers to target privileged accounts and fully compromise systems.

**Why it matters:** Active exploitation of a missing authentication flaw in core enterprise software allows threat actors to target administrative accounts and achieve full system compromise.

**What to do:**

- Ensure all SAP NetWeaver instances are updated with the patches released by SAP.
- Audit privileged user accounts for anomalous activity or unauthorized creation.

*Source: [Hackers Exploit CVSS 10.0 SAP NetWeaver Flaw to Target Privileged Accounts](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html), The Hacker News, Dec 16, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2022-32793](https://nvd.nist.gov/vuln/detail/CVE-2022-32793) | Apple Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | 2026-12-19 |
| [CVE-2022-26771](https://nvd.nist.gov/vuln/detail/CVE-2022-26771) | Apple Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | 2026-12-19 |
| [CVE-2024-3157](https://nvd.nist.gov/vuln/detail/CVE-2024-3157) | Google Chromium | Google Chromium Out-of-Bounds Write Vulnerability | 2026-12-30 |
| [CVE-2026-120017](https://nvd.nist.gov/vuln/detail/CVE-2026-120017) | SAP NetWeaver AS ABAP and ABAP Platform | SAP NetWeaver AS ABAP and ABAP Platform Improper Verification of Cryptographic Signature Vulnerability | 2026-12-19 |
| [CVE-2025-29927](https://nvd.nist.gov/vuln/detail/CVE-2025-29927) | Vercel Next.js | Vercel Next.js Improper Authorization Vulnerability | 2026-12-19 |
| [CVE-2026-86934](https://nvd.nist.gov/vuln/detail/CVE-2026-86934) | Claris FileMaker Server | Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability | 2026-12-19 |
| [CVE-2026-58072](https://nvd.nist.gov/vuln/detail/CVE-2026-58072) | Veeam Service Provider Console | Veeam Service Provider Console Path Traversal Vulnerability | 2026-12-19 |
| [CVE-2026-58073](https://nvd.nist.gov/vuln/detail/CVE-2026-58073) | Veeam Service Provider Console | Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability | 2026-12-19 |
| [CVE-2026-41225](https://nvd.nist.gov/vuln/detail/CVE-2026-41225) | F5 BIG-IP | F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability | 2026-12-19 |
| [CVE-2025-54249](https://nvd.nist.gov/vuln/detail/CVE-2025-54249) | Adobe Experience Manager | Adobe Experience Manager Server-Side Request Forgery Vulnerability | 2026-12-30 |
| [CVE-2025-4576](https://nvd.nist.gov/vuln/detail/CVE-2025-4576) | Liferay Portal and DXP | Liferay Portal and DXP Cross-Site Scripting Vulnerability | 2026-12-19 |
| [CVE-2025-4123](https://nvd.nist.gov/vuln/detail/CVE-2025-4123) | Grafana Grafana | Grafana Cross-Site Scripting and Open Redirect Vulnerability | 2026-12-30 |
| [CVE-2025-4388](https://nvd.nist.gov/vuln/detail/CVE-2025-4388) | Liferay Portal and DXP | Liferay Portal and DXP Cross-Site Scripting Vulnerability | 2026-12-19 |
| [CVE-2025-46337](https://nvd.nist.gov/vuln/detail/CVE-2025-46337) | ADOdb ADOdb | ADOdb SQL Injection Vulnerability | 2026-12-19 |
| [CVE-2024-38474](https://nvd.nist.gov/vuln/detail/CVE-2024-38474) | Apache HTTP Server | Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability | 2026-12-19 |

*Plus 8 more in the [full KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).*

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
