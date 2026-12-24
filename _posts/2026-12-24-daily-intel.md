---
layout: post
title: "Daily Threat Intelligence Briefing"
date: 2026-12-24
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, The Hacker News]
---

Today's briefing covers critical active exploits, urgent CISA advisories, and major data breaches impacting enterprise infrastructure.

### CISA Adds Quantum CatDV and Movable Type Zero-Days to KEV Catalog

The U.S. Cybersecurity and Infrastructure Security Agency added four vulnerabilities impacting Six Apart Movable Type and Quantum CatDV Server to its Known Exploited Vulnerabilities catalog. The Quantum CatDV Server flaws allow attackers to create administrator accounts and write files, while the Movable Type vulnerabilities involve OS command injection and observable discrepancy issues.

**Why it matters:** Active exploitation in the wild means these vulnerabilities are actively used by threat actors to compromise enterprise systems, requiring immediate patching.

**What to do:**

- Apply the urgent fixes provided by the vendors for Quantum CatDV and Movable Type.
- Review systems for unauthorized administrator accounts or command execution artifacts.

*Source: [Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html), The Hacker News, Dec 24, 2026*

### KFC Japan Discloses Breach Affecting Millions of App Users

KFC Japan disclosed that hackers breached a third-party cloud-based data analytics service used by the company. The incident exposed personal information belonging to KFC app users.

**Why it matters:** Third-party vendor compromises continue to serve as an effective vector for large-scale exposure of customer personal data.

**What to do:**

- Monitor accounts associated with affected services for suspicious activity.
- Review third-party vendor access controls and security posture.

*Source: [KFC Japan warns of data breach affecting up to 17.45 million customers](https://www.bleepingcomputer.com/news/security/kfc-japan-warns-of-data-breach-affecting-up-to-1745-million-customers/), BleepingComputer, Dec 24, 2026*

### Critical MongoDB Ops Manager Flaw Enables Admin Password Resets

A critical flaw in MongoDB Ops Manager allows an unauthenticated attacker to set the password of another local user account, including the Global Owner. The vulnerability affects installations that permit new users to register themselves by default.

**Why it matters:** Unauthenticated attackers can gain full administrative privileges over the management console, leading to complete infrastructure compromise.

**What to do:**

- Disable self-registration for new users if not strictly required.
- Apply available patches and updates provided by MongoDB immediately.

*Source: [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html), The Hacker News, Dec 23, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-156442](https://nvd.nist.gov/vuln/detail/CVE-2026-156442) | Quantum CatDV | Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability | 2026-12-26 |
| [CVE-2026-156441](https://nvd.nist.gov/vuln/detail/CVE-2026-156441) | Quantum CatDV | Quantum CatDV Server Missing Authentication for Critical Function Vulnerability | 2026-12-26 |
| [CVE-2026-125615](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) | Six Apart Movable Type | Six Apart Movable Type OS Command Injection Vulnerability | 2026-12-26 |
| [CVE-2026-144980](https://nvd.nist.gov/vuln/detail/CVE-2026-144980) | Six Apart Movable Type | Six Apart Movable Type Observable Discrepancy Vulnerability | 2026-12-26 |
| [CVE-2026-138442](https://nvd.nist.gov/vuln/detail/CVE-2026-138442) | ServiceNow ServiceNow AI Platform | ServiceNow AI Platform Unsafe Reflection Vulnerability | 2026-12-25 |
| [CVE-2026-145459](https://nvd.nist.gov/vuln/detail/CVE-2026-145459) | Apple iOS and iPadOS | Apple iOS and iPadOS SQL Injection Vulnerability | 2026-12-25 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
