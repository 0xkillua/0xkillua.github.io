---
title: SOC Lab Demo — Home Lab Walkthrough
date: 2026-12-09 22:15:00 +0200
categories: [SOC, Home Lab]
tags: [splunk, zeek, modsecurity, misp, siem, detection]
---

A clean walkthrough of my SOC home lab, built to show an interviewer the lab end to end: architecture, Splunk onboarding, the ModSecurity WAF, Zeek network monitoring, proven detections, and the deployed MISP threat-intelligence integration.

- **Live:** [0xkillua.github.io/soc-lab-demo](https://0xkillua.github.io/soc-lab-demo/)
- **Repo:** [github.com/0xkillua/soc-lab-demo](https://github.com/0xkillua/soc-lab-demo)
- **Stack:** Splunk Enterprise, Zeek, nginx + ModSecurity + OWASP CRS, Sysmon, MISP 2.5.54 with the MISP42 Splunk app
- **Highlights:** 101,600 events in 24h, ModSecurity rule 949110 blocks, Zeek HTTP SQLi detection with 207 events, MISP IOC ingest with a 500-IOC lookup
