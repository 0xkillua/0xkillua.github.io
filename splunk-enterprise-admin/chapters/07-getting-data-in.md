---
layout: page
title: "7. Getting Data In"
permalink: /splunk-enterprise-admin/chapters/07-getting-data-in/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/07-getting-data-in/)

> **Exam weight:** 5%
>
> In the course: Section 9 data collection methodology

Every input in Splunk has the same basics: a source, plus host, source, sourcetype, and index. Forwarders are the primary way to move data from other machines to the indexer.

## Detailed explanation

Getting data in means defining inputs: each input specifies the source and assigns host, source, sourcetype, and index to every event. Forwarders are the primary way to move data from remote machines to the indexer.

**Why it matters:** The quality of every search and dashboard starts here: a wrong sourcetype or host means data that exists but cannot be found. This is also the entry point to roughly 55% of the exam (inputs, forwarders, and parsing).

### How it works, step by step

1. Choose the input type: monitor for a file, network for the network, scripted for a script, HEC for an application.
2. Assign the metadata: where the host comes from, exactly what the source is, the sourcetype of the data, and which index it is stored in.
3. On the forwarder: inputs.conf for inputs and outputs.conf for the destination.
4. On the indexer: open receiving port 9997 so it can receive.
5. Verify with a simple search that events arrived with the correct metadata before building on them.

## Diagram: Data phases and each phase's files

```mermaid
flowchart LR
    IN["INPUT<br/>host · source · sourcetype<br/>inputs.conf"] --> PARSE["PARSING<br/>breaking · time · transforms<br/>props.conf"]
    PARSE --> INDEX["INDEXING<br/>buckets · tsidx<br/>indexes.conf"]
    INDEX --> SEARCH["SEARCH<br/>SPL · dashboards<br/>authorize.conf"]
    NOTE["Universal Forwarder = INPUT only, no parsing"] -.-> IN
```

## Key points

- Every event has metadata: host (where from), source (the exact source), sourcetype (the type/shape of the data), index (where it is stored).
- Universal Forwarder: lightweight, collects and sends only, with no parsing, no indexing, and no web interface.
- Heavy Forwarder: a full Splunk instance that parses, routes, and filters before sending.
- The indexer must open a receiving port (9997 by default) to receive from forwarders.
- A forwarder defines its destination in outputs.conf and its inputs in inputs.conf.
- Adding an input from the CLI writes into the inputs.conf of the specified app.

## Universal vs Heavy Forwarder

|  | Universal | Heavy |
| --- | --- | --- |
| Parsing | No | Yes |
| Routing/filtering before sending | No | Yes |
| Local indexing | No | Possible |
| Web interface | No | Yes |
| Size and impact on the machine | Very lightweight | A full Splunk instance |
| License | Forwarder license | Counts toward indexing volume if it indexes |

## Details the exam loves

- Every event has four metadata fields: host, source, sourcetype, and index — and all your later searching is built on them.
- Defaults: index = main if unspecified, host = the name of the machine running the input, and sourcetype can be auto-detected or set by you (setting it is better).
- The indexer must open a receiving port (9997 by default) with splunk enable listen 9997 or from the UI, otherwise data will never arrive no matter how healthy the forwarder is.
- On the forwarder: inputs.conf says what to collect, and outputs.conf says where to send it.
- Input types: monitor for files, network (TCP/UDP), scripted for scripts, HEC for applications, and Windows inputs (WinEventLog/WMI/Perfmon).
- Data between forwarder and indexer is compressed by default and can be SSL-encrypted from outputs.conf and inputs.conf.
- The Add Data wizard in the UI writes the same inputs.conf/props.conf settings — the UI is not magic, it is a file editor.

## Config files

`inputs.conf` · `outputs.conf`

## Key commands

```bash
splunk enable listen 9997
splunk add forward-server <indexer>:9997
splunk add monitor /var/log/app.log -index main -sourcetype app_log
splunk list forward-server
```

## Worked examples

### The four metadata fields of every event

```
host       = web-server-01     (the machine it came from)
source     = /var/log/nginx/access.log
sourcetype = nginx:access      (the shape/type of the data)
index      = web               (where it is stored)
```

