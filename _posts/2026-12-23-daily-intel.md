---
layout: post
title: "Daily Threat Intelligence Briefing: ServiceNow Zero-Day, Ivanti Persistence, and MongoDB Flaws"
date: 2026-12-23
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, The Hacker News]
---

Today's briefing covers active zero-day exploitation of the ServiceNow AI Platform, persistence techniques observed following Ivanti cloud service desk breaches, and a critical password-reset flaw in MongoDB Ops Manager.

### ServiceNow Warns of AI Platform Zero-Day Exploited in Attacks

ServiceNow has warned customers to patch a critical-severity zero-day vulnerability in its AI Platform that threat actors have been actively exploiting in the wild. CISA has also called for urgent patching of the flaw, noting that the sandbox escape allows remote, unauthenticated attackers to execute arbitrary code on affected instances.

**Why it matters:** Active exploitation of a zero-day vulnerability allowing unauthenticated remote code execution poses an immediate, severe risk to enterprise environments.

**What to do:**

- Apply available patches immediately as advised by ServiceNow and CISA.
- Monitor affected instances for unauthorized access or suspicious activity.

*Source: [ServiceNow warns of AI Platform zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/), BleepingComputer, Dec 23, 2026*

### Hackers Behind Ivanti Breach Use App Secrets for Microsoft Tenant Access

According to Microsoft, attackers who gained access to customer Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own application secrets and signed in with them. This means that simply replacing the stolen initial credentials leaves attackers with an active backdoor into the tenant.

**Why it matters:** Credential rotation alone is insufficient for remediation if threat actors have already established persistence by generating secondary application secrets.

**What to do:**

- Audit Microsoft tenant application secrets and API credentials for unauthorized additions.
- Review sign-in logs for unfamiliar key IDs and unexpected administrative access.

*Source: [Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html), The Hacker News, Dec 23, 2026*

### Critical MongoDB Ops Manager Flaw Allows Unauthenticated Password Resets

MongoDB disclosed a critical vulnerability, tracked as CVE-2026-155101, in MongoDB Ops Manager that allows an unauthenticated attacker to set the password of local user accounts, including the highly privileged Global Owner account. The flaw impacts installations that have the default setting enabling new users to self-register.

**Why it matters:** Unauthenticated attackers can leverage this vulnerability to gain full administrative control over vulnerable management consoles.

**What to do:**

- Apply the vendor patch provided by MongoDB.
- Disable self-registration for new users if not strictly required.

*Source: [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html), The Hacker News, Dec 23, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-138442](https://nvd.nist.gov/vuln/detail/CVE-2026-138442) | ServiceNow ServiceNow AI Platform | ServiceNow AI Platform Unsafe Reflection Vulnerability | 2026-12-25 |
| [CVE-2026-145459](https://nvd.nist.gov/vuln/detail/CVE-2026-145459) | Apple iOS and iPadOS | Apple iOS and iPadOS SQL Injection Vulnerability | 2026-12-25 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
