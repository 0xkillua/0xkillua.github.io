---
layout: page
title: "17. Manipulating Raw Data"
permalink: /splunk-enterprise-admin/chapters/17-manipulating-raw-data/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/17-manipulating-raw-data/)

> **Exam weight:** 5%
>
> In the course: Section 14 LAB Data Onboarding Overview

The last blueprint section: modifying data before it is indexed — masking sensitive data, dropping noise, or routing events to a different index. The tools: transforms.conf and SEDCMD in props.conf.

## Detailed explanation

Modifying data before it is indexed: masking sensitive data (SEDCMD), dropping noise (nullQueue), routing to another index, or changing host/sourcetype — with props.conf and transforms.conf.

**Why it matters:** This is the last line of defense before permanent storage: what is stored cannot easily be deleted, and what is dropped does not come back. The exam focuses on REGEX, DEST_KEY, FORMAT, and execution order.

### How it works, step by step

1. props.conf invokes the transform: TRANSFORMS-<name> = <stanza> per sourcetype.
2. transforms.conf defines REGEX to match and DEST_KEY/FORMAT for the result.
3. To drop: DEST_KEY=queue with FORMAT=nullQueue discards the event before indexing.
4. To mask: SEDCMD in props.conf does search-and-replace on _raw before storage.
5. To route: DEST_KEY=_MetaData:Index changes the index, and host and sourcetype work the same way.
6. Always test on a trial sourcetype first — a mistake here is silent and permanent.

## Diagram: props and transforms: mask, drop, route

```mermaid
flowchart LR
    RAW["Raw Event"] --> PROPS["props.conf<br/>SEDCMD · TRANSFORMS-"]
    PROPS --> TRANS["transforms.conf<br/>REGEX to DEST_KEY"]
    TRANS --> MASK["Masked to Index"]
    TRANS --> DROP["nullQueue — dropped"]
    TRANS --> ROUTE["Routed to another index"]
    TRANS --> META["Change host / sourcetype"]
```

## Key points

- props.conf invokes the transform with TRANSFORMS-<name> = <transform stanza>, and the definition itself lives in transforms.conf.
- transforms.conf: REGEX matches, and FORMAT/DEST_KEY decide where the result goes.
- Dropping events: DEST_KEY = queue with FORMAT = nullQueue discards the event before indexing.
- Masking data: SEDCMD in props.conf does search-and-replace on _raw before storage.
- Routing to another index: DEST_KEY = _MetaData:Index, and changing sourcetype or host works the same way.
- These changes are index-time: what is already stored does not get modified, so a mistake here is permanent for the data that came in.

## DEST_KEY in transforms.conf

| DEST_KEY | Result |
| --- | --- |
| queue + FORMAT = nullQueue | Dropping the event before indexing |
| _MetaData:Index | Routing the event to another index |
| _MetaData:Host | Changing the host value |
| _MetaData:Source | Changing the source value |
| _MetaData:Sourcetype | Changing the sourcetype |
| _raw | Replacing the event text itself |

## Details the exam loves

- props.conf invokes: TRANSFORMS-<name> = <stanza> per sourcetype, and the definition (REGEX/DEST_KEY/FORMAT) lives in transforms.conf.
- SEDCMD in props.conf is search-and-replace on _raw before storage — the core masking tool, and the original is never stored.
- All these changes are index-time: what is already stored does not change, and what was dropped into nullQueue does not come back.
- A wrong transform can silently throw away important data — always test on a trial sourcetype first.
- Transform execution order matters when more than one modifies the same event; order follows the invocation order in props.conf.
- Dropping noise before indexing saves license and storage, because the license is measured on what was actually indexed.
- WRITE_META in transforms writes extra index-time fields, but overusing it slows indexing and grows the index.

## Config files

`props.conf` · `transforms.conf`

## Key commands

```bash
splunk btool transforms list --debug
splunk btool props list <sourcetype> --debug
```

## Worked examples

### SEDCMD: masking a card number before storage

```
# props.conf
[payments]
SEDCMD-mask_card = s/\b(\d{4})\d{8}(\d{4})\b/\1********\2/g
```

