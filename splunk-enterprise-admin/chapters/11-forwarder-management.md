---
layout: page
title: "11. Forwarder Management"
permalink: /splunk-enterprise-admin/chapters/11-forwarder-management/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/11-forwarder-management/)

> **Exam weight:** 10%
>
> In the course: Section 11 Deployment Server lab

The third heavy section (10%). Instead of walking to every machine, the Deployment Server distributes apps (configuration bundles) to forwarders by server class, and each client periodically connects to ask: anything new for me?

## Detailed explanation

The Deployment Server manages forwarder configuration centrally: it stores deployment apps (configuration bundles) and distributes them to clients by server class, and each client periodically phones home to ask about updates.

**Why it matters:** 10% of the exam, and the difference between managing 5 machines and 5,000. Many questions cover serverclass.conf, whitelists, restartSplunkd, and DS limits (it does not deploy to cluster members).

### How it works, step by step

1. Create a deployment app in etc/deployment-apps containing the required configuration (inputs/outputs).
2. Define a server class in serverclass.conf: who receives what, via whitelist/blacklist.
3. The client learns the DS from deploymentclient.conf and phones home on 8089 periodically.
4. When an app changes, run reload deploy-server and clients will pull the new version.
5. restartSplunkd decides whether the client restarts itself after an update.
6. Monitor status from the Forwarder Management UI: who is connected and who is behind.

## Diagram: Deployment Server and server classes

```mermaid
flowchart LR
    DS["Deployment Server<br/>etc/deployment-apps"] --> SC["serverclass.conf<br/>whitelist / blacklist"]
    SC -->|apps| F1["Forwarder 1"]
    SC -->|apps| F2["Forwarder 2"]
    SC -->|apps| F3["Forwarder 3"]
    F1 -.->|"phone home :8089"| DS
    F2 -.->|"phone home :8089"| DS
    F3 -.->|"phone home :8089"| DS
```

## Key points

- Deployment apps live in etc/deployment-apps on the Deployment Server, and each app is a configuration bundle (inputs/outputs…).
- serverclass.conf defines who receives what: whitelist/blacklist patterns over hostnames or IPs, and machineTypesFilter.
- The client learns the DS from deploymentclient.conf (targetUri on port 8089) and phones home periodically.
- Important server class options: restartSplunkd (restart after update) and stateOnClient=enabled.
- The Forwarder Management UI shows clients, their status, and last connection.
- The DS does not deploy to Indexer Cluster or Search Head Cluster members; those have the Cluster Manager and Deployer.

## serverclass.conf: the options that get asked

| Option | Meaning |
| --- | --- |
| whitelist / blacklist | Hostname or IP patterns that receive or not |
| machineTypesFilter | Filtering by operating system/architecture |
| restartSplunkd | Restarting the client after an app update |
| stateOnClient | enabled/disabled for the app's state on the client |
| targetRepositoryLocation | Where the app is installed on the client |

## Details the exam loves

- Deployment apps live in etc/deployment-apps on the Deployment Server, and each app is a complete configuration bundle.
- The client learns the DS from deploymentclient.conf (targetUri on 8089) and phones home periodically — every 60 seconds by default.
- After editing an app or server class: splunk reload deploy-server, and clients pull on the next phone-home cycle.
- The whitelist matches the hostname/IP as the client identifies itself to the DS — one wrong pattern leaves machines receiving nothing.
- The Forwarder Management UI shows clients, their status, last phone home, and the apps they hold.
- The DS cannot be a deployment client of itself, and does not deploy to Indexer/SH cluster members.
- Useful commands: splunk list deploy-clients on the DS, and splunk set deploy-poll <ds>:8089 on the client.

## Config files

`serverclass.conf` · `deploymentclient.conf`

## Key commands

```bash
splunk reload deploy-server
splunk list deploy-clients
splunk set deploy-poll <ds>:8089
```

## Worked examples

### serverclass.conf: who receives what

```
[serverClass:linux_servers]
whitelist.0 = web-*
whitelist.1 = app-*
blacklist.0 = web-test

[serverClass:linux_servers:app:monitor_app_logs]
restartSplunkd = true
stateOnClient = enabled
```

