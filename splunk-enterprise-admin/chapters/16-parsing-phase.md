---
layout: page
title: "16. Parsing Phase and Data"
permalink: /splunk-enterprise-admin/chapters/16-parsing-phase/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/16-parsing-phase/)

> **Exam weight:** 5%
>
> In the course: Section 14 Data Onboarding + extra reading for the details

This is where raw data becomes events: where an event starts and ends (line breaking), what its time is (timestamp extraction), and in which time zone. Most data-quality problems are born in this phase and fixed in props.conf.

## Detailed explanation

This is where raw data becomes events: where an event starts and ends (line breaking), what its time is (timestamp extraction), and in which time zone. All of this lives in props.conf on the indexer or Heavy Forwarder.

**Why it matters:** Most data-quality problems are born here: events stuck together, or a wrong timestamp hiding data from search. The course covers it only partially, so this is an important extra-reading topic.

### How it works, step by step

1. By default Splunk tries to merge multi-line events (SHOULD_LINEMERGE) based on timestamp patterns.
2. Set LINE_BREAKER or BREAK_ONLY_BEFORE to define event boundaries precisely.
3. Define time extraction with TIME_PREFIX, TIME_FORMAT, and MAX_TIMESTAMP_LOOKAHEAD.
4. Set TZ if the data source is in a different time zone than the indexer.
5. Try all of this in Data Preview before committing, then move it into props.conf.
6. Remember TRUNCATE: events longer than the limit get cut off.

## Diagram: From raw lines to events

```mermaid
flowchart LR
    RAW["Multiple raw lines<br/>ERROR + stack trace"] --> PROPS["props.conf<br/>LINE_BREAKER · TIME_FORMAT · TZ"]
    PROPS --> E1["Event 1 — ERROR<br/>_time extracted"]
    PROPS --> E2["Event 2 — INFO"]
    PROPS --> E3["Event 3 — WARN"]
    E1 --> IDX["Index"]
    E2 --> IDX
    E3 --> IDX
```

## Key points

- By default Splunk tries to merge multi-line data into one event (SHOULD_LINEMERGE) based on timestamp patterns.
- LINE_BREAKER defines the event separator with a regex, and BREAK_ONLY_BEFORE starts a new event at a given pattern.
- Time extraction: TIME_PREFIX, TIME_FORMAT, and MAX_TIMESTAMP_LOOKAHEAD define where the time is and in what format.
- TZ in props.conf sets the time zone if the source is in a different zone.
- If no timestamp can be extracted, Splunk uses receive/file-modification time, which scrambles analysis.
- Data Preview in the add-data UI lets you try parsing settings before committing to them.
- TRUNCATE sets the maximum event length; longer events are cut off.

## props.conf parsing settings

| Setting | Its job | Default/note |
| --- | --- | --- |
| SHOULD_LINEMERGE | Merging multi-line data into one event | true by default |
| LINE_BREAKER | Event separator regex | Line breaks by default |
| BREAK_ONLY_BEFORE | Start a new event at a given pattern | With SHOULD_LINEMERGE |
| TIME_PREFIX | Regex before the timestamp | Narrows where time is searched for |
| TIME_FORMAT | Time format in strptime | Such as %Y-%m-%d %H:%M:%S |
| MAX_TIMESTAMP_LOOKAHEAD | Max characters searched for the time | 128 by default |
| TZ | The source's time zone | Such as Africa/Cairo |
| TRUNCATE | Maximum event length in bytes | 10000 by default |
| CHARSET | Data encoding | Usually UTF-8 |

## Details the exam loves

- Parsing settings live in props.conf on the indexer or Heavy Forwarder — having them only on the UF has no effect at all.
- If no timestamp can be extracted, Splunk uses receive or file-modification time, which scrambles any time-based analysis.
- SHOULD_LINEMERGE = true with one-line-per-event data can glue separate events into one giant event — disable it when every line is an event.
- One TZ mistake makes events appear in the future or the past and vanish from the default last-24-hours search.
- The default TRUNCATE is 10000 bytes: longer events are silently cut from the end — important with stack traces and large JSON.
- Data Preview in Add Data lets you try breaking and time extraction before committing — always use it with a new source.
- Order of operations: line breaking first, then time extraction, then transforms.

## Config files

`props.conf`

## Key commands