Search-and-replace happens on _raw before indexing, so the original number is never stored. That is the security goal, but there is no way back.

### Transforms: dropping noise and routing

```
# props.conf
[myapp]
TRANSFORMS-route = drop_debug, route_errors

# transforms.conf
[drop_debug]
REGEX = DEBUG
DEST_KEY = queue
FORMAT = nullQueue

[route_errors]
REGEX = ERROR
DEST_KEY = _MetaData:Index
FORMAT = errors_index
```

props invokes and transforms defines: REGEX matches and DEST_KEY/FORMAT decide the fate. Execution order matters when more than one transform modifies the same event.

### Masking emails before storage: before and after

```
# Before:
user login email=ahmed.sayed@company.local status=ok

# props.conf
[myapp]
SEDCMD-mask_email = s/([\w.]+)@([\w.]+)/***@\2/g

# After (what was actually stored):
user login email=***@company.local status=ok
```

Masking before indexing means the original exists nowhere in Splunk. Always verify with a search after enabling that the pattern matches every format you have.

### Routing by host

```
# props.conf
[syslog]
TRANSFORMS-route = route_web_hosts

# transforms.conf
[route_web_hosts]
SOURCE_KEY = MetaData:Host
REGEX = ^web-
DEST_KEY = _MetaData:Index
FORMAT = web_index

# Result: events from web-01 and web-02 go to web_index,
# and other hosts stay in the default index
```

SOURCE_KEY makes matching run on metadata instead of event text — faster and more precise when the decision is based on the source, not the content.

## Hands-on lab: Lab: masking + dropping + routing

1. Create a trial sourcetype and a file with DEBUG and INFO lines and dummy card numbers.
2. Apply a SEDCMD masking card numbers and a transform dropping DEBUG into nullQueue.
3. Send the file and search: confirm DEBUG vanished, cards are masked, and INFO is present.
4. Add a transform routing ERROR to another index and repeat the experiment.
5. Think about what would have happened if you had tried this directly on a production sourcetype.

**Expected result:** Clean data from the source: sensitivity masked, noise dropped before eating license, and errors routed to their place — all index-time.

## Practice questions

### 1. You want to drop DEBUG events before they are indexed and eat license. The tool?

- A. The delete command in search
- B. A transform with DEST_KEY=queue and FORMAT=nullQueue
- C. srchIndexesAllowed
- D. followTail

<details>
<summary>Answer &amp; explanation</summary>

**B** — nullQueue drops the event in the parsing phase before indexing, so it eats neither license nor storage.

</details>

### 2. When does SEDCMD masking happen?

- A. At search time
- B. Before indexing, on the raw data
- C. When rendering a dashboard
- D. At archiving

<details>
<summary>Answer &amp; explanation</summary>

**B** — Index-time: the original is never stored. That is why testing on a trial sourcetype first is practically mandatory.

</details>

### 3. How do props.conf and transforms.conf work together?

- A. transforms invokes props
- B. props invokes the transform with TRANSFORMS-<name>, and the definition is in transforms.conf
- C. They are alternatives to each other
- D. transforms is for search and props for indexing

<details>
<summary>Answer &amp; explanation</summary>

**B** — props is tied to the sourcetype and invokes; transforms holds REGEX, DEST_KEY, and FORMAT.

</details>

## Exam traps

- ⚠️ Masking with SEDCMD happens before indexing, so the original data is never stored — that is the security goal, but there is no way back.
- ⚠️ A wrong transform can silently throw important data into nullQueue; always test on a trial sourcetype first.
- ⚠️ Transform execution order matters when more than one transform modifies the same event.

## Sources

- [Anonymize data (SEDCMD and transforms)](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/9.0/configure-event-processing/anonymize-data) — Splunk Help (official)

---

[⬅ 16. Parsing Phase and Data](/splunk-enterprise-admin/chapters/16-parsing-phase/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/17-manipulating-raw-data/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/16-parsing-phase/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>16. Parsing Phase and Data</strong></a><span style="flex:1"></span></div>
