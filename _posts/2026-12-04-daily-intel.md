---
layout: post
title: "Active Exploitation and Critical Infrastructure Security Briefing"
date: 2026-12-04
categories: [threat-intel]
sources: [CISA KEV, The Hacker News]
---

Today's threat intelligence highlights active exploits targeting enterprise backup extensions and industrial controllers, alongside new UK regulations on ransomware payments.

### CISA Warns of Active Exploitation Targeting Acronis Backup Plugins

The U.S. Cybersecurity and Infrastructure Security Agency added a high-severity security flaw impacting the Acronis Backup plugin for cPanel and WebHost Manager (WHM) and the Acronis Backup extension for Plesk for Linux to its Known Exploited Vulnerabilities catalog. The vulnerability, tracked as CVE-2026-87887 with a CVSS score of 7.5, is seeing active exploitation in the wild. Acronis has released hotfixes to address the issue.

**Why it matters:** Active exploitation of backup management plugins poses severe risks to administrative systems and sensitive data storage.

**What to do:**

- Apply available hotfixes from Acronis immediately
- Monitor administrative extensions for unauthorized access

*Source: [Hackers Target Acronis Backup Plugin for cPanel and WHM in Active Exploitation Campaign](https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html), The Hacker News, Dec 03, 2026*

### Critical CODESYS Flaw Permits Unauthenticated Industrial Controller Takeover

A critical flaw in CODESYS Control runtime software allows unauthenticated attackers to execute code on programmable logic controllers without a password or user action. Exploitation requires network access to the controller's online services interface. Thirteen of the 26 affected products currently have a fixed version available.

**Why it matters:** This vulnerability threatens operational technology and industrial control systems by allowing remote, unauthenticated control takeover.

**What to do:**

- Apply available vendor fixes for affected CODESYS products
- Restrict network access to controller online services

*Source: [Critical CODESYS Flaw Lets Hackers Take Over Industrial Controllers Without a Password](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html), The Hacker News, Dec 03, 2026*

### UK Government Proposes Ban on Ransomware Payments for Public Sector

The U.K. government announced plans to bar public sector entities and critical national infrastructure providers from paying ransomware gangs. As part of the upcoming National Cyber Action Plan, organizations such as hospitals, councils, and schools will be prohibited from paying extortion demands to cut the financial motive behind cybercrime.

**Why it matters:** This regulatory shift alters how critical sectors must approach incident response and resilience against extortion groups.

**What to do:**

- Review incident response plans to ensure compliance with upcoming payment bans
- Strengthen backup and recovery posture to withstand ransomware without paying

*Source: [U.K. to Ban Hospitals, Schools, and Critical Infrastructure From Paying Ransomware Gangs](https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html), The Hacker News, Dec 04, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-139934](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) | Microsoft Azure API Management (APIM) | Microsoft Azure API Management Incorrect Authorization Vulnerability | 2026-12-07 |
| [CVE-2026-80325](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) | Ping Identity PingIDM | Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability | 2026-12-07 |
| [CVE-2026-80326](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) | Ping Identity PingIDM | Ping Identity PingIDM Improper Preservation of Permissions Vulnerability | 2026-12-07 |
| [CVE-2026-87887](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) | Acronis Acronis Backup | Acronis Acronis Backup Incorrect Authorization Vulnerability | 2026-12-17 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
