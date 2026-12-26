---
layout: page
title: "15. Fine Tuning Inputs"
permalink: /splunk-enterprise-admin/chapters/15-fine-tuning-inputs/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/)

> **Exam weight:** 5%
>
> Extra reading — not covered explicitly in the course

When data volume grows, the input phase becomes the bottleneck: forwarder throughput limits, queue sizes, and settings that protect against data loss or indexer choking.

## Detailed explanation

Performance tuning in the input phase: forwarder throughput limits (maxKBps), queue sizes between phases, and safety-versus-performance settings such as useACK and the persistent queue.

**Why it matters:** When data is delayed or lost under load, the cause is usually here. The exam loves bottleneck diagnosis: a slow forwarder? A full queue? An indexer disk?

### How it works, step by step

1. Measure first: look at _internal metrics for queues and thruput before changing anything.
2. The UF default throughput limit is 256 KBps — raise it if the network and indexer can handle it.
3. Data passes through parsingQueue then indexQueue; a full queue slows everything before it.
4. Queue sizes live in server.conf and consume memory, so increasing them has a cost.
5. Balance useACK and the persistent queue between no-loss guarantees and performance.

## Diagram: Queues and the bottleneck

```mermaid
flowchart LR
    UF["Universal Forwarder<br/>maxKBps = 256 by default"] --> PQ["parsingQueue"]
    PQ --> AQ["aggQueue"]
    AQ --> IQ["indexQueue"]
    IQ --> DISK["Writing to disk<br/>buckets"]
    DIAG["a full queue points at the next phase"] -.-> IQ
```

## Key points

- The UF default throughput limit is 256 KBps (limits.conf [thruput] maxKBps), and many delay problems are caused by this limit.
- Data passes through queues: parsingQueue then indexQueue; a full queue slows or stops receiving.
- Queue sizes are tuned in server.conf [queue] and affect memory usage.
- Settings such as useACK and the persistent queue balance safety against performance.
- Performance monitoring comes from the Monitoring Console and _internal metrics (queues and thruput).
- Getting host/source/sourcetype right early reduces correction work later.

## Queues in the processing pipeline

| Queue | Between which phases | A full queue points to |
| --- | --- | --- |
| parsingQueue | Input ← Parsing | Heavy parsing or complex transforms |
| aggQueue | Parsing ← Indexing (aggregation) | Processing pressure |
| indexQueue | Before writing to disk | Slow disk or overloaded indexing |

## Details the exam loves

- The UF default throughput limit is maxKBps = 256 KBps in limits.conf [thruput] — the most common silent bottleneck, and zero means no limit.
- Queue sizes are tuned in server.conf [queue] and consume memory, so increasing them has a cost and is not a magic fix.
- parallelIngestionPipelines in server.conf opens parallel processing pipelines on the indexer (one pipeline by default) and increases indexing capacity on strong machines.
- useACK and the persistent queue balance no-loss guarantees against performance — every extra guarantee costs speed.
- Diagnose before tuning: index=_internal source=*metrics.log group=queue and group=thruput, and the Monitoring Console shows the same picture graphically.
- Raising one end's limit (the forwarder) without the network and indexer keeping up just moves the bottleneck.
- Getting host/source/sourcetype right from the start reduces heavy correction and transform work later.

## Config files

`limits.conf` · `server.conf [queue]` · `outputs.conf`

## Key commands

```bash
index=_internal source=*metrics.log group=queue
splunk btool limits list thruput --debug
```

## Worked examples

### The forwarder throughput limit

```
# limits.conf on the Universal Forwarder
[thruput]
maxKBps = 0

# The default is 256 KBps — and 0 means no limit
```

Many “data is delayed” complaints are caused by this default limit. Raise it only if the network and indexer can keep up.

### Diagnose the bottleneck from _internal

```
index=_internal source=*metrics.log group=queue
| stats avg(current_size) as avg_size by name

index=_internal source=*metrics.log group=thruput
```

Data passes through parsingQueue then indexQueue. A full indexQueue is usually a disk/indexing problem, not a network one.

### Parallel ingestion pipelines on the indexer

```
# server.conf on the indexer
[general]
parallelIngestionPipelines = 2

# The default is one pipeline. Increasing helps on strong
# multi-core machines with high indexing volume,
# and consumes more memory and CPU
```

Do not increase pipelines blindly: measure the queues first. If indexQueue is the full one, the problem is disk, not processing pipelines.

### Reading queue numbers as diagnosis

```
index=_internal source=*metrics.log group=queue
| stats avg(current_size) as avg, max(max_size) as cap by name
| eval fill_pct = round(avg / cap * 100, 1)

# Quick interpretation:
# parsingQueue high  ← heavy parsing/transforms
# indexQueue high    ← slow disk or overloaded indexing
# everything calm but data delayed ← check maxKBps on the forwarder
```

Fill percentage matters more than the raw number. A queue regularly touching 100% means data is actually being delayed or lost.

## Hands-on lab: Lab: raise the limit and measure the difference

1. Check the current maxKBps value on your UF with splunk btool limits list thruput --debug.
2. Send a relatively large log file and measure how long it takes to fully arrive in search.
3. Raise maxKBps (or set it to 0), restart the forwarder, and repeat the measurement.
4. Watch the queues in _internal during sending in both cases.
5. Compare the numbers before and after and conclude where the real bottleneck is.

**Expected result:** You see the effect of the throughput limit yourself, and understand that tuning one end only moves the bottleneck — both ends must keep up.

## Practice questions

### 1. What is the Universal Forwarder's default throughput limit?

- A. There is no limit
- B. 256 KBps
- C. 10 MBps
- D. 1 GBps

<details>
<summary>Answer &amp; explanation</summary>

**B** — The default maxKBps is 256 in limits.conf [thruput], and it is a classic cause of delayed data.

</details>

### 2. The indexQueue is constantly full. Where is the problem, most likely?

- A. The network
- B. Disk or indexing speed on the indexer
- C. The license
- D. The sourcetype

<details>
<summary>Answer &amp; explanation</summary>

**B** — The indexQueue is the last stage before writing to disk; it being full points at storage/indexing, not sending.

</details>

### 3. You raised maxKBps a lot and data is still delayed. A possible explanation?

- A. The bottleneck moved to the indexer or the network
- B. The license slows sending
- C. The Search Head needs a restart
- D. The monitor needs a whitelist

<details>
<summary>Answer &amp; explanation</summary>

**A** — Tuning is a system: forwarder, network, and indexer. Raising one end exposes the next end's limit.

</details>

## Exam traps

- ⚠️ Raising maxKBps without the indexer being able to keep up just moves the problem; tuning must happen on both ends.
- ⚠️ A full indexQueue usually means a disk or indexing problem, not a network problem.

## Sources

- [Setting up deployment server apps (maxKBps thruput)](https://lantern.splunk.com/@api/deki/pages/5791/pdf/Setting%2bup%2bdeployment%2bserver%2bapps%2bfor%2bthe%2benterprise%2benvironment.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)
- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 14. Agentless Inputs](/splunk-enterprise-admin/chapters/14-agentless-inputs/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [16. Parsing Phase and Data ➡](/splunk-enterprise-admin/chapters/16-parsing-phase/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/14-agentless-inputs/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>14. Agentless Inputs</strong></a><a href="/splunk-enterprise-admin/chapters/16-parsing-phase/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>16. Parsing Phase and Data</strong></a></div>
