---
layout: post
title: "Daily Threat Intelligence Briefing: Active Exploitation and Critical Flaws"
date: 2026-12-18
categories: [threat-intel]
sources: [CISA KEV, The Hacker News]
---

Today's briefing covers critical vulnerabilities under active exploitation, major software patches, and high-profile security incidents.

### SonicWall Warns of Exploitation Targeting Critical SMA 1000 Vulnerability

SonicWall has released security fixes to address a critical authentication bypass vulnerability in the management API of SMA 1000 Series appliances. The flaw is believed to have witnessed exploitation attempts in the wild. Unauthenticated attackers could potentially read the appliance's configuration and take over the operating system.

**Why it matters:** Active exploitation of an authentication bypass on perimeter security devices poses an immediate risk of complete system compromise.

**What to do:**

- Apply security fixes provided by SonicWall immediately.
- Monitor management APIs for unauthorized access or suspicious activity.

*Source: [SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability](https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html), The Hacker News, Dec 18, 2026*

### CISA Flags PingAM, Barracuda ESG, and Drupal Flaws Under Active Attack

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has added three security flaws impacting Ping Identity PingAM, Barracuda Email Security Gateway (ESG), and Drupal Core to its Known Exploited Vulnerabilities catalog. CISA cited evidence of active exploitation for these vulnerabilities.

**Why it matters:** Inclusion in the KEV catalog confirms that threat actors are actively exploiting these specific weaknesses in real-world attacks.

**What to do:**

- Review systems against the KEV catalog.
- Apply available patches for Ping Identity PingAM, Barracuda ESG, and Drupal Core.

*Source: [CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal](https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html), The Hacker News, Dec 18, 2026*

### Critical Node.js 26 JSON.parse Flaw Allows Unauthenticated RCE

A critical flaw in the JSON.parse() function built into Node.js 26 lets a remote attacker who can send JSON to an application crash it without needing a login. A privately reported exploit reproduced by the Node.js project's security team went further and successfully ran code on the server.

**Why it matters:** Unauthenticated remote code execution in a core runtime environment enables attackers to compromise backend infrastructure entirely.

**What to do:**

- Upgrade Node.js to version 26.15.1.
- Restart affected applications after upgrading.

*Source: [Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html), The Hacker News, Dec 17, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-151754](https://nvd.nist.gov/vuln/detail/CVE-2026-151754) | Barracuda Networks Email Security Gateway (ESG) | Barracuda Email Security Gateway OS Command Injection Vulnerability | 2026-12-20 |
| [CVE-2026-154269](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) | Drupal Core | Drupal Core Missing Authorization Vulnerability | 2026-12-20 |
| [CVE-2026-133146](https://nvd.nist.gov/vuln/detail/CVE-2026-133146) | Ping Identity PingAM | Ping Identity PingAM Incomplete List of Disallowed Inputs Vulnerability | 2026-12-20 |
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

*Plus 10 more in the [full KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).*

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
