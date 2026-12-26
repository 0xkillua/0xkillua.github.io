---
layout: page
title: "9. Getting Data In – Staging"
permalink: /splunk-enterprise-admin/chapters/09-getting-data-in-staging/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/)

> **Exam weight:** 5%
>
> Theory reinforcement alongside Section 9 and Section 14 in the course

A short section but the key to everything after it: data passes through three phases — input, then parsing, then indexing — and every setting in Splunk works in a specific phase on a specific component.

## Detailed explanation

Data passes through three phases: input (receiving and assigning metadata), parsing (breaking events, extracting time, transforms), and indexing (writing and indexing). Every setting works in a specific phase on a specific component.

**Why it matters:** This is the map that explains half of all configuration mistakes: props.conf on a UF does not change event breaking because it does no parsing at all. Without this map you will edit in the wrong place every time.

### How it works, step by step

1. Input phase on the forwarder or indexer: receiving raw data and assigning host/source/sourcetype and encoding.
2. Parsing phase on the first indexer or Heavy Forwarder: line breaking, timestamp, and transforms.
3. Indexing phase on the indexer: writing events into buckets and building tsidx.
4. After that, search reads from the index — any index-time change does not affect what is already stored.

## Diagram: The three phases and where each happens

```mermaid
flowchart LR
    IN["INPUT<br/>forwarder / indexer<br/>inputs.conf"] --> PARSE["PARSING<br/>indexer / heavy fwd<br/>props + transforms"]
    PARSE --> INDEX["INDEXING<br/>indexer<br/>indexes.conf"]
    INDEX --> SEARCH["SEARCH<br/>search head"]
    NOTE["A parsing setting on the UF = no effect"] -.-> PARSE
```

## Key points

- Input phase: receiving raw data and assigning host/source/sourcetype and encoding (charset).
- Parsing phase: breaking events (line breaking), extracting the timestamp, and applying transforms such as masking, dropping, and routing.
- Indexing phase: writing events into the index and building tsidx files.
- The UF works in the input phase only; parsing happens on the first indexer or Heavy Forwarder the data meets.
- Knowing the phase determines where a setting belongs: props.conf for parsing must be on the indexer/HF, not on the UF.

## The phases: where they happen and their files

| Phase | Where it happens | Configuration files |
| --- | --- | --- |
| Input | Forwarder or indexer | inputs.conf |
| Parsing | Indexer or Heavy Forwarder | props.conf + transforms.conf |
| Indexing | Indexer | indexes.conf |
| Search | Search Head + peers | authorize.conf + knowledge objects |

## Details the exam loves

- Input: receiving raw data and assigning host/source/sourcetype and encoding (charset). The Universal Forwarder works here only.
- Parsing: breaking events (line breaking), extracting the timestamp, and applying transforms (masking/dropping/routing).
- Indexing: writing events into buckets and building tsidx files — from here the data is fixed.
- Index-time vs search-time: parsing and transform settings apply before storage and do not change what is stored, while search-time field extractions apply at search time.
- The classic mistake: editing props.conf on the Universal Forwarder and expecting breaking to change — the UF does no parsing at all.
- A Heavy Forwarder does parse, so it can mask, drop, or route data before it reaches the indexer — which affects licensing and volume.

## Config files

`props.conf` · `transforms.conf` · `inputs.conf`

## Key commands

```bash
splunk btool props list <sourcetype> --debug
```

## Worked examples

### The three phases and where each happens

```
INPUT     receiving + host/source/sourcetype   (forwarder/indexer)
PARSING   event breaking + time + transforms    (indexer / heavy fwd)
INDEXING  writing buckets + building tsidx       (indexer)
```

The UF works in INPUT only. Any parsing setting on the UF alone does nothing.

### Scenario: you edited props.conf and nothing changed

```
# Edited on the Universal Forwarder:
[app_log]
SHOULD_LINEMERGE = false

# Result: nothing. The UF does no parsing.
# Correct: the same setting on the indexer or Heavy Forwarder
```

This is the most famous scenario question in this area: the problem is not the setting, it is its location.

### Index-time vs search-time: field extraction

```
# index-time (props.conf on the indexer):
[myjson]
INDEXED_EXTRACTIONS = json
KV_MODE = none

# search-time (props.conf on the Search Head):
[myapp]
EXTRACT-user = user=(?<user>\w+)

# The difference: the first is stored with the event and grows the index,
# the second is computed at search time and can be changed retroactively
```

Decision rule: what you need in every search and filter by often may be index-time; the rest is cheaper and easier to change as search-time.

### Scenario: a setting in the wrong place

```
# On the Universal Forwarder (wrong — does nothing):
[app_log]
SHOULD_LINEMERGE = false
SEDCMD-mask = s/password=\S+/password=***/g

# Correct: the same on the indexer or Heavy Forwarder
# because the UF works in the input phase only and does no parsing
```

This is the most dangerous security scenario: you think you are masking passwords while they are stored raw because the setting is on the wrong component. Always verify with an actual search after any masking.

## Hands-on lab: Lab: draw an event's journey

1. Pick a data source that actually works in your environment (a log file on a remote machine, for example).
2. Trace its journey step by step: from the file, to the forwarder, to the network, to the indexer, to the bucket, to search.
3. Next to each step write: the phase (input/parsing/indexing), the component, and the responsible configuration file.
4. Identify one point where a failure loses data, and one where a mistake delivers distorted data.

**Expected result:** A mental map that lets you pinpoint where any setting and any problem belongs, without guessing.

## Practice questions

### 1. Line-breaking settings must be on which component to work?

- A. Universal Forwarder
- B. Indexer or Heavy Forwarder
- C. Search Head
- D. Deployment Server

<details>
<summary>Answer &amp; explanation</summary>

**B** — Parsing happens on the first indexer or HF the data meets. The UF passes it through raw.

</details>

### 2. Assigning the sourcetype happens in which phase?

- A. Parsing
- B. Indexing
- C. Input
- D. Search

<details>
<summary>Answer &amp; explanation</summary>

**C** — Metadata (host/source/sourcetype) is assigned in the input phase, then parsing works based on the sourcetype.

</details>

### 3. You changed a masking setting today. What happens to data indexed yesterday?

- A. It is modified retroactively
- B. It does not change; index-time changes affect only what comes next
- C. It is deleted
- D. It is re-indexed automatically

<details>
<summary>Answer &amp; explanation</summary>

**B** — What is stored is fixed. That is why parsing and transform settings must be tested before committing.

</details>

## Exam traps

- ⚠️ The classic trap: editing props.conf on the Universal Forwarder and expecting event breaking to change — it will not, because it does no parsing.
- ⚠️ A Heavy Forwarder does parse, so it can apply transforms before data reaches the indexer.

## Sources

- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 8. Distributed Search](/splunk-enterprise-admin/chapters/08-distributed-search/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [10. Configuring Forwarders ➡](/splunk-enterprise-admin/chapters/10-configuring-forwarders/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/08-distributed-search/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>8. Distributed Search</strong></a><a href="/splunk-enterprise-admin/chapters/10-configuring-forwarders/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>10. Configuring Forwarders</strong></a></div>
