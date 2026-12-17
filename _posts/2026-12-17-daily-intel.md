---
layout: post
title: "Active Exploitation of Critical Network and Firewall Vulnerabilities"
date: 2026-12-17
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, The Hacker News]
---

Defenders face multiple active exploitation campaigns targeting critical flaws in Cisco firewalls, PHP, and FortiWeb appliances.

### Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls

A critical flaw in Cisco Secure Firewall ASA and FTD software has been exploited in the wild, Cisco warned. Tracked as CVE-2026-131524 with a CVSS score of 10.0, the bug could allow a remote attacker with no login access to run code as root or crash the device. It resides in the VPN web server, which runs when remote-access VPN is enabled.

**Why it matters:** Active exploitation of a maximum-severity remote code execution flaw in perimeter security devices poses an immediate risk of complete device compromise.

**What to do:**

- Apply available vendor patches immediately
- Monitor firewall devices for signs of unauthorized access or crash events

*Source: [Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html), The Hacker News, Dec 16, 2026*

### PHP fixes two critical RCE flaws in Apache mod_php

The PHP development team has released security updates for multiple vulnerabilities, including two critical flaws that could allow unauthenticated attackers to remotely execute code on Apache web servers. Five of the fifteen fixed flaws are rated critical, with two dating back to 2003 and 2005.

**Why it matters:** These long-standing critical vulnerabilities allow unauthenticated remote code execution on vulnerable web servers.

**What to do:**

- Update PHP across all supported versions
- Review Apache web server configurations

*Source: [PHP fixes two critical RCE flaws in Apache mod_php](https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php/), BleepingComputer, Dec 17, 2026*

### Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching

A newly patched critical security flaw impacting Fortinet FortiWeb has come under active exploitation in the wild. Tracked as CVE-2026-142383 with a CVSS score of 9.8, the path traversal vulnerability in the GUI component allows a remote unauthenticated attacker to bypass authentication and execute any requests as an administrator.

**Why it matters:** Attackers are actively abusing this authentication bypass to create persistent backdoor administrator accounts that can survive standard patching.

**What to do:**

- Apply Fortinet security patches immediately
- Audit administrator accounts for unauthorized additions or rogue access

*Source: [Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html), The Hacker News, Dec 17, 2026*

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

*Plus 9 more in the [full KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).*

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
