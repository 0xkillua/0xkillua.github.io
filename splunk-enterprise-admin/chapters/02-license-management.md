---
layout: page
title: "2. License Management"
permalink: /splunk-enterprise-admin/chapters/02-license-management/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/02-license-management/)

> **Exam weight:** 5%
>
> Extra reading — the course does not cover it directly

Splunk Enterprise licensing is measured by the volume of data indexed per day (ingest volume), not by user count or storage size. This section explains the license types and what happens when you exceed the limit.

## Detailed explanation

Splunk Enterprise licensing is measured by the volume of data indexed each day (ingest volume) before compression, and it is managed centrally by a License Manager that distributes the volume across pools for each group of indexers.

**Why it matters:** Exceeding the volume does not stop indexing, but it generates warnings, and accumulating them past your license type's limit disables searching (small Enterprise: 45 warnings in 60 days; Trial: 5 in 30 days). Understanding this mechanism is the difference between a working environment and a locked one, on the exam and in real life.

### How it works, step by step

1. Each indexer measures its indexed data volume and reports it to the License Manager.
2. The License Manager totals the usage and compares it against the license volume and the assigned pool.
3. The counter resets every day at midnight in the License Manager's time zone.
4. If usage exceeds the limit, a license violation is recorded and a warning is shown to administrators.
5. Accumulating warnings past your license type's limit means a violation: searching is disabled (except _internal) until the problem is fixed or the license is increased, while indexing keeps running the whole time.
6. _internal data does not count, so Splunk monitoring itself does not eat into your license.

## Diagram: License accounting and violations

```mermaid
flowchart TD
    IDX1["Indexer 1"] -->|usage report| LM["License Manager"]
    IDX2["Indexer 2"] -->|usage report| LM
    LM --> POOL["License Pools"]
    POOL --> CHECK{"Daily usage<br/>over the limit?"}
    CHECK -->|no| OK["Normal operation"]
    CHECK -->|yes| WARN["license warning"]
    WARN --> ACC{"Accumulated warnings<br/>past the type limit?"}
    ACC -->|no| OK
    ACC -->|yes| VIOL["Violation: search stops<br/>indexing continues"]
```

## Key points

- The license measures daily indexed volume before any compression, and resets every day at midnight in the License Manager's time zone.
- Types: Enterprise (paid), Trial (60 days, 500 MB/day, all features), Free (500 MB/day with no authentication or alerting), and the Forwarder license for the UF.
- In a distributed environment, the central License Manager distributes volume across License Pools, and each indexer reports its usage to it.
- Exceeding the daily limit generates a license warning. Violation conditions differ by license type: Enterprise under 100 GB/day is in violation after 45 warnings in 60 days and searching stops, while Trial is after 5 warnings in 30 days. Indexing continues in both cases, and _internal search never stops.
- Internal index data (_internal) does not count against the license.
- A license is added from Settings > Licensing or from an XML file in etc/licenses.

## License types

| Type | Daily volume | Restrictions |
| --- | --- | --- |
| Enterprise | Per contract | All features |
| Trial | 500 MB for 60 days | All features, then converts to Free |
| Free | 500 MB | No authentication, no alerting, no distributed search |
| Forwarder | — | For the Universal Forwarder only |

## Details the exam loves

- The license measures the volume of data indexed per day before compression (ingest), not storage size or user count.
- The counter resets every day at midnight in the License Manager's time zone, not each indexer's.
- In a distributed environment: a central License Manager, indexers (license peers) reporting usage to it, and volume split across license pools.
- Exceeding the limit = a license warning. A violation happens when warnings accumulate: Enterprise under 100 GB/day after 45 warnings in 60 days, Trial after 5 warnings in 30 days.
- During a violation: searching stops (except _internal search) but indexing continues — data is not lost, you just cannot search it.
- Internal index data (_internal, _audit, and others) does not count against the license.
- A license is added from Settings > Licensing or an XML file in etc/licenses, and the License Manager usually needs a restart after adding a new license.
- Usage search: index=_internal source=*license_usage.log — its key fields are type=Usage, st for sourcetype, and b for volume in bytes.

## Config files

`server.conf [license]` · `etc/licenses/*.xml`

