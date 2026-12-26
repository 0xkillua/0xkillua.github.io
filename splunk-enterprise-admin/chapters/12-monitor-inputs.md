---
layout: page
title: "12. Monitor Inputs"
permalink: /splunk-enterprise-admin/chapters/12-monitor-inputs/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/12-monitor-inputs/)

> **Exam weight:** 5%
>
> In the course: Section 12 data inputs

The monitor input is the most common way to collect logs: Splunk watches a file or directory and reads only what is new. Controlling what is read and what is ignored happens through inputs.conf options and the fishbucket.

## Detailed explanation

A monitor input watches a file or directory and reads only what is new, with control over what gets in (whitelist/blacklist) and what is ignored (ignoreOlderThan), while the fishbucket remembers how far it got in each file.

**Why it matters:** The most common input in real life and on the exam. Re-indexing the same data or losing lines after log rotation are both solved by understanding CRC, the fishbucket, and followTail.

### How it works, step by step

1. Define [monitor:///path] in inputs.conf with index, sourcetype, and host.
2. Set whitelist/blacklist as regexes over file names.
3. Decide followTail: start from the end of the file or read the whole history.
4. Splunk computes a CRC for each file and stores the read position in _fishbucket.
5. With log rotation, the fingerprint helps tell the new file from the old one so it does not re-read.
6. For remote machines, deploy the monitor as a deployment app from the DS.

## Diagram: File monitoring and the fishbucket

```mermaid
flowchart LR
    DIR["/var/log/myapp/<br/>app.log · debug.log"] --> MON["monitor input<br/>whitelist / blacklist"]
    MON --> FISH["_fishbucket<br/>CRC + read position"]
    FISH -->|"new data only"| FWD["Forwarder"]
    FWD --> IDX["Indexer"]
    ROT["log rotation<br/>new fingerprint = new file"] -.-> FISH
```

## Key points

- Definition: [monitor:///path] in inputs.conf with index, sourcetype, and host.
- whitelist/blacklist: regexes over file names to decide what gets in and what is ignored.
- followTail=true: start from the end of the file and watch only new data, instead of reading the whole file from the beginning.
- ignoreOlderThan: ignore files older than a given duration so you do not drown in historical data.
- The fishbucket stores CRC and read position, so a restart does not re-index old data.
- crcSalt and initCrcLength control the file fingerprint when similar files get mixed up.
- Remote monitors are deployed to forwarders as a deployment app from the DS.

## Monitor options that get asked

| Option | Meaning |
| --- | --- |
| whitelist / blacklist | Regex over file names: what gets in and what is ignored |
| followTail | Start from the end of the file and watch only new data |
| ignoreOlderThan | Ignore files older than a duration (such as 7d) |
| crcSalt | A salt that changes the file fingerprint to distinguish similar files |
| initCrcLength | Size of the portion CRC is computed from (256 bytes by default) |
| recursive | Watching subdirectories (on by default) |
| host / source / sourcetype / index | The metadata for every event |

## Details the exam loves

- Definition: [monitor:///path] in inputs.conf — three slashes after the colon on Linux.
- The fishbucket stores CRC and read position for each file, so a restart does not re-index old data.
- Monitoring is recursive by default: one directory can pick up files from all subdirectories if unfiltered.
- Log rotation: if the new file's fingerprint differs from expectations, Splunk may re-read it or skip lines — crcSalt solves similarity cases.
- Compressed files (.gz) are usually read and decompressed automatically by monitor.
- For remote machines, the monitor is deployed as a deployment app from the Deployment Server instead of editing every machine.
- Diagnosing monitoring problems from _internal: sources such as FileClassifierManager and taillog.

## Config files

`inputs.conf [monitor://...]`

## Key commands

```bash
splunk add monitor /var/log -index main
splunk list monitor
index=_internal source=*taillog* OR source=*FileClassifierManager*
```

## Worked examples

### Monitor on a directory with filtering

```
[monitor:///var/log/myapp]
index = app_logs
sourcetype = myapp
whitelist = \.log$
blacklist = debug\.log$
ignoreOlderThan = 7d
followTail = 0
```

whitelist/blacklist are regexes over file names. ignoreOlderThan protects you from drowning in historical data, and followTail starts from the end of the file.

### Why is data not duplicated after a restart?

```
_fishbucket  ←  stores for each file:
               CRC (fingerprint of the file's first part)
               how far the read position got
```

If similar files get mixed up, crcSalt and initCrcLength tune the fingerprint. And bad log rotation can re-read a file.

### Monitor vs Batch

```
# monitor: watches the file and reads new data continuously
[monitor:///var/log/app.log]
index = main

# batch: reads the file once, then disposes of it
[batch:///var/spool/import]
index = main
move_policy = sinkhole

# sinkhole = delete the file after reading
```

Batch is for files dropped into a directory once (periodic reports, for example), and monitor is for live logs. Confusing them means either duplication or loss.

### Settings by file name (source stanza)

```
# props.conf
[source::/var/log/myapp/.../debug.log]
TRANSFORMS-drop = drop_debug

[source::/var/log/myapp/.../audit.log]
TZ = UTC

# ... means any subdirectories in between
```

A source-based stanza lets you treat different files from the same monitor differently without splitting the inputs.

## Hands-on lab: Lab: monitor and rotation

1. Create a trial directory with two files, app.log and debug.log, and write lines in both.
2. Define a monitor on the directory with a whitelist taking only app.log, and confirm debug does not arrive.
3. Add new lines to app.log and watch them arrive in search in real time.
4. Rotate the file: rename app.log to app.log.1 and create a new app.log with different lines, and see what gets indexed.
5. Restart the forwarder and confirm old data is not repeated.

**Expected result:** You understand the fishbucket and CRC in practice: only new data arrives, old data is not repeated, and name filtering works.

## Practice questions

### 1. What does followTail = true mean?

- A. Following the file after it is deleted
- B. Starting from the end of the file and watching only new data
- C. Reading the file from the beginning every time
- D. Ignoring old files

<details>
<summary>Answer &amp; explanation</summary>

**B** — followTail skips the history and watches what comes next. The opposite is reading the whole file from the beginning.

</details>

### 2. A monitor on a directory picked up files from unintended subdirectories. Why?

- A. Because monitor is recursive by default
- B. Because the whitelist is wrong
- C. Because the fishbucket is full
- D. Because the sourcetype is generic

<details>
<summary>Answer &amp; explanation</summary>

**A** — Monitoring descends into subdirectories by default, so whitelist/blacklist filtering is essential.

</details>

### 3. After log rotation the data was indexed from the beginning. The first suspect?

- A. The license
- B. The file CRC fingerprint changed, so it was treated as a new file
- C. The receiving port
- D. The time zone

<details>
<summary>Answer &amp; explanation</summary>

**B** — Changing the name/content can change the fingerprint. crcSalt solves many of these cases.

</details>

## Exam traps

- ⚠️ Renaming or rotating a file (log rotation) can make Splunk re-read it if the fingerprint changes; crcSalt solves many cases.
- ⚠️ Monitoring a directory reads recursively by default, so it can pick up unintended files from subdirectories.

## Sources

- [GDI — Getting data in](https://lantern.splunk.com/@api/deki/pages/5818/pdf/GDI%2b-%2bGetting%2bdata%2bin.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)

---

[⬅ 11. Forwarder Management](/splunk-enterprise-admin/chapters/11-forwarder-management/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [13. Network and Scripted Inputs ➡](/splunk-enterprise-admin/chapters/13-network-scripted-inputs/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/12-monitor-inputs/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/11-forwarder-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>11. Forwarder Management</strong></a><a href="/splunk-enterprise-admin/chapters/13-network-scripted-inputs/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>13. Network and Scripted Inputs</strong></a></div>
