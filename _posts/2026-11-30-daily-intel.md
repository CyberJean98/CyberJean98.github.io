---
layout: post
title: "Threat Intel Briefing: CISA Alerts, Cacti Exploits, and a Major DNS Provider Breach"
date: 2026-11-30
categories: [threat-intel]
sources: [CISA Advisories, CISA KEV, SecurityWeek, The Hacker News]
---

This briefing covers critical government advisories, active exploitation of a server vulnerability, and a significant data breach impacting cloud credentials.

### CISA Adds Two Known Exploited Vulnerabilities to Catalog

CISA has added two new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. These vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise.

**Why it matters:** This advisory from CISA highlights specific vulnerabilities that are actively being exploited in the wild, indicating an immediate threat to organizations.

**What to do:**

- Review CISA's KEV Catalog for newly added vulnerabilities
- Prioritize patching systems affected by these actively exploited flaws

*Source: [CISA Adds Two Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog), CISA Advisories, Nov 30, 2026*

### ‘4HTTP2SHELL’ Cacti Vulnerability Exploited in Attacks

An SQL injection bug in Cacti, tracked as ‘4HTTP2SHELL’, is being actively exploited in attacks. This vulnerability could allow unauthenticated users to execute commands on the Cacti server.

**Why it matters:** Active exploitation of an SQL injection vulnerability in Cacti allows unauthenticated command execution, posing a severe risk to affected servers.

**What to do:**

- Identify and patch Cacti installations immediately
- Monitor Cacti servers for signs of compromise

*Source: [‘4HTTP2SHELL’ Cacti Vulnerability Exploited in Attacks](https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/), SecurityWeek, Nov 30, 2026*

### easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported

A breach at easyDNS has exposed customer AWS keys stored with the Canadian domain registrar and DNS provider, along with customer contact data and password hashes from its easyMail service. The company reported finding an unauthorized login to its own AWS account, and customers reported unauthorized use of their stored keys.

**Why it matters:** This breach exposed highly sensitive credentials like AWS keys and password hashes, with evidence of their misuse, indicating a direct and severe impact on affected customers.

**What to do:**

- Rotate any AWS keys stored with easyDNS immediately
- Reset passwords for easyMail accounts and any other services using similar credentials
- Enable multi-factor authentication on all critical accounts

*Source: [easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html), The Hacker News, Nov 30, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-125160](https://nvd.nist.gov/vuln/detail/CVE-2026-125160) | TYPO3 TYPO3 CMS | TYPO3 CMS Information Disclosure Vulnerability | 2026-12-14 |
| [CVE-2026-61500](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) | Rejetto HTTP File Server (HFS) | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | 2026-12-03 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