## Key commands

```bash
splunk list licenses
splunk show license
index=_internal source=*license_usage.log type=Usage
```

## Worked examples

### License usage search: who is eating the volume?

```
index=_internal source=*license_usage.log type=Usage
| stats sum(b) as bytes by st
| eval GB = round(bytes/1024/1024/1024, 2)
| sort - GB
```

st is the sourcetype. This is the first search to run when usage approaches the limit: find the source eating the volume and deal with it.

### License types in one line each

```
Enterprise : paid, with an agreed daily volume
Trial      : 60 days, 500 MB/day, all features
Free       : 500 MB/day, no users and no alerts
Forwarder  : for the Universal Forwarder only
```

Free is not Trial: no authentication and no alerting, and that is a famous exam trap.

### SPL: today's usage against the limit

```
index=_internal source=*license_usage.log type=Usage earliest=@d
| stats sum(b) as bytes by idx
| eval GB = round(bytes/1024/1024/1024, 2)
| sort - GB

# Expected result (example):
# idx        GB
# main       6.42
# security   2.18
# network    0.35
```

idx is the index and b is volume in bytes. Compare the total against your daily license limit, and if it is close, look at the breakdown by sourcetype (st) to find who is responsible.

### Scenario in numbers: how a violation forms

```
Trial license: 500 MB/day limit

Day 1: indexed 620 MB  ← license warning (1)
Day 2: indexed 480 MB  ← fine, no warning
Day 3: indexed 700 MB  ← warning (2)
...
5 warnings in 30 days   ← violation: searching stops
                          indexing continues, _internal works
```

Exceeding on one day is not a disaster; accumulating warnings is. That is why monitoring daily usage matters more than reacting after the shutdown.

## Hands-on lab: Lab: read your license and your usage

1. Open Settings > Licensing and check your license type, allowed daily volume, and current usage.
2. Run the license_usage search above and identify the sourcetype consuming the most in your environment.
3. Look at the License pools tab if present, and understand which pool is assigned to whom.
4. Compare these numbers: your license type, your daily limit, and your biggest consumer.

**Expected result:** You can answer: what the license is measured on, when it resets, and what happens if you exceed the limit (a warning, and when warnings accumulate searching stops while indexing continues).

## Practice questions

### 1. What is Splunk Enterprise licensing measured on?

- A. Number of users
- B. Size of data stored on disk after compression
- C. Volume of data indexed daily before compression
- D. Number of indexers

<details>
<summary>Answer &amp; explanation</summary>

**C** — The license is on daily indexed volume before any compression, and the counter resets at midnight in the License Manager's time zone.

</details>

### 2. You exceeded the daily license limit once. What happens immediately?

- A. Indexing stops
- B. A license warning is recorded and indexing and searching continue
- C. The excess data is deleted
- D. Splunk shuts down completely

<details>
<summary>Answer &amp; explanation</summary>

**B** — One exceedance = just a warning. Searching stops when warnings accumulate past your license type's limit (small Enterprise 45 in 60 days, Trial five in 30 days), and indexing continues even then.

</details>

### 3. Which data does not count against the license volume?

- A. index=main data
- B. _internal data
- C. HEC data
- D. Forwarder data

<details>
<summary>Answer &amp; explanation</summary>

**B** — Internal indexes such as _internal do not count, so Splunk monitoring itself does not eat into your license.

</details>

## Exam traps

- ⚠️ The license is on daily indexing volume, not on the size of data stored on disk after compression.
- ⚠️ The Free license is not a full-featured trial: no users/roles and no alerts, and that comes up on the exam.

## Sources

- [About license violations](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/manage-splunk-licenses/about-license-violations) — Splunk Help (official)

---

[⬅ 1. Splunk Admin Basics](/splunk-enterprise-admin/chapters/01-admin-basics/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [3. Splunk Configuration Files ➡](/splunk-enterprise-admin/chapters/03-configuration-files/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/02-license-management/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/01-admin-basics/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>1. Splunk Admin Basics</strong></a><a href="/splunk-enterprise-admin/chapters/03-configuration-files/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>3. Splunk Configuration Files</strong></a></div>
