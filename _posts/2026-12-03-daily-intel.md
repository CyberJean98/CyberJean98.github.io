---
layout: post
title: "Daily Threat Intelligence Briefing: Critical Vulnerabilities and Incidents"
date: 2026-12-03
categories: [threat-intel]
sources: [BleepingComputer, SecurityWeek, The Hacker News]
---

Today's briefing covers critical new software vulnerabilities, zero-click attacks, and significant infrastructure security alerts.

### Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication

JetBrains disclosed a critical security flaw impacting on-premises versions of TeamCity that allows attackers to bypass authentication and take over authorized build agents. The vulnerability is tracked as CVE-2026-136858 and carries a CVSS score of 9.1 out of 10.0. If exploited, it may allow an unauthenticated attacker who can reach a TeamCity server to compromise the system.

**Why it matters:** Unauthenticated remote takeover of build agents represents a critical supply-chain entry point for attackers.

**What to do:**

- Apply security updates provided by JetBrains immediately.
- Restrict network access to TeamCity servers.

*Source: [Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html), The Hacker News, Dec 03, 2026*

### HPE Patches Critical Flaws in Central On-Premises Platform

Hewlett Packard Enterprise released security updates to patch vulnerabilities in its Networking Central On-Premises management platform, including maximum-severity hardcoded credentials flaws. These flaws could allow unauthenticated attackers to log in over SSH or obtain and modify sensitive information.

**Why it matters:** Hardcoded credentials enable unauthenticated attackers to achieve full appliance takeover and access sensitive data.

**What to do:**

- Apply the security updates shipped by HPE for Networking Central On-Premises.
- Audit network management interfaces for exposure.

*Source: [HPE Patches Critical Flaws in Central On-Premises Platform](https://www.securityweek.com/hpe-patches-critical-flaws-in-central-on-premises-platform/), SecurityWeek, Dec 03, 2026*

### Zero-Click Attacks in Microsoft 365 Copilot Enabled Data Theft

Three zero-click attacks, collectively called ReLeak, bypass prompt injection protections in Microsoft 365 Copilot. These flaws could let an attacker extract confidential information from internal emails without any interaction from the target.

**Why it matters:** Zero-click data exfiltration via AI assistants bypasses traditional user interaction barriers.

**What to do:**

- Monitor Microsoft 365 Copilot environments for prompt injection anomalies.
- Review access controls and sensitive data visibility within internal email systems.

*Source: [Zero-Click attacks in Microsoft 365 Copilot enabled data theft](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/), BleepingComputer, Dec 03, 2026*

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
