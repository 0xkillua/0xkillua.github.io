---
layout: page
title: "11. Forwarder Management"
permalink: /splunk-enterprise-admin/chapters-ar/11-forwarder-management/
mermaid: true
toc: true
---

<style>
article,.content,.post-content{direction:rtl!important;text-align:right!important}
article h1,article h2,article h3,article h4,article p,article li,article blockquote{direction:rtl!important;text-align:right!important}
article ul,article ol{padding-right:1.5rem!important;padding-left:0!important}
.rtl-ar pre,.rtl-ar code,.rtl-ar div.highlight,.rtl-ar .code-header,.rtl-ar .rouge-table,article pre,article code,article div.highlight,article .code-header,article .rouge-table{direction:ltr!important;text-align:left!important}
article table:not(.rouge-table){direction:rtl!important;text-align:right!important}
article table:not(.rouge-table) th,article table:not(.rouge-table) td{text-align:right!important}
main h1,#main-wrapper h1,.dynamic-title{direction:rtl!important;text-align:right!important}
article blockquote{border-left:none!important;border-right:.2rem solid var(--blockquote-border-color,#ccc)!important}
</style>

<div class="rtl-ar" dir="rtl" markdown="1">


## إدارة الـ Forwarders بالـ Deployment Server

[🌐 English version](/splunk-enterprise-admin/chapters/11-forwarder-management/)

> **وزن الموضوع في الامتحان:** 10%
>
> في الكورس: Section 11 Deployment Server lab

تالت سيكشن تقيل (10%). بدل ما تلف على كل جهاز، الـ Deployment Server بيوزع apps (حزم إعدادات) على الـ forwarders حسب server classes، وكل client بيتصل دوريًا يسأل: فيه جديد ليا؟

## الشرح المفصّل

الـ Deployment Server بيدير إعدادات الـ forwarders مركزيًا: بيخزن deployment apps (حزم إعدادات) وبيوزعها على clients حسب server classes، وكل client بيتصل دوريًا (phone home) يسأل عن تحديثات.

**ليه الموضوع ده مهم:** 10% من الامتحان، وهو الفرق بين إدارة 5 أجهزة وإدارة 5000. أسئلة كتير عن serverclass.conf والـ whitelist وrestartSplunkd وحدود الـ DS (مش بيوزع على أعضاء clusters).

### بيشتغل إزاي خطوة بخطوة

1. اعمل deployment app في etc/deployment-apps فيها الإعدادات المطلوبة (inputs/outputs).
2. عرّف server class في serverclass.conf: مين يستلم إيه بـ whitelist/blacklist.
3. الـ client بيعرف الـ DS من deploymentclient.conf وبيعمل phone home على 8089 دوريًا.
4. لما الـ app تتغير، اعمل reload deploy-server والـ clients هتسحب النسخة الجديدة.
5. restartSplunkd بيحدد لو الـ client يعيد تشغيل نفسه بعد التحديث.
6. راقب الحالة من واجهة Forwarder Management: مين متصل ومين متأخر.

## رسمة توضيحية: الـ Deployment Server والـ server classes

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

## نقاط أساسية

- الـ deployment apps عايشة في etc/deployment-apps على الـ Deployment Server، وكل app حزمة إعدادات (inputs/outputs...).
- serverclass.conf بيعرّف مين يستلم إيه: whitelist/blacklist بأنماط أسماء الأجهزة أو IPs، وmachineTypesFilter.
- الـ client بيتعرف على الـ DS من deploymentclient.conf (targetUri على بورت 8089) وبيعمل phone home دوريًا.
- خيارات مهمة في serverclass: restartSplunkd (إعادة تشغيل بعد التحديث) وstateOnClient=enabled.
- واجهة Forwarder Management بتعرض الـ clients وحالتهم وآخر اتصال.
- الـ DS مش بيوزع على أعضاء Indexer Cluster ولا Search Head Cluster؛ دول ليهم Cluster Manager وDeployer.

## serverclass.conf: الخيارات اللي بتتسأل

| الخيار | معناه |
| --- | --- |
| whitelist / blacklist | أنماط أسماء أجهزة أو IPs تستلم أو لا |
| machineTypesFilter | فلترة حسب نظام التشغيل/المعمارية |
| restartSplunkd | إعادة تشغيل الـ client بعد تحديث الـ app |
| stateOnClient | enabled/disabled لحالة الـ app على الـ client |
| targetRepositoryLocation | مكان تثبيت الـ app على الـ client |

## تفاصيل بيحبها الامتحان

- الـ deployment apps عايشة في etc/deployment-apps على الـ Deployment Server، وكل app حزمة إعدادات كاملة.
- الـ client بيعرف الـ DS من deploymentclient.conf (targetUri على 8089) وبيعمل phone home دوريًا — افتراضيًا كل 60 ثانية.
- بعد تعديل app أو server class: splunk reload deploy-server، والـ clients بتسحب في دورة الـ phone home اللي بعدها.
- الـ whitelist بتتطابق مع اسم الجهاز/IP زي ما الـ client بيعرّف نفسه للـ DS — غلطة نمط واحدة تخلي أجهزة متستلمش.
- واجهة Forwarder Management بتعرض الـ clients وحالتهم وآخر phone home والـ apps اللي عندهم.
- الـ DS نفسه مينفعش يكون deployment client لنفسه، ومش بيوزع على أعضاء Indexer/SH clusters.
- أمر مفيد: splunk list deploy-clients على الـ DS، وsplunk set deploy-poll <ds>:8089 على الـ client.

## ملفات الإعدادات

`serverclass.conf` · `deploymentclient.conf`

## أوامر مهمة

```bash
splunk reload deploy-server
splunk list deploy-clients
splunk set deploy-poll <ds>:8089
```

## أمثلة عملية

### serverclass.conf: مين يستلم إيه

```
[serverClass:linux_servers]
whitelist.0 = web-*
whitelist.1 = app-*
blacklist.0 = web-test

[serverClass:linux_servers:app:monitor_app_logs]
restartSplunkd = true
stateOnClient = enabled
```

الـ whitelist بتتطابق مع اسم الجهاز زي ما الـ client بيعرّف نفسه. غلطة نمط واحدة = أجهزة مش بتستلم حاجة.

### الـ client بيعرف الـ DS منين؟

```
# deploymentclient.conf على الـ forwarder
[deployment-client]

[target-broker:deploymentServer]
targetUri = ds.company.local:8089
```

الـ client بيعمل phone home دوريًا على 8089 يسأل: فيه apps جديدة ليا؟ والـ DS بيرد حسب الـ server classes.

### أنماط whitelist: مين يستلم فعلًا؟

```
[serverClass:linux_web]
whitelist.0 = web-*
whitelist.1 = 10.0.5.*
blacklist.0 = web-test

# النتيجة:
# web-01        ← يستلم
# web-test      ← لا (blacklist بيكسب)
# app-01        ← لا (مش مطابق)
# 10.0.5.22     ← يستلم
```

الـ blacklist بيكسب الـ whitelist عند التعارض، والمطابقة على الاسم/IP زي ما الـ client بيعرّف نفسه — مش زي ما انت فاكره.

### SPL: آخر phone home لكل client

```
index=_internal source=*splunkd.log component=DeploymentClient
| stats latest(_time) as last_poll by host
| eval minutes_ago = round((now() - last_poll) / 60, 1)
| sort - minutes_ago

# client متأخر أكتر من دقائق: شبكة، DS واقع،
# أو deploymentclient.conf بيشاور على مكان غلط
```

الـ phone home الافتراضي كل 60 ثانية. أي client ساكت من ساعات معناه إنه شغال بإعدادات قديمة ومحدش واخد باله.

## لاب عملي: لاب: وزّع monitor input من غير ما تلمس الجهاز

1. فعّل Deployment Server على جهاز الإدارة عندك.
2. اعمل deployment app في etc/deployment-apps/monitor_lab فيها inputs.conf بـ monitor لملف تجريبي.
3. عرّف server class في serverclass.conf بتشمل الـ UF بتاعك بالاسم.
4. على الـ UF عرّف deploymentclient.conf يشاور على الـ DS واعمل restart مرة واحدة.
5. غيّر الـ monitor input في الـ app، اعمل splunk reload deploy-server، وراقب التغيير يوصل لوحده.

**النتيجة المتوقعة:** إعداد وصل واشتغل على جهاز بعيد من غير ما تلمسه، وفهمت دورة: app + server class + phone home + reload.

## أسئلة للتدريب

### 1. عدّلت deployment app والتغيير موصلش للـ forwarders. نسيت إيه غالبًا؟

- A. restart للـ indexer
- B. splunk reload deploy-server (أو انتظار phone home)
- C. تغيير الترخيص
- D. فتح بورت 9997

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ DS لازم يعيد تحميل إعداداته، والـ clients بتسحب في دورة الـ phone home اللي بعدها.

</details>

### 2. الـ Deployment Server مينفعش يوزع apps على مين؟

- A. Universal Forwarders
- B. أعضاء Indexer Cluster وSearch Head Cluster
- C. Heavy Forwarders
- D. أجهزة لينكس

<details>
<summary>الإجابة والشرح</summary>

**B** — أعضاء الـ clusters ليهم مديرينهم: Cluster Manager وDeployer. الـ DS للـ forwarders والأجهزة العادية.

</details>

### 3. restartSplunkd = true في الـ server class معناها إيه؟

- A. الـ DS بيعيد تشغيل نفسه
- B. الـ client بيعيد تشغيل Splunk بعد استلام تحديث الـ app
- C. الـ indexer بيعيد التشغيل يوميًا
- D. إعادة تشغيل عند فشل الاتصال

<details>
<summary>الإجابة والشرح</summary>

**B** — بعض الإعدادات محتاجة restart عشان تشتغل، والخيار ده بيخلي الـ client يعملها تلقائيًا بعد التحديث.

</details>

## فخاخ الامتحان

- ⚠️ تعديل deployment app من غير reload deploy-server (أو انتظار دورة الـ phone home) يعني التغيير مش هيوصل.
- ⚠️ الـ whitelist بتتطابق مع اسم الجهاز/IP زي ما الـ client بيعرّف نفسه، فغلطة نمط واحدة تخلي أجهزة متستلمش حاجة.
- ⚠️ الـ Deployment Server نفسه مينفعش يكون client لنفسه.

## المصادر

- [Setting up deployment server apps for the enterprise environment](https://lantern.splunk.com/@api/deki/pages/5791/pdf/Setting%2bup%2bdeployment%2bserver%2bapps%2bfor%2bthe%2benterprise%2benvironment.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)

---

[⬅ 10. Configuring Forwarders](/splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [12. Monitor Inputs ➡](/splunk-enterprise-admin/chapters-ar/12-monitor-inputs/) · [🌐 English version](/splunk-enterprise-admin/chapters/11-forwarder-management/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/12-monitor-inputs/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>12. Monitor Inputs</strong></a><a href="/splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>10. Configuring Forwarders</strong></a></div>