All your later searching depends on these four. A wrong sourcetype or host = data that exists but cannot be found.

### A complete forwarder setup in 3 commands

```
# On the indexer:
splunk enable listen 9997

# On the forwarder:
splunk add forward-server indexer1:9997
splunk add monitor /var/log/app.log -index main -sourcetype app_log
```

These commands write into inputs.conf and outputs.conf. Forgetting to open 9997 on the indexer is the most common reason data never arrives.

### The same input: UI vs file

```
# What the Add Data wizard actually writes in inputs.conf:
[monitor:///var/log/myapp/app.log]
disabled = false
host = app-server-03
index = app_logs
sourcetype = myapp:log

# Result in search:
# host=app-server-03  source=/var/log/myapp/app.log
# sourcetype=myapp:log  index=app_logs
```

The UI is a file editor in disguise. If you understand the file, you can deploy the same setting to 500 machines with the Deployment Server instead of touring UIs.

### SPL: is the forwarder actually sending?

```
index=_internal source=*metrics.log group=tcpout_connections
| stats latest(_time) as last_seen by destIp, destPort
| eval last_seen = strftime(last_seen, "%Y-%m-%d %H:%M:%S")

# No results: the forwarder is not connected to any indexer
# destPort is not 9997: the destination is defined wrong in outputs.conf
```

One search separates three problems: no connection, a connection to the wrong destination, or a healthy connection with the problem in the input itself.

## Hands-on lab: Lab: first data from another machine

1. On the indexer enable receiving: Settings > Forwarding and receiving > Configure receiving on 9997.
2. Install a Universal Forwarder on another VM or machine in the lab and tell it the destination (add forward-server).
3. Add a monitor input on a log file and set the index and sourcetype yourself.
4. Write trial lines into the file and search for them on the indexer by host and sourcetype.
5. Close the receiving port temporarily, observe what happens, then open it again.

**Expected result:** Events arriving with the metadata you set, and a practical understanding that the UF only collects and sends — it does not index, does not parse, and has no search interface.

## Practice questions

### 1. The essential difference between Universal and Heavy Forwarder?

- A. The Heavy is just faster on the network
- B. The Heavy parses, routes, and filters, while the Universal only collects and sends
- C. The Universal indexes and the Heavy does not
- D. There is no difference

<details>
<summary>Answer &amp; explanation</summary>

**B** — The HF is a full Splunk instance that parses before sending. The UF is lightweight: input phase only.

</details>

### 2. The forwarder is running and data is not reaching the indexer. First check?

- A. The license
- B. Is receiving port 9997 open on the indexer?
- C. The index size
- D. The time zone

<details>
<summary>Answer &amp; explanation</summary>

**B** — Without enable listen on the indexer nobody is receiving, no matter how healthy the forwarder is.

</details>

### 3. Which field determines the data's shape and how it is broken and field-extracted?

- A. host
- B. source
- C. sourcetype
- D. index

<details>
<summary>Answer &amp; explanation</summary>

**C** — The sourcetype is the key to all props.conf settings: breaking, time, and fields.

</details>

## Exam traps

- ⚠️ The UF does not parse, so props.conf settings on the UF will not affect event breaking; they belong on the indexer or HF.
- ⚠️ Forgetting to open the receiving port on the indexer is the most common reason a forwarder runs but data never arrives.

## Sources

- [Onboarding and managing data in Splunk Enterprise](https://lantern.splunk.com/@api/deki/pages/2633/pdf/Onboarding%2band%2bmanaging%2bdata%2bin%2bSplunk%2bEnterprise.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)
- [Consolidate data from multiple hosts](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/forward-data/consolidate-data-from-multiple-hosts) — Splunk Help (official)

---

[⬅ 6. Splunk Authentication Management](/splunk-enterprise-admin/chapters/06-authentication-management/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [8. Distributed Search ➡](/splunk-enterprise-admin/chapters/08-distributed-search/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/07-getting-data-in/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/06-authentication-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>6. Splunk Authentication Management</strong></a><a href="/splunk-enterprise-admin/chapters/08-distributed-search/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>8. Distributed Search</strong></a></div>