```bash
splunk btool props list <sourcetype> --debug
| metasearch index=main | head 5
```

## Worked examples

### props.conf: multi-line events and a clear timestamp

```
[myapp]
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)(?=\d{4}-\d{2}-\d{2} \d{2}:)
TIME_PREFIX = ^
TIME_FORMAT = %Y-%m-%d %H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 25
TZ = Africa/Cairo
```

LINE_BREAKER cuts before each new timestamp, TIME_FORMAT states the time format, and TZ sets the time zone if the source is elsewhere.

### Symptoms of wrong parsing

```
Events stuck in one giant event   → SHOULD_LINEMERGE / LINE_BREAKER
Events in the future or the past   → TZ or TIME_FORMAT
Event time = arrival time          → no timestamp was extracted
Events cut off at the end          → TRUNCATE
```

A quick diagnosis table: the symptom points at the setting. Try the fix in Data Preview before committing.

### props.conf for one-line-per-event JSON data

```
[myjson]
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)
INDEXED_EXTRACTIONS = json
KV_MODE = none
TIME_PREFIX = "timestamp":\s*"
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%3N%z
TRUNCATE = 50000
```

Four decisions in one place: event boundaries, index-time field extraction, time source and format, and the event-length ceiling. This is the shape of a typical modern source configuration.

### Epoch time in logs

```
# Raw line:
1712345678 user=ahmed action=login status=ok

# props.conf
[myapp]
TIME_PREFIX = ^
TIME_FORMAT = %s
MAX_TIMESTAMP_LOOKAHEAD = 10

# Result: _time = 2024-04-05 19:34:38 (in your display time zone)
```

%s means epoch seconds. If you forget TIME_FORMAT, Splunk guesses and may produce a wrong time silently — always state the format explicitly.

## Hands-on lab: Lab: tune parsing for a stack-trace file

1. Create a trial log file with multi-line events (an ERROR followed by a stack trace, then an INFO).
2. Upload it from Add Data, use Data Preview, and see how Splunk broke it by default.
3. Tune LINE_BREAKER and TIME_FORMAT in the preview UI until every event is sound with its correct time.
4. Move the final settings into props.conf on the indexer under a dedicated sourcetype.
5. Send the file again, search, and verify the event count and their times.

**Expected result:** Events with sound boundaries and times, and an understanding that parsing settings belong on the indexer/HF and are tried before committing.

## Practice questions

### 1. Separate events are sticking together into one giant event. The first suspect?

- A. TRUNCATE
- B. SHOULD_LINEMERGE or LINE_BREAKER
- C. The license
- D. maxKBps

<details>
<summary>Answer &amp; explanation</summary>

**B** — Line merging is the job of SHOULD_LINEMERGE and LINE_BREAKER. One-line-per-event data usually needs SHOULD_LINEMERGE=false.

</details>

### 2. Events appear two hours later than reality. The responsible setting?

- A. TZ in props.conf
- B. whitelist
- C. autoLB
- D. srchIndexesAllowed

<details>
<summary>Answer &amp; explanation</summary>

**A** — A time-zone mistake makes events appear in the past or future and vanish from your default search. TZ fixes it at the source.

</details>

### 3. The best place to try parsing settings before committing to them?

- A. Directly on production data
- B. Data Preview while adding data
- C. On the Search Head
- D. In outputs.conf

<details>
<summary>Answer &amp; explanation</summary>

**B** — Data Preview shows you the breaking and time results instantly, before anything is actually indexed.

</details>

## Exam traps

- ⚠️ Parsing settings must be on the indexer or HF; having them only on the UF does nothing.
- ⚠️ SHOULD_LINEMERGE=true with one-line-per-event data can glue separate events into one giant event.
- ⚠️ One time-zone mistake makes events appear in the future or the past and vanish from your default search.

## Sources

- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 15. Fine Tuning Inputs](/splunk-enterprise-admin/chapters/15-fine-tuning-inputs/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [17. Manipulating Raw Data ➡](/splunk-enterprise-admin/chapters/17-manipulating-raw-data/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/16-parsing-phase/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/15-fine-tuning-inputs/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>15. Fine Tuning Inputs</strong></a><a href="/splunk-enterprise-admin/chapters/17-manipulating-raw-data/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>17. Manipulating Raw Data</strong></a></div>
