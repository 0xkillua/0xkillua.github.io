---
layout: page
title: "10. Configuring Forwarders"
permalink: /splunk-enterprise-admin/chapters/10-configuring-forwarders/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/)

> **Exam weight:** 5%
>
> In the course: Section 10 Forwarder Deployment Topologies

outputs.conf is the forwarder's brain for the decision “send where, and how”: indexer groups, load balancing, acknowledgment, encryption. The extra options are the difference between an environment that works and one that loses data.

## Detailed explanation

outputs.conf controls where and how a forwarder sends: indexer groups, load balancing (autoLB), acknowledgment (useACK), compression, and encryption. The UF also has a default throughput limit that can become a bottleneck.

**Why it matters:** A wrong setting here means data getting lost or one indexer carrying all the load. The exam loves scenario questions: why is data delayed? Why is one indexer full and another empty?

### How it works, step by step

1. Define a destination group in outputs.conf: [tcpout:<group>] with server= listing the indexers.
2. Set defaultGroup in [tcpout] so data goes to the right group.
3. Enable autoLB=true so load is distributed instead of sticking to the first indexer.
4. Decide useACK based on data sensitivity: acknowledgment versus performance.
5. Check the maxKBps throughput limit in limits.conf if data is delayed.
6. Monitor tcpout connections in _internal metrics to confirm distribution is working.

## Diagram: Load balancing vs cloning

```mermaid
flowchart TD
    UF["Universal Forwarder<br/>outputs.conf"] -->|autoLB| I1["Indexer 1"]
    UF -->|autoLB| I2["Indexer 2"]
    HF["Heavy Forwarder"] -->|clone| GA["Group A — prod"]
    HF -->|clone| GB["Group B — archive"]
    ACK["useACK = receipt acknowledgment, higher safety, lower performance"] -.-> UF
```

## Key points

- outputs.conf: [tcpout] defaultGroup sets the default group, and [tcpout:<group>] server= lists the indexers.
- autoLB=true distributes data across indexers in rotation; without it the forwarder sticks to the first available indexer.
- useACK=true makes the forwarder wait for an acknowledgment before considering data sent (higher safety, lower performance).
- Data can be compressed and SSL-encrypted between forwarder and indexer.
- The UF has a default throughput limit (maxKBps in limits.conf, 256 KBps) that can become a bottleneck if not tuned.
- Cloning (sending the same data to more than one group) is different from load balancing (distributing it).

## Important outputs.conf options

| Option | Meaning |
| --- | --- |
| defaultGroup | The default group data goes to |
| server | The list of indexers in the group (host:9997) |
| autoLB | Distributing load across group members in rotation |
| autoLBFrequency | How often it switches destination (30 seconds by default) |
| useACK | Waiting for an acknowledgment before considering data sent |
| compressed | Compressing data while sending |
| sslCertPath / sslPassword | Encrypting the connection with SSL |

## Details the exam loves

- Without autoLB the forwarder sticks to the first available indexer — the most common cause of a hotspot in a multi-indexer environment.
- Load balancing splits data across a group, while cloning sends a full copy to more than one group — do not confuse them.
- Selective routing: _TCP_ROUTING in inputs.conf or transforms sends specific events to a specific group.
- useACK is a network-level acknowledgment, not confirmation that data was indexed and permanently stored.
- The UF default throughput limit is maxKBps = 256 in limits.conf [thruput], and zero means no limit.
- Monitoring connections: index=_internal source=*metrics.log group=tcpout_connections.
- The forwarder buffers data in a queue if the destination is down and sends it when it returns — but the queue has a limit, so a long outage can lose data.

## Config files

`outputs.conf` · `limits.conf [thruput]` · `server.conf`

## Key commands

```bash
splunk list forward-server
splunk btool outputs list --debug
index=_internal source=*metrics.log group=tcpout_connections
```

## Worked examples

### outputs.conf: a destination group with load balancing

```
[tcpout]
defaultGroup = indexers

[tcpout:indexers]
server = idx1:9997, idx2:9997, idx3:9997
autoLB = true
useACK = true
```

