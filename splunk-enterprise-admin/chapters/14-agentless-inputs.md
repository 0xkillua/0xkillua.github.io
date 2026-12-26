---
layout: page
title: "14. Agentless Inputs"
permalink: /splunk-enterprise-admin/chapters/14-agentless-inputs/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/14-agentless-inputs/)

> **Exam weight:** 5%
>
> In the course: Section 12 (HEC) + extra reading for WMI and WinEventLog

Sometimes you cannot install a forwarder: Windows data is collected with WMI and WinEventLog, and modern applications send directly to the HTTP Event Collector. These are the two most important agentless paths on the exam.

## Detailed explanation

Sometimes you cannot install an agent: Windows data is collected with WinEventLog, WMI, and Perfmon, and modern applications send JSON directly to the HTTP Event Collector with a token.

**Why it matters:** HEC has become the primary path for application and cloud data, and the exam focuses on tokens and their restrictions (indexes and sourcetype) and on the difference between WMI and WinEventLog.

### How it works, step by step

1. For local Windows: WinEventLog collects Security/System/Application logs.
2. For remote Windows without an agent: WMI queries remotely but is heavier and needs permissions and network openings.
3. For applications: enable HEC on port 8088 and create a token restricted to indexes and a sourcetype.
4. The application POSTs to /services/collector/event with Authorization: Splunk <token>.
5. useACK in HEC confirms actual indexing before replying to the sender.

## Diagram: HEC and agentless Windows data

```mermaid
flowchart LR
    APP["Application / cloud service"] -->|"POST :8088 + token"| HEC["HTTP Event Collector"]
    HEC --> IDX["Indexer"]
    WIN["Windows machines"] --> WEL["WinEventLog"]
    WIN --> WMI["WMI remote"]
    WEL --> IDX
    WMI --> IDX
    TOK["the token restricts indexes and sourcetype"] -.-> HEC
```

## Key points

