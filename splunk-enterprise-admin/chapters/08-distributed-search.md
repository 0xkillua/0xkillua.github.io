---
layout: page
title: "8. Distributed Search"
permalink: /splunk-enterprise-admin/chapters/08-distributed-search/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/08-distributed-search/)

> **Exam weight:** 10%
>
> In the course: Section 8 + Section 13 (distributed labs) + theory reinforcement

The second heavy section (10%). As data grows, the Search Head distributes searches across many indexers (search peers) and merges the results. As users grow, Search Head Clustering distributes the load and shares configuration across multiple Search Heads.

## Detailed explanation

As data and users grow, search becomes distributed: a Search Head sends the search to many indexer peers, each searches its own data, and results are merged at the SH. Search Head Clustering shares configuration and knowledge objects across multiple SHs.

**Why it matters:** 10% of the exam. Confusing SHC (for users and configuration) with Indexer Clustering (for replicating data) is one of the classic traps, and understanding distribution explains why one search is fast and another is slow.

### How it works, step by step

1. The user writes a search on the Search Head.
2. The SH sends the search to every search peer defined in distsearch.conf (or to a specific search group).
3. Each peer runs the search against its local buckets and returns partial results.
4. The SH merges, sorts, computes the final aggregations, and presents the result.
5. In SHC: the captain coordinates the work, and the deployer distributes apps to the members.
6. Scaling: more indexers for search and indexing speed, more SHs for concurrent users.

## Diagram: Distributed search

```mermaid
flowchart LR
    USER["User"] -->|SPL| SH["Search Head<br/>merge and sort"]
    SH -->|search| P1["Indexer Peer 1"]
    SH -->|search| P2["Indexer Peer 2"]
    SH -->|search| P3["Indexer Peer 3"]
    P1 -.->|results| SH
    P2 -.->|results| SH
    P3 -.->|results| SH
```

## Key points

- In distributed search: the SH sends the search to every peer, each peer searches its local data, and results come back to be merged and sorted at the SH.
- Peers are defined in distsearch.conf or from Settings > Distributed Search, and can be grouped into search groups.
- A Search Head Cluster is a group of SHs sharing knowledge objects and configuration, with a captain coordinating work and a deployer distributing apps.
- An Indexer Cluster is different: it replicates data (replication factor and search factor) and is managed by the Cluster Manager.
- Horizontal scaling: more indexers = faster search and indexing; more SHs = more users and concurrent searches.
- SH-to-peer communication happens on management port 8089 and requires mutual trust/authentication.

## Search Head Cluster vs Indexer Cluster

|  | SHC | Indexer Cluster |
| --- | --- | --- |
| What it scales | User count and concurrent search | Data protection and indexing/search speed |
| What it shares | Configuration and knowledge objects | Copies of buckets |
| Manager | Captain + Deployer | Cluster Manager |
| Key concepts | captain, deployer, KV Store | replication factor, search factor |

## Details the exam loves

- Search runs on every search peer against its local data, and the Search Head merges, sorts, and computes the final aggregations.
- Peers are defined in distsearch.conf or from Settings > Distributed search, and can be grouped into search groups so a given search goes to a given group.
- SH-to-peer communication is on management port 8089 and requires mutual authentication (pass4SymmKey or certificates).
- Indexer Clustering: replication factor (RF) is the number of data copies, and search factor (SF) is the number of immediately searchable copies. The usual values are RF=3 and SF=2.
- A Search Head Cluster practically needs at least 3 members, with a captain coordinating work and a deployer distributing apps and configuration.
- The Deployment Server does not deploy to any cluster members — SHC has the deployer and the indexer cluster has the Cluster Manager.
- A peer missing at search time means incomplete results with a warning, not a completely stopped search.
- Status commands: splunk show shcluster-status for SHC and splunk show cluster-status for the indexer cluster.

## Config files

`distsearch.conf` · `server.conf [shclustering]` · `server.conf [clustering]`

## Key commands

```bash
splunk add search-server <peer>:8089 -remoteUsername admin -remotePassword <pw>
splunk list search-server
splunk show shcluster-status
```

