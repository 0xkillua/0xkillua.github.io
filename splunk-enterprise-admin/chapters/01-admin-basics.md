---
layout: page
title: "1. Splunk Admin Basics"
permalink: /splunk-enterprise-admin/chapters/01-admin-basics/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/01-admin-basics/)

> **Exam weight:** 5%
>
> In the course: Section 1 Introduction + Section 2 Components + Section 3 Installation

This section draws the map of the whole platform: who receives the data, who stores and indexes it, and who searches it. Once that map is clear in your head, the rest of the course becomes detail on top of an understood structure.

## Detailed explanation

Splunk is a platform that collects machine data (logs, metrics, events) from everywhere, indexes it, and lets you search and analyze it in seconds. The core components: a Forwarder collects, an Indexer stores and indexes, a Search Head searches and presents, and around them the Deployment Server, License Manager, and Cluster Manager handle administration.

**Why it matters:** The exam starts here because it tests whether you know who does what. Every scenario question after this (data not arriving, a slow search, a setting not taking effect) starts with identifying the responsible component.

### How it works, step by step

1. Data is generated on a machine or in an application (a log file, the Windows Event Log, an API).
2. The Universal Forwarder reads it and sends it on port 9997 (compressed by default; SSL encryption must be configured explicitly in outputs.conf and inputs.conf — it does not turn itself on).
3. The Indexer receives it, parses it, and stores the events in an index as buckets.
4. The user opens the Search Head on port 8000 and writes an SPL search.
5. The Search Head distributes the search to the indexers, and each one searches its local data.
6. Results come back, get merged and sorted, and are presented as tables, dashboards, and alerts.

## Diagram: Data journey and components

```mermaid
flowchart LR
    SRC["Data Sources<br/>logs · events"] -->|collect| UF["Universal Forwarder"]
    UF -->|":9997"| IDX["Indexer<br/>parse · store"]
    IDX -->|results| SH["Search Head<br/>SPL · dashboards"]
    SH -->|search| IDX
    SH --- USER["User<br/>web :8000"]
    DS["Deployment Server"] -.->|"phone home :8089"| UF
    LM["License Manager"] -.->|usage| IDX
```

## Key points

- Indexer: receives data, indexes it, stores it in indexes, and answers search requests.
- Search Head: the search and dashboard interface; it distributes searches to the indexers and merges the results.
- Forwarder: collects data at the source and sends it; the Universal is lightweight, the Heavy can also parse and route.
- Deployment Server: distributes configuration and apps to forwarders centrally.
- License Manager: manages the daily data-volume license for the whole environment.
- Cluster Manager: manages Indexer Clustering (data replication).
- Key ports: 8000 for web, 8089 for management and the REST API, 9997 for receiving data from forwarders, 8088 for HEC.
- Everything lives under $SPLUNK_HOME (usually /opt/splunk), with configuration in etc/ and data in var/lib/splunk.

## Components: who does what

| Component | Its job | Exam note |
| --- | --- | --- |
| Universal Forwarder | Collects and sends only | No parsing, no indexing, no web interface |
| Heavy Forwarder | Collects + parsing + routing/filtering | Almost a full Splunk instance |
| Indexer | Parsing + indexing + storage + local search | Data lives here in buckets |
| Search Head | Distributes searches, merges results, dashboards | Does not store indexed data |
| Deployment Server | Distributes configuration to forwarders | Not for cluster members |
| License Manager | Manages daily indexing volume and pools | Counter resets at midnight in its time zone |
| Cluster Manager | Manages Indexer Clustering and replication | RF and SF come from here |
| Deployer | Distributes apps to a Search Head Cluster | Not the Deployment Server |

## Details the exam loves

- Default ports: Web 8000, splunkd management and REST 8089, forwarder receiving 9997, HEC 8088, KV Store 8191.
- $SPLUNK_HOME is usually /opt/splunk: configuration in etc/, data in var/lib/splunk, logs in var/log/splunk, and binaries in bin/.
- Enabling start at boot: splunk enable boot-start (usually run as the splunk user, not root).
- The default index for any data with no specified index is main.
- The first admin user is created from etc/system/local/user-seed.conf at first startup, after which the file is useless.
- Splunk likes high open-file ulimits and disabling Transparent Huge Pages on Linux — official performance recommendations that show up in installation questions.
- Every component talks to the others on 8089 for management, while the data itself moves on 9997 — do not confuse the management channel with the data channel.

## Config files

`server.conf` · `web.conf` · `inputs.conf` · `outputs.conf`

## Key commands

```bash
splunk start | stop | restart | status
splunk version
splunk show splunkd-port
splunk list index
```