- WinEventLog collects Windows Event Logs (Security/System/Application) locally or remotely.
- WMI queries Windows data remotely with no agent on the target machine, but it is heavier and slower.
- Perfmon, WinHostMon, and WinNetMon collect performance, network, and process metrics on Windows.
- HEC: an HTTP receiving endpoint on port 8088; the application sends JSON with a token in the header.
- Each HEC token has allowed indexes and a default sourcetype, defined in inputs.conf [http://name].
- HEC useACK confirms the event was actually indexed before replying to the sender.

## Windows inputs

| Type | What it collects |
| --- | --- |
| WinEventLog | Security / System / Application logs |
| WMI | Remote queries of machine data with no agent |
| Perfmon | Performance metrics (CPU/memory/disk) |
| WinHostMon | Machine processes, services, and network |
| WinRegistry / WinPrintMon | Registry and printing changes |

## Details the exam loves

- HEC is on port 8088 by default, and the application POSTs to /services/collector/event (JSON) or /raw (raw text).
- Each HEC token is restricted to allowed indexes and a default sourcetype — the token is a permissions contract, not just a key.
- useACK in HEC settings makes the reply wait for actual indexing confirmation, which is different from forwarder ACK.
- Tokens are defined in inputs.conf under [http://<name>] and managed from Settings > Data inputs > HTTP Event Collector.
- Remote WMI needs permissions and network openings (RPC) on target machines, so it is heavier and more complex than installing a UF in many environments.
- WinEventLog can run locally on a Windows machine with a UF, or remotely from a collection machine.

## Config files

`inputs.conf [http] [WinEventLog://] [WMI:...]` · `wmi.conf`

## Key commands

```bash
curl -k https://localhost:8088/services/collector/event -H "Authorization: Splunk <token>" -d '{"event":"hello"}'
splunk list inputstatus
```

## Worked examples

### HEC: send an event with curl

```
curl -k https://localhost:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -d '{"event": "user login ok", "sourcetype": "app", "index": "main"}'
```

The token is not just a key: it is restricted to allowed indexes and a default sourcetype. And useACK confirms indexing before replying.

### Windows data with no agent

```
WinEventLog : Security / System / Application logs
WMI         : remote queries with no agent (heavier)
Perfmon     : performance metrics
WinHostMon  : machine processes and services
```

Remote WMI needs permissions and network openings on target machines, so it is not always the easiest despite being agentless.

### HEC with indexing acknowledgment (ACK)

```
# Sending with an acknowledgment request
curl -k https://localhost:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -H "X-Splunk-Request-Channel: 12345678-1234-1234-1234-123456789abc" \
  -d '{"event": {"action": "login", "user": "ahmed"}, "index": "security"}'

# The reply contains an ackId, then you ask:
# POST /services/collector/ack  {"acks": [<ackId>]}
# Result: true means it was actually indexed
```

HEC ACK is stronger than forwarder ACK: it confirms indexing, not just receipt. Enable it for data whose loss is unacceptable.

### WinEventLog with deliberate settings

```
# inputs.conf on a Windows machine (or via deployment app)
[WinEventLog://Security]
disabled = false
index = windows
start_from = oldest
current_only = 0
renderXml = true
checkpointInterval = 5
```

renderXml = true makes fields structured and easy to extract, and start_from decides whether to begin from history or from now — a decision that matters for the size of the first data batch.

## Hands-on lab: Lab: a restricted HEC token

1. From Settings > Data inputs > HTTP Event Collector enable HEC and create a new token.
2. Restrict the token to one trial index and a default sourcetype.
3. Send a JSON event with curl as in the example and search for it.
4. Try sending to the same token with a disallowed index and observe the rejection.
5. Try a wrong token and observe the error message.

**Expected result:** You understand the token is a permissions contract (indexes and sourcetype), not just a password, and that HEC is the path for modern applications and the cloud.

## Practice questions

### 1. What does a HEC token control besides access?

- A. Network speed
- B. Allowed indexes and the default sourcetype
- C. Index size
- D. Number of users

<details>
<summary>Answer &amp; explanation</summary>

**B** — Each token has a list of allowed indexes and a sourcetype, so a leaked token has limited damage by design.

</details>

### 2. Which port does HEC run on by default?

- A. 8000
- B. 8089
- C. 8088
- D. 9997

<details>
<summary>Answer &amp; explanation</summary>

**C** — 8088 is HEC. Memorize the quartet: 8000 web, 8089 management, 9997 forwarders, 8088 HEC.

</details>

### 3. The essential difference between WMI and WinEventLog?

- A. WMI is for Linux and WinEventLog for Windows
- B. WinEventLog collects Windows event logs, and WMI queries machine data remotely
- C. They are the same thing
- D. WMI is always faster

<details>
<summary>Answer &amp; explanation</summary>

**B** — WinEventLog specializes in Event Logs, while WMI is a general remote query, heavier and needing permissions on the target.

</details>

## Exam traps

- ⚠️ A HEC token is not just an entry key: it restricts the indexes and sourcetype allowed for sending.
- ⚠️ Remote WMI needs permissions and network openings on target machines, so it is not always the easiest despite being agentless.

## Sources

- [Data collection architecture (incl. HEC)](https://lantern.splunk.com/@api/deki/pages/5820/pdf/Data%2bcollection%2barchitecture.pdf?stylesheet=default&mt-language=ES) — Splunk Lantern (official)

---

[⬅ 13. Network and Scripted Inputs](/splunk-enterprise-admin/chapters/13-network-scripted-inputs/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [15. Fine Tuning Inputs ➡](/splunk-enterprise-admin/chapters/15-fine-tuning-inputs/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/14-agentless-inputs/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/13-network-scripted-inputs/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>13. Network and Scripted Inputs</strong></a><a href="/splunk-enterprise-admin/chapters/15-fine-tuning-inputs/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>15. Fine Tuning Inputs</strong></a></div>
