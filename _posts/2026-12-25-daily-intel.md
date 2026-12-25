---
layout: post
title: "Daily Threat Intelligence Briefing"
date: 2026-12-25
categories: [threat-intel]
sources: [CISA KEV, The Hacker News]
---

Today's briefing covers critical software vulnerabilities, active zero-day exploits, and newly discovered backdoors affecting enterprise systems.

### Adminer Fixes Critical Pre-Auth RCE Flaw

Adminer released version 6.3.4 to address a critical pre-authentication remote code execution flaw rated 9.8 out of 10. The vulnerability allows visitors without an account to run code on the web server via the login page through PostgreSQL connection code. The maintainer noted that the official Docker image is currently affected as it ships the vulnerable version.

**Why it matters:** This flaw allows unauthenticated remote code execution with a maximum severity rating, posing an immediate danger to exposed servers and container deployments.

**What to do:**

- Update Adminer to version 6.3.4
- Check and update official Docker images containing the vulnerable software

*Source: [Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html), The Hacker News, Dec 25, 2026*

### Google Uncovers Linux Backdoor Hidden in Anacron Package

Google security researchers disclosed details of a backdoor inserted into Debian's Anacron time-based job scheduler packages. The modification can run a small, preselected payload with root privileges and affects versions 2.3-46 through 2.3-53.

**Why it matters:** A backdoor with root privilege escalation capabilities in widely used Linux packages poses a severe compromise risk to affected distributions like Ubuntu and Debian.

**What to do:**

- Audit Linux systems for affected Anacron package versions
- Apply security updates provided by distributions

*Source: [Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html), The Hacker News, Dec 25, 2026*

### PaperCut Warns of Active Exploitation of Unpatched Flaws

PaperCut warned that threat actors are actively exploiting multiple zero-day vulnerabilities in internet-facing instances of its NG and MF print management software. The attacks involve multi-step sequences generated using artificial intelligence.

**Why it matters:** Active exploitation of unpatched zero-day vulnerabilities in internet-facing servers puts enterprise printing infrastructure at immediate risk of compromise.

**What to do:**

- Restrict internet access to PaperCut NG/MF servers
- Monitor for suspicious activity and apply patches or mitigations as soon as they become available

*Source: [PaperCut Warns of Active Exploitation of Multiple Unpatched Flaws in Internet-Facing NG/MF Servers](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html), The Hacker News, Dec 24, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-156442](https://nvd.nist.gov/vuln/detail/CVE-2026-156442) | Quantum CatDV | Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability | 2026-12-26 |
| [CVE-2026-156441](https://nvd.nist.gov/vuln/detail/CVE-2026-156441) | Quantum CatDV | Quantum CatDV Server Missing Authentication for Critical Function Vulnerability | 2026-12-26 |
| [CVE-2026-125615](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) | Six Apart Movable Type | Six Apart Movable Type OS Command Injection Vulnerability | 2026-12-26 |
| [CVE-2026-144980](https://nvd.nist.gov/vuln/detail/CVE-2026-144980) | Six Apart Movable Type | Six Apart Movable Type Observable Discrepancy Vulnerability | 2026-12-26 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
