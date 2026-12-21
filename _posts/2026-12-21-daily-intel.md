---
layout: post
title: "Threat Intel Daily: Critical Flaws and Major Enterprise Breaches"
date: 2026-12-21
categories: [threat-intel]
sources: [BleepingComputer, SecurityWeek, The Hacker News]
---

Today's briefing covers critical authentication vulnerabilities under active exploitation, major supply chain security risks, and significant enterprise data breaches.

### Critical Keycloak flaw reportedly exploited to hijack accounts

A critical Keycloak authentication bypass vulnerability is reportedly being exploited in attacks. The flaw allows threat actors to take over user accounts, including administrators' accounts, without knowing their passwords or completing multi-factor authentication.

**Why it matters:** Active exploitation of an authentication bypass targeting administrative accounts poses an immediate and severe risk to enterprise identity infrastructure.

**What to do:**

- Apply available security patches and updates for Keycloak immediately.
- Monitor authentication logs for suspicious administrative account access.

*Source: [Critical Keycloak flaw reportedly exploited to hijack accounts](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/), BleepingComputer, Dec 20, 2026*

### Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365

Ivanti has suspended its cloud-hosted IT Service Management service after attackers accessed a database of customer-shared credentials. The harvested credentials were subsequently used to access Microsoft 365 in a limited number of customer environments.

**Why it matters:** Credential compromise in third-party management platforms directly exposes connected customer cloud environments to unauthorized access.

**What to do:**

- Review Microsoft 365 environments for unauthorized access following the Ivanti incident.
- Rotate shared credentials and enforce strict multi-factor authentication policies.

*Source: [Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html), The Hacker News, Dec 21, 2026*

### Quest Diagnostics Data Breach Impacts 2.45 Million People

Hackers accessed personal information and health insurance details from Quest Diagnostics' Quanum Lab Services Manager system. The breach has impacted approximately 2.45 million individuals.

**Why it matters:** The exposure of sensitive healthcare and personal identification data impacts millions of users, raising significant privacy and compliance risks.

**What to do:**

- Notify affected individuals in accordance with regulatory requirements.
- Audit access controls and security configurations for lab management systems.

*Source: [Quest Diagnostics Data Breach Impacts 2.45 Million People](https://www.securityweek.com/quest-diagnostics-data-breach-impacts-2-45-million-people/), SecurityWeek, Dec 21, 2026*

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
