---
layout: page
title: "4. Splunk Indexes"
permalink: /splunk-enterprise-admin/chapters/04-indexes/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/04-indexes/)

> **Exam weight:** 10%
>
> In the course: Section 6 Splunk Indexes

One of the heaviest sections (10% of the exam). An index is where indexed data is stored, made of buckets that live a life cycle from hot to frozen. Retention is controlled by size or by age, whichever comes first.

## Detailed explanation

An index is the store for indexed data, made of buckets: each bucket is a directory holding the compressed raw data (rawdata) and index files (tsidx). A bucket grows and matures from hot to warm to cold, then frozen.

**Why it matters:** This is 10% of the exam and the heart of storage and retention management. Many questions revolve around: how long will the data live? When is it deleted? And which setting controls that?

### How it works, step by step

1. New events are written into a hot bucket that is open for writing and searching at the same time.
2. When the hot bucket reaches a certain size or age, it closes and becomes warm, and a new hot bucket opens.
3. Older warm buckets move to cold (cheaper, slower storage) according to indexes.conf settings.
4. When a bucket passes the retention limit (size maxTotalDataSizeMB or age frozenTimePeriodInSecs), it becomes frozen: deleted or archived outside Splunk.
5. The fishbucket stores file fingerprints and read positions so data is not indexed twice.
6. Integrity checking with hashes (enableDataIntegrityControl) confirms the data has not been tampered with.

## Diagram: The bucket life cycle

```mermaid
flowchart LR
    HOT["HOT<br/>writing + search<br/>homePath"] --> WARM["WARM<br/>closed, searchable<br/>homePath"]
    WARM --> COLD["COLD<br/>cheaper storage<br/>coldPath"]
    COLD --> FROZEN["FROZEN<br/>delete or external archive"]
    FROZEN -.->|manual restore| THAWED["THAWED<br/>thawedPath"]
    RET["retention: maxTotalDataSizeMB or frozenTimePeriodInSecs<br/>whichever is reached first governs"] -.-> COLD
```

## Key points

