---
layout: post
title: "Daily Threat Intelligence Briefing"
date: 2026-12-22
categories: [threat-intel]
sources: [BleepingComputer, The Hacker News]
---

Recent threat intelligence highlights significant supply chain attacks, active zero-day exploits, and major data breaches impacting organizations worldwide.

### Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation

Apple has released a new version of iOS and iPadOS to address a security flaw tracked as CVE-2026-145459 affecting MobileBackup. The vulnerability impacts processing of maliciously crafted SQLite databases and could allow arbitrary code execution in targeted attacks. The issue was addressed by restricting functionality.

**Why it matters:** The zero-day flaw has been exploited in sophisticated, targeted attacks against devices, making immediate patching essential for defenders.

**What to do:**

- Apply the latest iOS and iPadOS security updates from Apple
- Monitor devices for unauthorized execution attempts

*Source: [Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html), The Hacker News, Dec 21, 2026*

### Ivanti Takes Cloud ITSM Offline After Credential Abuse

Ivanti suspended its cloud-hosted IT Service Management (ITSM) service after attackers accessed a database of customer-shared credentials. Harvested credentials have been used against a limited number of customer environments, prompting service wide suspensions and security alerts.

**Why it matters:** Compromised credentials from service platforms directly endanger customer environments and Microsoft 365 integrations through active exploitation.

**What to do:**

- Rotate all service credentials and application integrations shared with third-party platforms
- Audit Microsoft 365 environments for unauthorized access

*Source: [Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html), The Hacker News, Dec 21, 2026*

### Vercel Removes Thousands of Malicious AI Skills Delivering Malware

Threat actors flooded Vercel's skills.sh rankings with over 9,100 malicious AI agent skills designed to deliver Windows malware. The malicious packages target browser data, cryptocurrency wallets, and gaming session data.

**Why it matters:** Supply chain vectors via developer directories and AI agent skills pose an immediate risk of credential theft and system compromise for developers and organizations.

**What to do:**

- Review and audit any AI agent skills or packages downloaded from public repositories
- Scan developer workstations for infostealer malware and compromised sessions

*Source: [Vercel removes 9,100 malicious AI skills stealing Windows credentials](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/), BleepingComputer, Dec 22, 2026*

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