## Worked examples

### Defining a search peer

```
splunk add search-server indexer1:8089 \
  -remoteUsername admin -remotePassword <pw>
splunk list search-server
```

Peers are defined in distsearch.conf, and communication is on management port 8089. You can group them into search groups for dedicated searches.

### SHC vs Indexer Cluster — do not confuse them

```
Search Head Cluster : users + configuration and knowledge objects
                      captain coordinates, deployer distributes apps
Indexer Cluster     : copies of the data itself (replication)
                      Cluster Manager, RF and SF
```

This is the classic trap. The first scales user count; the second protects data from losing an indexer.

### SPL: search peer status

```
| rest /services/search/distributed/peers
| table title, status, replicationStatus

# Expected result (example):
# title          status   replicationStatus
# idx1:8089      Up       Successful
# idx2:8089      Up       Successful
# idx3:8089      Down     -
```

A down peer means incomplete results with a warning, not a stopped search. This number belongs in any monitoring dashboard for a distributed environment.

### RF and SF in numbers

```
Indexer Cluster: 4 indexers, RF=3, SF=2

Every bucket has 3 copies on 3 different indexers
of which two copies are immediately searchable

One indexer goes down:
  ← copies still exist, search works
  ← the Cluster Manager re-replicates to restore RF
Two go down at the same time:
  ← some buckets may be temporarily unsearchable
```

RF protects data from loss, and SF protects search from stopping. Confusing them with each other or with SHC is a guaranteed exam trap.

## Hands-on lab: Lab: a real distributed search

1. Run a second indexer in the lab (another VM, or the same machine on different ports if you must).
2. From the Search Head define it as a search peer under Settings > Distributed search > Search peers.
3. Send data to each indexer into an index with the same name.
4. Run a broad search, open the Job Inspector, and look at how work is distributed across peers.
5. Stop one peer, repeat the search, and observe the warning and the incomplete result.

**Expected result:** You see the search distributed and results merged at the SH, and understand that a missing peer means incomplete results, not a stopped search.

## Practice questions

### 1. In distributed search, where does the search actually run?

- A. On the Search Head only
- B. On each indexer peer against its local data, with results merged at the SH
- C. On the Deployment Server
- D. On the forwarder

<details>
<summary>Answer &amp; explanation</summary>

**B** — The SH distributes, merges, and sorts; the heavy work happens on the peers next to their data.

</details>

### 2. You have many users and searches slow down from crowding. The solution?

- A. Indexer Clustering
- B. Search Head Clustering
- C. Raising maxKBps
- D. A bigger license pool

<details>
<summary>Answer &amp; explanation</summary>

**B** — User crowding = SHC. Data replication and protection = Indexer Cluster. Do not swap them.

</details>

### 3. Who distributes apps to Search Head Cluster members?

- A. Deployment Server
- B. Deployer
- C. Cluster Manager
- D. License Manager

<details>
<summary>Answer &amp; explanation</summary>

**B** — The deployer serves SHC, the Cluster Manager serves the indexer cluster, and the Deployment Server serves forwarders.

</details>

## Exam traps

- ⚠️ Confusing Search Head Clustering with Indexer Clustering is a classic trap: the first is for users and configuration, the second for replicating data.
- ⚠️ The deployer distributes apps to SHC members, not the Deployment Server.

## Sources

- [About distributed search](https://help.splunk.com/en/splunk-enterprise/administer/distributed-search/9.4) — Splunk Help (official)
- [About search head clustering](https://help.splunk.com/en/splunk-enterprise/administer/distributed-search/9.4/overview-of-search-head-clustering/about-search-head-clustering) — Splunk Help (official)

---

[⬅ 7. Getting Data In](/splunk-enterprise-admin/chapters/07-getting-data-in/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [9. Getting Data In – Staging ➡](/splunk-enterprise-admin/chapters/09-getting-data-in-staging/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/08-distributed-search/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/07-getting-data-in/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>7. Getting Data In</strong></a><a href="/splunk-enterprise-admin/chapters/09-getting-data-in-staging/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>9. Getting Data In – Staging</strong></a></div>