- Bucket life cycle: hot (written to and searched) → warm (closed to writing) → cold (cheaper storage) → frozen (deleted or archived outside Splunk).
- Each bucket contains rawdata (the compressed raw data, journal.gz) and tsidx index files.
- indexes.conf: homePath for hot/warm, coldPath for cold, thawedPath for data restored from archive.
- Retention: maxTotalDataSizeMB for total size and frozenTimePeriodInSecs for age; whichever is reached first is enforced.
- The fishbucket is an internal index (_fishbucket) storing file fingerprints (CRC) and read positions so monitor does not re-index the same data.
- Integrity checking: enableDataIntegrityControl stores bucket hashes, and splunk check-integrity verifies them.
- Built-in indexes: main (default), _internal (Splunk's own logs), _audit (user activity).

## Bucket states

| State | Written to? | Searched? | Location |
| --- | --- | --- | --- |
| Hot | Yes | Yes | homePath |
| Warm | No, closed | Yes | homePath |
| Cold | No | Yes, slower | coldPath |
| Frozen | No | No | Outside Splunk: delete or archive |
| Thawed | No | Yes, after restore | thawedPath |

## Details the exam loves

- Key defaults: maxTotalDataSizeMB = 500000 (500 GB) and frozenTimePeriodInSecs = 188697600 seconds (about 6 years) — so without tuning, data lives for years.
- Hot bucket size: maxDataSize = auto means 750 MB, and auto_high_volume means 10 GB for high-volume indexes.
- Retention runs on two conditions together: total size maxTotalDataSizeMB and age frozenTimePeriodInSecs, and the first condition met drops the oldest buckets.
- Each bucket is a directory whose name starts with db_ (or rb_ for replicated copies), containing rawdata/journal.gz for compressed raw data and .tsidx files for indexing.
- A bucket moves from hot to warm when it reaches maxDataSize, or maxHotSpanSecs age, or the hot bucket count limit.
- Archiving instead of deleting: coldToFrozenDir moves frozen buckets to an archive directory, and coldToFrozenScript runs a custom script. Restoring is manual, by moving the bucket to thawedPath.
- Integrity checking: enableDataIntegrityControl = true stores hashes, verified with splunk check-integrity -index <name>.
- The _fishbucket is an internal index storing monitored file fingerprints and read positions — the secret behind no duplicate indexing.
- Deleting data from an index: the delete command only hides it from search; actual deletion is done by cleaning the index (splunk clean eventdata -index <name>), which stops the service.

## Config files

`indexes.conf` · `server.conf [diskUsage]`

## Key commands

```bash
splunk add index <name>
splunk list index
| dbinspect index=main
splunk check-integrity -index <name>
```

## Worked examples

### indexes.conf: an index with clear retention

```
[app_logs]
homePath   = $SPLUNK_DB/app_logs/db
coldPath   = $SPLUNK_DB/app_logs/colddb
thawedPath = $SPLUNK_DB/app_logs/thaweddb
maxTotalDataSizeMB = 51200
frozenTimePeriodInSecs = 7776000
```

51200 MB means 50 GB total size, and 7776000 seconds means 90 days. Whichever is reached first drops data to frozen.

### dbinspect: look at buckets from search

```
| dbinspect index=app_logs
| stats count by state

| dbinspect index=main
| table bucketId state sizeOnDiskMB startEpoch endEpoch
```

state shows hot/warm/cold. This is the fastest way to see your data distribution and each bucket's size.

### The bucket life cycle

```
HOT    written to and searched (homePath)
WARM   closed to writing, still searched (homePath)
COLD   cheaper storage (coldPath)
FROZEN deleted or archived outside Splunk
```

Each bucket is a directory containing rawdata (compressed journal.gz) and tsidx files. Frozen is not a storage stage inside Splunk.

### Retention math in numbers before writing the setting

```
Daily raw input:            20 GB/day
Required retention period:  90 days
Total raw volume:           20 × 90 = 1800 GB
After compression (~15%):   ≈ 270 GB on disk

# indexes.conf
[app_logs]
maxTotalDataSizeMB = 512000
frozenTimePeriodInSecs = 7776000
```

512000 MB means a 500 GB safety ceiling, and 7776000 seconds means 90 days. Whichever is reached first governs: if size fills up before 90 days, the oldest data gets archived early — always review your numbers.

### Restoring an archived bucket (thawed)

```
# 1) Copy the bucket directory from the archive to the restore path
cp -r /archive/app_logs/db_1712345678_1712000000_42 \
      $SPLUNK_DB/app_logs/thaweddb/

# 2) Rebuild index files if missing
splunk rebuild $SPLUNK_DB/app_logs/thaweddb/db_1712345678_1712000000_42

# 3) Restart, then search the old period
splunk restart
```

Frozen does not come back with a button; restoring is manual, by moving the bucket to thawedPath. That is why the archive-vs-delete decision is a compliance decision, not just storage.

## Hands-on lab: Lab: create an index and watch the buckets

1. From Settings > Indexes create a new index named lab_index with a small max size (for example 1 GB).
2. Send trial data: upload a small log file from Add Data and direct it to lab_index.
3. Run | dbinspect index=lab_index and look at the bucket, its state, and its size.
4. On disk, go into $SPLUNK_DB/lab_index/db and look at the bucket directory and the rawdata inside it.
5. Change frozenTimePeriodInSecs to a very small value in indexes.conf, restart, and watch what happens to the old data.

**Expected result:** You connect what you see in search (dbinspect) with what is on disk (bucket directories), and understand that retention runs on size and age together.

## Practice questions

### 1. An index has both maxTotalDataSizeMB and frozenTimePeriodInSecs. Which governs data deletion?

- A. Size only
- B. Age only
- C. Whichever is reached first
- D. The larger of the two values

<details>
<summary>Answer &amp; explanation</summary>

**C** — Both run together, and the first limit reached drops the oldest buckets to frozen. Forgetting one of them is a famous trap.

</details>

### 2. What is the fishbucket for?

- A. Storing archived data
- B. Keeping file fingerprints and read positions so data is not indexed twice
- C. Replicating data between indexers
- D. Compressing old buckets

<details>
<summary>Answer &amp; explanation</summary>

**B** — _fishbucket stores CRC and read position for each monitored file, so a restart does not re-index old data.

</details>

### 3. Data has reached frozen. What does that mean?

- A. It moved to cheaper storage inside Splunk
- B. It was deleted or archived outside Splunk, per configuration
- C. It became read-only but is still searchable
- D. It was compressed further

<details>
<summary>Answer &amp; explanation</summary>

**B** — Frozen is the end of life inside Splunk: either deletion or external archiving via coldToFrozenDir/Script, and restoring is manual into thawedPath.

</details>

## Exam traps

- ⚠️ Frozen is not a storage stage inside Splunk: data is either deleted or moved to an external archive via coldToFrozenScript/Dir.
- ⚠️ Size-based and age-based retention run together; many people think only one of them governs.
- ⚠️ Deleting a bucket manually from disk without Splunk knowing can break the index; use Splunk's own commands.

## Sources

- [Configure index storage](https://help.splunk.com/en/data-management/manage-splunk-enterprise-indexers/10.0/manage-index-storage/configure-index-storage) — Splunk Help (official)
- [Set a retirement and archiving policy](https://help.splunk.com/en/data-management/manage-splunk-enterprise-indexers/10.4/back-up-and-archive-your-indexes/set-a-retirement-and-archiving-policy) — Splunk Help (official)

---

[⬅ 3. Splunk Configuration Files](/splunk-enterprise-admin/chapters/03-configuration-files/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [5. Splunk User Management ➡](/splunk-enterprise-admin/chapters/05-user-management/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/04-indexes/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/03-configuration-files/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>3. Splunk Configuration Files</strong></a><a href="/splunk-enterprise-admin/chapters/05-user-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>5. Splunk User Management</strong></a></div>