autoLB distributes across everyone in rotation. Without it the forwarder sticks to the first available indexer and creates a hotspot.

### Load balancing vs cloning

```
autoLB   : data is split across group members
cloning  : the same data goes to more than one complete group
useACK   : wait for acknowledgment before considering it sent
```

Confusing distribution with copying is a ready-made exam question. And ACK is a network acknowledgment, not a final indexing confirmation.

### Encrypting the forwarder-to-indexer connection

```
# outputs.conf on the forwarder
[tcpout:indexers]
server = idx1:9997, idx2:9997
autoLB = true
useACK = true
sslCertPath = $SPLUNK_HOME/etc/auth/server.pem
sslPassword = <password>
sslVerifyServerCert = true
```

Compression is on by default, but encryption must be configured explicitly on both ends (forwarder and indexer). Sensitive data over an untrusted network without SSL is a real risk.

### Selective routing: specific events to a specific group

```
# inputs.conf on the forwarder
[monitor:///var/log/security.log]
index = security
sourcetype = security_log
_TCP_ROUTING = secure_group

# outputs.conf
[tcpout:secure_group]
server = secure-idx:9997
useACK = true
```

_TCP_ROUTING sends this input to a specific destination group instead of the default — useful for isolating sensitive data or routing an archive copy.

## Hands-on lab: Lab: distribute the load and watch it

1. On your UF open outputs.conf and define a group containing the real indexer and another one (real or dummy).
2. Enable autoLB = true and restart the forwarder.
3. Send data and search: index=_internal source=*metrics.log group=tcpout_connections
4. Observe connections moving between destinations, and what happens when a destination goes down.
5. Try useACK = true and compare the feel of performance and safety.

**Expected result:** You understand the practical difference between distribution and copying, and that the default throughput limit maxKBps (256 KBps) can be the cause of delayed data.

## Practice questions

### 1. All forwarders send to one indexer and the other is empty. The most likely cause?

- A. autoLB is not enabled
- B. The license is small
- C. useACK is enabled
- D. The sourcetype is wrong

<details>
<summary>Answer &amp; explanation</summary>

**A** — Without autoLB the forwarder sticks to the first available destination. Enabling it distributes load across the group.

</details>

### 2. What exactly does useACK = true guarantee?

- A. That data was indexed and permanently stored
- B. That the indexer acknowledged receiving the data at the network level
- C. That data was encrypted
- D. That search will be faster

<details>
<summary>Answer &amp; explanation</summary>

**B** — ACK is a receipt acknowledgment, not an indexing guarantee. Higher safety in exchange for lower performance.

</details>

### 3. You want the same data to reach a production group and an archive group together. What is that called?

- A. Load balancing
- B. Cloning
- C. Replication factor
- D. Search groups

<details>
<summary>Answer &amp; explanation</summary>

**B** — A full copy to more than one group = cloning. Distribution splits data; copying duplicates it.

</details>

## Exam traps

- ⚠️ Without autoLB, all forwarders can stick to one indexer and create a hotspot.
- ⚠️ useACK acknowledges receipt at the network level, not that data has been indexed and permanently stored.

## Sources

- [Consolidate data from multiple hosts](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/forward-data/consolidate-data-from-multiple-hosts) — Splunk Help (official)
- [Data collection architecture](https://lantern.splunk.com/@api/deki/pages/5820/pdf/Data%2bcollection%2barchitecture.pdf?stylesheet=default&mt-language=ES) — Splunk Lantern (official)

---

[⬅ 9. Getting Data In – Staging](/splunk-enterprise-admin/chapters/09-getting-data-in-staging/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [11. Forwarder Management ➡](/splunk-enterprise-admin/chapters/11-forwarder-management/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/09-getting-data-in-staging/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>9. Getting Data In – Staging</strong></a><a href="/splunk-enterprise-admin/chapters/11-forwarder-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>11. Forwarder Management</strong></a></div>
