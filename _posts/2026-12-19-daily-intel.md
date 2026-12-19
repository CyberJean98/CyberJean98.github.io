---
layout: post
title: "Daily Threat Intelligence Briefing: Active Exploitation and Malware Campaigns"
date: 2026-12-19
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, The Hacker News]
---

Today's briefing covers active zero-day and plugin exploitation, malicious GitHub bug reports, and critical software vulnerabilities.

### New Barracuda ESG vulnerability exploited in zero-day attacks

Barracuda Networks has released security patches to fix an Email Security Gateway vulnerability that was actively exploited in command injection attacks. Administrators should apply the updates immediately to secure their environments against ongoing threats.

**Why it matters:** Active exploitation of email security gateways puts organizations at high risk of unauthorized system access and compromise.

**What to do:**

- Apply the security patches released by Barracuda Networks
- Monitor email gateway logs for command injection indicators

*Source: [New Barracuda ESG vulnerability exploited in zero-day attacks](https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/), BleepingComputer, Dec 18, 2026*

### GitHub bug reports used to push malware via fake fixes

Threat actors are replying to GitHub bug reports with tailored fake fixes that trick users into running a PowerShell command to install malware. These malicious comments have appeared on issues across multiple major projects, including OpenAI's Codex and Anthropic's Claude Code repositories.

**Why it matters:** Attackers are abusing trusted developer workflows and repositories to distribute malware directly to developers and contributors.

**What to do:**

- Review pull request and bug report comments for suspicious PowerShell commands
- Educate development teams on verifying provided code fixes

*Source: [GitHub 'fixes' in OpenAI Codex, Claude Code bug reports push malware](https://www.bleepingcomputer.com/news/security/github-fixes-in-openai-codex-claude-code-bug-reports-push-malware/), BleepingComputer, Dec 19, 2026*

### Acronis cPanel Backup Plugin Flaws Added to CISA KEV Catalog

The U.S. Cybersecurity and Infrastructure Security Agency added two high-severity security vulnerabilities impacting the Acronis Backup plugin for cPanel and WebHost Manager to its Known Exploited Vulnerabilities catalog following reports of active exploitation. The high-severity local privilege escalation and authorization flaws threaten Linux hosting servers.

**Why it matters:** Active exploitation of backup plugins on hosting servers presents severe risks for privilege escalation and system compromise.

**What to do:**

- Review systems against the CISA KEV catalog
- Update Acronis Backup plugins for cPanel and WHM

*Source: [Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html), The Hacker News, Dec 19, 2026*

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
| [CVE-2026-151754](https://nvd.nist.gov/vuln/detail/CVE-2026-151754) | Barracuda Networks Email Security Gateway (ESG) | Barracuda Email Security Gateway OS Command Injection Vulnerability | 2026-12-20 |
| [CVE-2026-154269](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) | Drupal Core | Drupal Core Missing Authorization Vulnerability | 2026-12-20 |
| [CVE-2026-133146](https://nvd.nist.gov/vuln/detail/CVE-2026-133146) | Ping Identity PingAM | Ping Identity PingAM Incomplete List of Disallowed Inputs Vulnerability | 2026-12-20 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
