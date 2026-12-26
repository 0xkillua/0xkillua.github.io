---
layout: page
title: "3. Splunk Configuration Files"
permalink: /splunk-enterprise-admin/chapters/03-configuration-files/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/03-configuration-files/)

> **Exam weight:** 5%
>
> In the course: Section 5 Configuration Files precedence and Directory Structure

All of Splunk is .conf files: stanzas in square brackets with attributes under them. The key skill here is knowing which copy of a setting is actually in effect when the same setting exists in more than one place — that is the job of precedence and btool.

## Detailed explanation

Every behavior in Splunk is controlled by .conf files made of stanzas and attributes. The same setting can exist in more than one place, and the precedence rules decide which copy wins; btool shows you the effective result and where it came from.

**Why it matters:** Most “I changed it and nothing happened” problems are caused by another copy of the setting winning. Knowing how to read the layering and use btool solves in minutes what others guess at for hours.

### How it works, step by step

1. Splunk reads configuration from layers: system/default, then app default, then app local, then system/local.
2. The strongest layer wins: etc/system/local is the highest, and you should never edit default.
3. Between apps, alphabetical app-name order settles conflicts in the app context.
4. Run splunk btool <conf> list --debug to see the effective value and the file it came from.
5. Some changes need a restart and some are picked up with debug/refresh — know the difference for each file.

## Diagram: Configuration layers and precedence

```mermaid
flowchart TD
    A["etc/system/local<br/>strongest — beats everything"] --> B["etc/apps/&lt;app&gt;/local<br/>your changes in the app"]
    B --> C["etc/apps/&lt;app&gt;/default<br/>shipped with the app — do not edit"]
    C --> D["etc/system/default<br/>Splunk defaults — weakest"]
    A -.-> BTOOL["splunk btool &lt;conf&gt; list --debug<br/>effective value and its source"]
```

## Key points

- Never edit default files; your changes always go in local so they survive upgrades.
- Precedence from strongest to weakest: etc/system/local, then etc/apps/<app>/local, then etc/apps/<app>/default, and finally etc/system/default.
- Between apps, alphabetical app-name order decides (the alphabetically first app wins in the app context).
- Every .conf file has a spec file explaining each attribute: the file name + .spec in etc/system/README.
- Some changes need a restart, and some are picked up with debug/refresh or a reload from the UI.
- btool shows you the effective value and its exact source, and it is the first tool in any configuration troubleshooting.

## The most important configuration files

| File | Responsible for |
| --- | --- |
| inputs.conf | Inputs: monitor, network, scripted, HEC |
| outputs.conf | Where and how the forwarder sends |
| props.conf | Parsing per sourcetype: breaking, time, SEDCMD |
| transforms.conf | Transform definitions: REGEX, DEST_KEY, FORMAT |
| indexes.conf | Index definitions and retention |
| server.conf | General settings: clustering, license, queues, SSL |
| authorize.conf | Roles, permissions, and limits |
| authentication.conf | Identity source: LDAP/SAML/RADIUS |
| distsearch.conf | Search peers and groups |
| serverclass.conf | Who receives which deployment app |
| deploymentclient.conf | Where the client finds the Deployment Server |
| limits.conf | Performance limits such as maxKBps |
| web.conf | The web interface and its port |

## Details the exam loves

