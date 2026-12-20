---
layout: post
title: "Daily Threat Intelligence Briefing: Exploits and Breaches"
date: 2026-12-20
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, SecurityWeek]
---

Today's briefing covers actively exploited software flaws, major account breaches, and recent threat actor sentencing.

### Mitel Details Eight Exploited MiCollab Flaws as CISA Sounds Alarm

CISA has added eight defects affecting Mitel MiCollab to its KEV catalog. Federal civilian agencies are urged to patch these flaws within three days.

**Why it matters:** Active exploitation of these vulnerabilities poses an immediate risk to organizations utilizing the affected software.

**What to do:**

- Patch the identified MiCollab flaws immediately
- Monitor networks for exploitation attempts

*Source: [Mitel Details Eight Exploited MiCollab Flaws as CISA Sounds Alarm](https://www.securityweek.com/mitel-details-eight-exploited-micollab-flaws-as-cisa-sounds-alarm/), SecurityWeek, Dec 20, 2026*

### Konami breach impacts up to 2.24 million accounts dating back to 2003

Konami disclosed that hackers accessed systems storing account data dating back to 2003 on its online store, Konami Style. The incident impacts up to 2.24 million accounts.

**Why it matters:** A large volume of historical user account data has been exposed in this security breach.

**What to do:**

- Monitor affected accounts for suspicious activity
- Review access controls and secure online store systems

*Source: [Konami breach impacts up to 2.24 million accounts dating back to 2003](https://www.bleepingcomputer.com/news/security/konami-breach-impacts-up-to-224-million-accounts-dating-back-to-2003/), BleepingComputer, Dec 19, 2026*

### Fresh Acronis cPanel Backup Plugin Flaws Exploited in Attacks

Acronis warns that two high-severity local privilege escalation flaws in its cPanel backup plugin have been exploited in limited, targeted attacks.

**Why it matters:** Active exploitation of local privilege escalation flaws can allow attackers to gain unauthorized elevated access.

**What to do:**

- Apply security updates to the Acronis cPanel backup plugin
- Review system logs for signs of local privilege escalation

*Source: [Fresh Acronis cPanel Backup Plugin Flaws Exploited in Attacks](https://www.securityweek.com/fresh-acronis-cpanel-backup-plugin-flaws-exploited-in-attacks/), SecurityWeek, Dec 19, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-152070](https://nvd.nist.gov/vuln/detail/CVE-2026-152070) | Acronis Acronis Backup | Acronis Backup Improper Authorization Vulnerability | 2027-01-01 |
| [CVE-2026-152079](https://nvd.nist.gov/vuln/detail/CVE-2026-152079) | Acronis Acronis Backup | Acronis Backup OS Command Injection Vulnerability | 2027-01-01 |
| [CVE-2026-146888](https://nvd.nist.gov/vuln/detail/CVE-2026-146888) | Mitel MiCollab | Mitel MiCollab OS Command Injection Vulnerability | 2026-12-21 |
| [CVE-2026-146879](https://nvd.nist.gov/vuln/detail/CVE-2026-146879) | Mitel MiCollab | Mitel MiCollab Use of Hard-coded Credentials Vulnerability | 2026-12-21 |
| [CVE-2026-146868](https://nvd.nist.gov/vuln/detail/CVE-2026-146868) | Mitel MiCollab and MiVoice | Mitel MiCollab and MiVoice Unrestricted Upload of File with Dangerous Type Vulnerability | 2026-12-21 |
| [CVE-2026-146859](https://nvd.nist.gov/vuln/detail/CVE-2026-146859) | Mitel MiCollab | Mitel MiCollab OS Command Injection Vulnerability | 2026-12-21 |
| [CVE-2026-146857](https://nvd.nist.gov/vuln/detail/CVE-2026-146857) | Mitel MiCollab | Mitel MiCollab SQL Injection Vulnerability | 2026-12-21 |
| [CVE-2026-155117](https://nvd.nist.gov/vuln/detail/CVE-2026-155117) | Mitel MiCollab | Mitel MiCollab Untrusted Search Path Vulnerability | 2026-12-21 |
| [CVE-2026-155111](https://nvd.nist.gov/vuln/detail/CVE-2026-155111) | Mitel MiCollab | Mitel MiCollab Initialization of a Resource with an Insecure Default Vulnerability | 2026-12-21 |
| [CVE-2026-155112](https://nvd.nist.gov/vuln/detail/CVE-2026-155112) | Mitel MiCollab | Mitel MiCollab OS Command Injection Vulnerability | 2026-12-21 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