## Worked examples

### The port map you must memorize

```
8000   Splunk Web (search interface)
8089   splunkd management / REST API
9997   receiving from forwarders
8088   HTTP Event Collector (HEC)
8191   KV Store
```

The exam's favorite question: which port does the forwarder send to? 9997. And the Search Head talks to peers on 8089.

### Everyday CLI commands

```
$SPLUNK_HOME/bin/splunk status
$SPLUNK_HOME/bin/splunk version
$SPLUNK_HOME/bin/splunk list index
$SPLUNK_HOME/bin/splunk show splunkd-port
```

$SPLUNK_HOME is usually /opt/splunk on Linux. Configuration is in etc/ and indexed data in var/lib/splunk.

### Apps and Add-Ons (Section 4 in the course)

```
etc/apps/<app_name>/
  default/   ← configuration shipped with the app (do not edit)
  local/     ← your own changes
  bin/       ← scripts
  lookups/   ← CSV files
```

An App is a complete bundle (dashboards + configuration), and an Add-On is a special kind of app whose purpose is ingesting data from a specific source (TA = Technology Add-on).

### Scenario: “data is not showing in search” — diagnosis order

```
# 1) Is the service even running?
splunk status
# Expected result: splunkd is running (PID: ...)

# 2) Does the index exist?
splunk list index | grep app_logs

# 3) Is Splunk itself complaining about something?
# Search: index=_internal log_level=ERROR | head 20

# 4) With what metadata did the data arrive?
# Search: index=* earliest=-1h | stats count by index, host, sourcetype
```

Walk in this order: service → index → internal errors → metadata. Most “no data” problems turn out to be a different sourcetype or host than the one you are searching for, not actual loss.

### First startup: admin and starting at boot

```
# etc/system/local/user-seed.conf (before first startup only)
[user_info]
USERNAME = admin
PASSWORD = <strong-password>

# After installation on Linux:
splunk enable boot-start -user splunk
splunk start
```

user-seed runs once at first startup and has no effect afterwards. Running as the splunk user rather than root is an approved security and performance practice.

## Hands-on lab: Lab: a tour of your Splunk installation

1. Run splunk status and confirm splunkd and splunkweb are running.
2. Open the web interface on port 8000, log in, look at Settings > Server settings > General settings, and note the hostname and time zone.
3. From the CLI run splunk list index and write down the names of your indexes.
4. Go into $SPLUNK_HOME/etc/apps, count the installed apps, open one, and see the difference between default and local.
5. Run the search index=_internal | head 5 and look at Splunk's own logs.

**Expected result:** You know where everything is: the version, the ports, the indexes, and the configuration directories — and you can explain who receives, who stores, and who searches without looking.

## Practice questions

### 1. Which port does the Universal Forwarder send data to the indexer on by default?

- A. 8000
- B. 8089
- C. 9997
- D. 8088

<details>
<summary>Answer &amp; explanation</summary>

**C** — 9997 is the receiving port. 8000 is web, 8089 is management and REST, and 8088 is HEC.

</details>

### 2. Which component is responsible for storing indexed data and answering search requests?

- A. Search Head
- B. Indexer
- C. Deployment Server
- D. Universal Forwarder

<details>
<summary>Answer &amp; explanation</summary>

**B** — The Indexer indexes, stores, and searches locally. The Search Head distributes searches and merges results; it does not store the data.

</details>

### 3. You need to distribute inputs.conf settings to 200 machines running forwarders. What do you use?

- A. License Manager
- B. Cluster Manager
- C. Deployment Server
- D. Search Head

<details>
<summary>Answer &amp; explanation</summary>

**C** — The Deployment Server distributes deployment apps to forwarders by server class.

</details>

## Exam traps

- ⚠️ The Search Head does not store indexed data; searches run on the indexers and results are merged at the SH.
- ⚠️ The Universal Forwarder has no web search interface and does not index; it is just a lightweight data carrier.

## Sources

- [Topology components](https://help.splunk.com/en/data-management/splunk-validated-architectures/introduction-to-splunk-validated-architectures/topology-components) — Splunk Help (official)
- [Splunk Enterprise Certified Admin — certification page](https://www.splunk.com/en_us/training/certification-track/splunk-enterprise-certified-admin.html) — Splunk (official)

---

[⬆ Table of contents](/splunk-enterprise-admin/) · [2. License Management ➡](/splunk-enterprise-admin/chapters/02-license-management/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/01-admin-basics/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><span style="flex:1"></span><a href="/splunk-enterprise-admin/chapters/02-license-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>2. License Management</strong></a></div>