The whitelist matches the hostname as the client identifies itself. One wrong pattern = machines receiving nothing.

### Where does the client learn the DS from?

```
# deploymentclient.conf on the forwarder
[deployment-client]

[target-broker:deploymentServer]
targetUri = ds.company.local:8089
```

The client phones home periodically on 8089 asking: any new apps for me? And the DS replies according to the server classes.

### Whitelist patterns: who actually receives?

```
[serverClass:linux_web]
whitelist.0 = web-*
whitelist.1 = 10.0.5.*
blacklist.0 = web-test

# Result:
# web-01        ← receives
# web-test      ← no (blacklist wins)
# app-01        ← no (no match)
# 10.0.5.22     ← receives
```

The blacklist beats the whitelist on conflict, and matching is on the name/IP as the client identifies itself — not as you remember it.

### SPL: last phone home per client

```
index=_internal source=*splunkd.log component=DeploymentClient
| stats latest(_time) as last_poll by host
| eval minutes_ago = round((now() - last_poll) / 60, 1)
| sort - minutes_ago

# A client late by more than a few minutes: network, DS down,
# or deploymentclient.conf pointing at the wrong place
```

The default phone home is every 60 seconds. Any client silent for hours is running stale configuration and nobody noticed.

## Hands-on lab: Lab: deploy a monitor input without touching the machine

1. Enable the Deployment Server on your management machine.
2. Create a deployment app in etc/deployment-apps/monitor_lab containing inputs.conf with a monitor for a trial file.
3. Define a server class in serverclass.conf that includes your UF by name.
4. On the UF define deploymentclient.conf pointing at the DS and restart once.
5. Change the monitor input in the app, run splunk reload deploy-server, and watch the change arrive on its own.

**Expected result:** Configuration arrived and worked on a remote machine without you touching it, and you understood the cycle: app + server class + phone home + reload.

## Practice questions

### 1. You edited a deployment app and the change did not reach the forwarders. What did you probably forget?

- A. Restarting the indexer
- B. splunk reload deploy-server (or waiting for phone home)
- C. Changing the license
- D. Opening port 9997

<details>
<summary>Answer &amp; explanation</summary>

**B** — The DS must reload its configuration, and clients pull on the next phone-home cycle.

</details>

### 2. The Deployment Server cannot deploy apps to whom?

- A. Universal Forwarders
- B. Indexer Cluster and Search Head Cluster members
- C. Heavy Forwarders
- D. Linux machines

<details>
<summary>Answer &amp; explanation</summary>

**B** — Cluster members have their own managers: Cluster Manager and Deployer. The DS serves forwarders and ordinary machines.

</details>

### 3. What does restartSplunkd = true in a server class mean?

- A. The DS restarts itself
- B. The client restarts Splunk after receiving an app update
- C. The indexer restarts daily
- D. Restarting on connection failure

<details>
<summary>Answer &amp; explanation</summary>

**B** — Some settings need a restart to take effect, and this option makes the client do it automatically after the update.

</details>

## Exam traps

- ⚠️ Editing a deployment app without reload deploy-server (or waiting for the phone-home cycle) means the change will not arrive.
- ⚠️ The whitelist matches the hostname/IP as the client identifies itself, so one wrong pattern leaves machines receiving nothing.
- ⚠️ The Deployment Server cannot be a client of itself.

## Sources

- [Setting up deployment server apps for the enterprise environment](https://lantern.splunk.com/@api/deki/pages/5791/pdf/Setting%2bup%2bdeployment%2bserver%2bapps%2bfor%2bthe%2benterprise%2benvironment.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)

---

[⬅ 10. Configuring Forwarders](/splunk-enterprise-admin/chapters/10-configuring-forwarders/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [12. Monitor Inputs ➡](/splunk-enterprise-admin/chapters/12-monitor-inputs/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/11-forwarder-management/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/10-configuring-forwarders/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>10. Configuring Forwarders</strong></a><a href="/splunk-enterprise-admin/chapters/12-monitor-inputs/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>12. Monitor Inputs</strong></a></div>