- Precedence in the system context (from strongest): etc/system/local ← etc/apps/<app>/local ← etc/apps/<app>/default ← etc/system/default.
- In the user/app context, etc/users/<user>/<app>/local is strongest for user-owned knowledge object settings.
- Between apps in the same layer, alphabetical app-name order decides: the alphabetically first wins.
- Never edit default: upgrades replace it. Your changes always go in local.
- Every .conf file has a spec file in etc/system/README/<name>.conf.spec explaining each attribute and its defaults — your first reference.
- btool reads configuration from disk as Splunk would see it: splunk btool <conf> list --debug, and splunk btool check validates syntax.
- Not every change needs a restart: some settings are picked up with debug/refresh (https://localhost:8089/debug/refresh) and some need a full restart — know the difference per file.
- The [default] stanza in many files sets values that apply to all following stanzas unless overridden.

## Config files

`props.conf` · `inputs.conf` · `outputs.conf` · `server.conf` · `authorize.conf`

## Key commands

```bash
splunk btool props list --debug
splunk btool inputs list monitor --debug
splunk btool check
splunk show config props
```

## Worked examples

### The shape of any .conf file

```
# inputs.conf
[monitor:///var/log/app.log]
index = main
sourcetype = app_log
disabled = false
```

A stanza in square brackets, with attributes under it in key = value form. Every file has a spec explaining each attribute in etc/system/README/<file>.conf.spec.

### btool: where did the effective value come from?

```
splunk btool props list app_log --debug
splunk btool inputs list monitor --debug
splunk btool check
```

--debug is the magic word: it shows you the file that won for each setting. Without it you only see the value.

### Precedence order (strongest on top)

```
etc/system/local          ← beats everything
etc/apps/<app>/local      ← your changes in the app
etc/apps/<app>/default    ← shipped with the app
etc/system/default        ← Splunk defaults
```

Between apps, the alphabetically first wins in the app context. And never edit any default.

### What btool --debug output actually looks like

```
$ splunk btool props list app_log --debug
/opt/splunk/etc/system/local/props.conf    TZ = UTC
/opt/splunk/etc/apps/lab_app/local/props.conf  SHOULD_LINEMERGE = false
/opt/splunk/etc/system/default/props.conf  TRUNCATE = 10000
```

Each line tells you the effective value and the file it won from. If TZ comes from system/local while you edited it in the app, you immediately know why your change is not working.

### The [default] stanza: values that apply to everything

```
# inputs.conf
[default]
host = web-server-01
index = web

[monitor:///var/log/nginx/access.log]
sourcetype = nginx:access

[monitor:///var/log/nginx/error.log]
sourcetype = nginx:error
index = web_errors
```

The second stanza inherited host and index from default, and the third inherited host only and overrode index. This reduces repetition and copy mistakes.

## Hands-on lab: Lab: prove precedence yourself

1. Create a trial app from the web UI (Apps > Create app) named lab_app.
2. In etc/apps/lab_app/local/props.conf put a stanza for a trial sourcetype with TZ = Africa/Cairo.
3. In etc/system/local/props.conf put the same stanza with TZ = UTC.
4. Run splunk btool props list <sourcetype> --debug and see which value won and from which file.
5. Remove the system/local setting, repeat btool, and confirm the app value is now effective.

**Expected result:** You see with your own eyes that system/local beats the app, and that btool --debug tells you the exact source — a core troubleshooting skill on the exam and at work.

## Practice questions

### 1. The same setting exists in system/local and in app/local with different values. Which wins?

- A. app/local
- B. system/local
- C. The most recently edited
- D. Splunk merges them

<details>
<summary>Answer &amp; explanation</summary>

**B** — etc/system/local is the strongest layer and beats any app. That is why an app setting that “is not working” is first looked for in system/local.

</details>

### 2. You edited a file in etc/apps/myapp/default and after an app update your change disappeared. Why?

- A. Because default is deleted on every restart
- B. Because the update replaces default, and changes belong in local
- C. Because the app needs admin permissions
- D. Because the file was locked

<details>
<summary>Answer &amp; explanation</summary>

**B** — The golden rule: never edit default. Your changes always go in local so they survive updates.

</details>

### 3. You want to know a setting's effective value and the source it came from. What do you use?

- A. splunk list index
- B. splunk btool <conf> list --debug
- C. splunk status
- D. A search in _internal

<details>
<summary>Answer &amp; explanation</summary>

**B** — btool --debug shows every attribute and the file it won from, and it is the first tool for any configuration problem.

</details>

## Exam traps

- ⚠️ etc/system/local beats any app, so if an app setting is not working, look for it in system/local first.
- ⚠️ btool without --debug shows only the value; with --debug it shows the file it came from, which is the part that matters.

## Sources

- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 2. License Management](/splunk-enterprise-admin/chapters/02-license-management/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [4. Splunk Indexes ➡](/splunk-enterprise-admin/chapters/04-indexes/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/03-configuration-files/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/02-license-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>2. License Management</strong></a><a href="/splunk-enterprise-admin/chapters/04-indexes/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>4. Splunk Indexes</strong></a></div>
