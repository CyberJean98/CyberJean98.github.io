---
layout: post
title: "Daily Threat Intelligence Briefing"
date: 2026-12-08
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, SecurityWeek]
---

Today's briefing covers major supply chain attacks, active exploitation directives, and credential theft incidents affecting major organizations.

### ExtendThemes supply chain attack creates rogue WordPress admins

A supply-chain attack poisoned the notification feeds of eight WordPress plugins from ExtendThemes. The attack executed malicious JavaScript to create rogue administrator accounts on targeted sites.

**Why it matters:** Supply chain attacks targeting widely used plugins can rapidly compromise a vast number of downstream websites and grant attackers full administrative control.

**What to do:**

- Audit WordPress administrator accounts for unauthorized additions
- Update affected ExtendThemes plugins immediately

*Source: [ExtendThemes supply chain attack creates rogue WordPress admins](https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/), BleepingComputer, Dec 08, 2026*

### HashiCorp Restricts Software Releases Following Cyberattack

Attackers abused two HashiCorp bot accounts to steal secrets, including credentials that could be used to sign and ship releases. Following the incident, HashiCorp restricted new software releases and urged users to pause automated upgrades.

**Why it matters:** Compromised build and release pipelines pose a severe supply chain risk by potentially distributing malicious updates directly to customers.

**What to do:**

- Pause automated upgrades of Terraform and Vault
- Monitor vendor advisories for release integrity confirmations

*Source: [HashiCorp Restricts Software Releases Following Cyberattack](https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/), SecurityWeek, Dec 08, 2026*

### CISA orders feds to mitigate exploited Exchange flaw by Thursday

The US Cybersecurity and Infrastructure Security Agency ordered government agencies to mitigate an actively exploited Exchange Server flaw. The directive sets a strict deadline for compliance.

**Why it matters:** Active exploitation of mail servers poses an immediate risk to organizational confidentiality and network access.

**What to do:**

- Apply the required Exchange Server mitigations promptly
- Review network logs for signs of compromise

*Source: [CISA orders feds to mitigate exploited Exchange flaw by Thursday](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/), BleepingComputer, Dec 08, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-145693](https://nvd.nist.gov/vuln/detail/CVE-2026-145693) | Microsoft Exchange Server | Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability | 2026-12-10 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
