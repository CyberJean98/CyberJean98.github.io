---
layout: post
title: "Active Exploitation of WP Rocket and Rejetto HFS Flaws"
date: 2026-12-02
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, SecurityWeek, The Hacker News]
---

Defenders face active exploitation targeting critical vulnerabilities in WordPress caching plugins and file servers alongside major new credential-stealing campaigns.

### Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution

Threat actors are actively exploiting a newly patched critical security flaw in the WP Rocket caching plugin for WordPress. Insufficient validation allows attackers to cause a website to download a malicious payload, leading to unauthenticated code execution.

**Why it matters:** Active exploitation of a CVSS 9.8 vulnerability in widely used caching software poses an immediate threat to website integrity and data security.

**What to do:**

- Update the WP Rocket caching plugin to version 3.24.2 or later.
- Monitor WordPress sites for unauthorized payload downloads or unauthenticated execution attempts.

*Source: [Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html), The Hacker News, Dec 01, 2026*

### CISA orders federal agencies to patch HFS servers by Thursday

The US Cybersecurity and Infrastructure Security Agency ordered government agencies on Monday to patch a critical Rejetto HFS flaw that hackers are exploiting in the wild. Threat actors are actively leveraging the vulnerability to target servers.

**Why it matters:** Federal directive mandates immediate remediation, highlighting the severe risk posed by active exploitation of file server components in enterprise environments.

**What to do:**

- Apply the mandated patches provided by the vendor immediately.
- Monitor network perimeter and file server logs for suspicious access attempts.

*Source: [CISA orders federal agencies to patch HFS servers by Thursday](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/), BleepingComputer, Dec 01, 2026*

### React2Keys Campaign Steals 50,000 Credentials via React2Shell Exploitation

The threat actor hit over 400 organizations in the React2Keys campaign, stealing, validating, and stockpiling high-value credentials via React2Shell exploitation. The large-scale operation successfully harvested thousands of sensitive credentials across multiple victims.

**Why it matters:** Mass credential harvesting campaigns rapidly scale attacker access, creating cascading risks of unauthorized account takeover across targeted networks.

**What to do:**

- Audit environment access logs for indications of React2Shell exploitation.
- Enforce robust multi-factor authentication and rotate compromised or high-value credentials.

*Source: [React2Keys Campaign Steals 50,000 Credentials via React2Shell Exploitation](https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/), SecurityWeek, Dec 01, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-125160](https://nvd.nist.gov/vuln/detail/CVE-2026-125160) | TYPO3 TYPO3 CMS | TYPO3 CMS Information Disclosure Vulnerability | 2026-12-14 |
| [CVE-2026-61500](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) | Rejetto HTTP File Server (HFS) | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | 2026-12-03 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
