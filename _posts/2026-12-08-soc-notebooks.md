---
title: SOC Notebooks — Home Lab & Interview Q&A
date: 2026-12-08 01:00:00 +0200
categories: [SOC, Home Lab]
tags: [splunk, zeek, modsecurity, siem, detection, interview]
---

Two notebooks I built from my own SOC home lab and interview preparation. Both are live as GitHub Pages sites.

## SOC Home Lab Notebook

Architecture, build from zero, Splunk SIEM, ModSecurity WAF, Zeek network monitoring, detections and triage — an engineering record of the lab, written for a SOC team lead review.

- **Live:** [0xkillua.github.io/soc-home-lab](https://0xkillua.github.io/soc-home-lab/)
- **Repo:** [github.com/0xkillua/soc-home-lab](https://github.com/0xkillua/soc-home-lab)
- **Stack:** Splunk Enterprise, Zeek, nginx + ModSecurity + OWASP CRS, Sysmon, pfSense (with TA-pfsense onboarding)
- **Highlights:** 101,600 events in 24h, ModSecurity rule 949110 blocks, Zeek capture-loss health detection, 6 proven detections, 8 proposed detection use cases

## SOC Interview Q&A Notebook

Interview Q&A and SOC scenarios: phishing types, incident scenarios (phishing, ransomware, web shell, brute force, PowerShell), maldocs, lateral movement, IR flow (PICERL), web attacks and FIM, Wazuh troubleshooting, SIEM blueprint, detection engineering, and email authentication (SPF, DKIM, DMARC) — plus SOC Engineer questions.

- **Live:** [0xkillua.github.io/soc-interview-qa](https://0xkillua.github.io/soc-interview-qa/)
- **Repo:** [github.com/0xkillua/soc-interview-qa](https://github.com/0xkillua/soc-interview-qa)
- **Source:** Q&A content based on [0x4de1.duckdns.org/#/qa](https://0x4de1.duckdns.org/#/qa), reorganised with a unified SOC explanation
