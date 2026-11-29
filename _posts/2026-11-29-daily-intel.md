---
layout: post
title: "Threat Briefing: Breaches, Cloud Intrusions, and Supply Chain Malware"
date: 2026-11-29
categories: [threat-intel]
sources: [BleepingComputer, CISA KEV, SecurityWeek]
---

Today's briefing covers significant data breaches, an intrusion into a government cloud system, and a supply chain attack distributing remote access malware.

### New Balance Japan suffers breach exposing 3.7 million customer records

New Balance Japan has announced it suffered a third-party data breach. This incident exposed 3.74 million customer records from its online store.

**Why it matters:** This incident highlights the risks associated with third-party vendors and the potential for large-scale customer data exposure through supply chain vulnerabilities.

**What to do:**

- Review third-party vendor security practices
- Monitor for credential stuffing attacks
- Advise users to reset passwords if they used them elsewhere

*Source: [New Balance Japan suffers breach exposing 3.7 million customer records](https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/), BleepingComputer, Nov 29, 2026*

### Hackers Got Into the Air Force Cloud Computing System but Critical Parts Not Impacted

Hackers gained access to the Air Force Cloud Computing System. An investigation is underway involving the White House’s National Security Council and Homeland Security Council, though critical parts were reportedly not impacted.

**Why it matters:** This incident underscores the persistent threat to government systems and the importance of robust cloud security, even when critical components remain secure.

**What to do:**

- Strengthen cloud environment security controls
- Implement continuous monitoring for anomalous activity
- Review access policies for critical systems

*Source: [Hackers Got Into the Air Force Cloud Computing System but Critical Parts Not Impacted](https://www.securityweek.com/hackers-got-into-the-air-force-cloud-computing-system-but-critical-parts-not-impacted/), SecurityWeek, Nov 29, 2026*

### Q-Dir and DesktopOK Windows utilities compromised to push Python RAT

Official distribution channels for the Q-Dir and DesktopOK Windows utilities were compromised. This led to the delivery of trojanized installers containing Python-based remote access malware.

**Why it matters:** This represents a supply chain attack, where legitimate software is weaponized to distribute malware, posing a significant risk to users who download these utilities.

**What to do:**

- Verify software integrity before installation
- Use endpoint detection and response (EDR) solutions
- Educate users about supply chain risks

*Source: [Q-Dir and DesktopOK Windows utilities compromised to push Python RAT](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/), BleepingComputer, Nov 28, 2026*

### Newly added to CISA's Known Exploited Vulnerabilities catalog

These are confirmed to be exploited in the wild. Federal agencies must patch by the due date, and everyone else should treat them as urgent.

| CVE | Vendor / product | Vulnerability | Patch by |
| --- | --- | --- | --- |
| [CVE-2026-120705](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) | OSGeo GeoServer | OSGeo GeoServer XML Injection Vulnerability | 2026-11-30 |
| [CVE-2026-129243](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) | OSGeo GeoServer | OSGeo GeoServer Incorrect Authorization Vulnerability | 2026-11-30 |
| [CVE-2026-136716](https://nvd.nist.gov/vuln/detail/CVE-2026-136716) | Drupal Core | Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability | 2026-11-30 |

---

*How this briefing is made: an automated pipeline pulls the last 30 hours of public feeds (CISA Advisories, BleepingComputer, The Hacker News, Krebs on Security, SecurityWeek, and the CISA KEV catalog). Gemini summarizes only what those articles' feed summaries say, and every story links to its original source. Read the source before acting on it.*
