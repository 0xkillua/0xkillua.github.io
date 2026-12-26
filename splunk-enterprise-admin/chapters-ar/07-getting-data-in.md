---
layout: page
title: "7. Getting Data In"
permalink: /splunk-enterprise-admin/chapters-ar/07-getting-data-in/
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


## إدخال البيانات وأنواع الـ Forwarders

[🌐 English version](/splunk-enterprise-admin/chapters/07-getting-data-in/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 9 data collection methodology

أي input في Splunk ليه نفس الأساسيات: مصدر، وhost وsource وsourcetype وindex. والـ forwarders هي الطريقة الأساسية لنقل البيانات من أجهزة تانية للـ indexer.

## الشرح المفصّل

إدخال البيانات هو تعريف inputs: كل input بيحدد المصدر وبيعين host وsource وsourcetype وindex لكل حدث. الـ forwarders هي وسيلة النقل الأساسية من الأجهزة البعيدة للـ indexer.

**ليه الموضوع ده مهم:** جودة أي بحث أو داشبورد بتبدأ من هنا: sourcetype غلط أو host غلط يعني بيانات موجودة بس مش بتتلاقى. وده مدخل لحوالي 55% من الامتحان (inputs وforwarders وparsing).

### بيشتغل إزاي خطوة بخطوة

1. حدد نوع الـ input: monitor لملف، network لشبكة، scripted لسكربت، HEC لتطبيق.
2. عيّن الـ metadata: host منين، source إيه بالظبط، sourcetype نوع البيانات، index هيتخزن فين.
3. على الـ forwarder: inputs.conf للمدخلات وoutputs.conf للوجهة.
4. على الـ indexer: افتح receiving port 9997 عشان يستقبل.
5. اتأكد ببحث بسيط إن الأحداث وصلت بالـ metadata الصح قبل ما تبني عليها.

## رسمة توضيحية: مراحل البيانات وملفات كل مرحلة

```mermaid
flowchart LR
    IN["INPUT<br/>host · source · sourcetype<br/>inputs.conf"] --> PARSE["PARSING<br/>تقطيع · وقت · transforms<br/>props.conf"]
    PARSE --> INDEX["INDEXING<br/>buckets · tsidx<br/>indexes.conf"]
    INDEX --> SEARCH["SEARCH<br/>SPL · dashboards<br/>authorize.conf"]
    NOTE["Universal Forwarder = INPUT بس، من غير parsing"] -.-> IN
```

## نقاط أساسية

- كل حدث ليه metadata: host (منين)، source (المصدر بالظبط)، sourcetype (نوع/شكل البيانات)، index (هيتخزن فين).
- Universal Forwarder: خفيف، بيجمع ويبعت بس، من غير parsing ولا فهرسة ولا واجهة ويب.
- Heavy Forwarder: نسخة Splunk كاملة بتعمل parsing وrouting وfiltering قبل الإرسال.
- الـ indexer لازم يفتح receiving port (9997 افتراضيًا) عشان يستقبل من الـ forwarders.
- الـ forwarder بيعرّف وجهته في outputs.conf، ومدخلاته في inputs.conf.
- إضافة input من الـ CLI بتكتب في inputs.conf بتاع الـ app المحددة.

## Universal مقابل Heavy Forwarder

|  | Universal | Heavy |
| --- | --- | --- |
| Parsing | لا | أيوه |
| Routing/filtering قبل الإرسال | لا | أيوه |
| فهرسة محلية | لا | ممكن |
| واجهة ويب | لا | أيوه |
| الحجم والأثر على الجهاز | خفيف جدًا | نسخة Splunk كاملة |
| ترخيص | Forwarder license | بيتحسب من حجم الفهرسة لو فهرس |

## تفاصيل بيحبها الامتحان

- كل حدث ليه أربعة metadata: host وsource وsourcetype وindex — وبحثك كله بعد كده مبني عليهم.
- الافتراضيات: index = main لو مش محدد، وhost = اسم الجهاز اللي عليه الـ input، والـ sourcetype ممكن يتعرف تلقائيًا أو تحدده انت (الأفضل تحدده).
- الـ indexer لازم يفتح receiving port (9997 افتراضيًا) بـ splunk enable listen 9997 أو من الواجهة، وإلا البيانات مش هتوصل مهما كان الـ forwarder سليم.
- على الـ forwarder: inputs.conf بيقول يجمع إيه، وoutputs.conf بيقول يبعت فين.
- أنواع الـ inputs: monitor لملفات، network (TCP/UDP)، scripted لسكربتات، HEC لتطبيقات، وWindows inputs (WinEventLog/WMI/Perfmon).
- البيانات بين الـ forwarder والـ indexer مضغوطة افتراضيًا وممكن تتشفر بـ SSL من outputs.conf وinputs.conf.
- الـ Add Data wizard في الواجهة بيكتب نفس إعدادات inputs.conf/props.conf — الواجهة مش سحر، هي محرر ملفات.

## ملفات الإعدادات

`inputs.conf` · `outputs.conf`

## أوامر مهمة

```bash
splunk enable listen 9997
splunk add forward-server <indexer>:9997
splunk add monitor /var/log/app.log -index main -sourcetype app_log
splunk list forward-server
```

## أمثلة عملية

### الـ metadata الأربعة لكل حدث

```
host       = web-server-01     (الجهاز اللي جه منه)
source     = /var/log/nginx/access.log
sourcetype = nginx:access      (شكل/نوع البيانات)
index      = web               (هيتخزن فين)
```

بحثك بعد كده بيعتمد على الأربعة دول. sourcetype غلط أو host غلط = بيانات موجودة بس مش بتتلاقى.

### توصيلة forwarder كاملة في 3 أوامر

```
# على الـ indexer:
splunk enable listen 9997

# على الـ forwarder:
splunk add forward-server indexer1:9997
splunk add monitor /var/log/app.log -index main -sourcetype app_log
```

الأوامر دي بتكتب في inputs.conf وoutputs.conf. نسيان فتح 9997 على الـ indexer أشهر سبب إن البيانات مش واصلة.

### نفس الـ input: واجهة مقابل ملف

```
# اللي Add Data wizard بيكتبه فعليًا في inputs.conf:
[monitor:///var/log/myapp/app.log]
disabled = false
host = app-server-03
index = app_logs
sourcetype = myapp:log

# النتيجة في البحث:
# host=app-server-03  source=/var/log/myapp/app.log
# sourcetype=myapp:log  index=app_logs
```

الواجهة محرر ملفات متنكر. لو فهمت الملف، تقدر تنشر نفس الإعداد على 500 جهاز بالـ Deployment Server بدل ما تلف على الواجهات.

### SPL: الـ forwarder بيبعت فعلًا؟

```
index=_internal source=*metrics.log group=tcpout_connections
| stats latest(_time) as last_seen by destIp, destPort
| eval last_seen = strftime(last_seen, "%Y-%m-%d %H:%M:%S")

# لو مفيش نتائج: الـ forwarder مش متصل بأي indexer
# لو destPort مش 9997: الوجهة متعرفة غلط في outputs.conf
```

بحث واحد بيفرق بين ثلاث مشاكل: مفيش اتصال، اتصال لوجهة غلط، أو اتصال سليم والمشكلة في الـ input نفسه.

## لاب عملي: لاب: أول بيانات من جهاز تاني

1. على الـ indexer فعّل الاستقبال: Settings > Forwarding and receiving > Configure receiving على 9997.
2. ركّب Universal Forwarder على VM أو جهاز تاني في اللاب وعرّفه بالوجهة (add forward-server).
3. ضيف monitor input على ملف لوج وحدد index وsourcetype بنفسك.
4. اكتب سطور تجريبية في الملف وابحث في الـ indexer عنها بالـ host والـ sourcetype.
5. اقفل بورت الاستقبال مؤقتًا ولاحظ إيه اللي بيحصل، وبعدين افتحه تاني.

**النتيجة المتوقعة:** أحداث واصلة بالـ metadata اللي حددتها، وفهم عملي إن الـ UF بيجمع ويبعت بس — لا بيفهرس ولا بيعمل parsing ولا ليه واجهة بحث.

## أسئلة للتدريب

### 1. الفرق الجوهري بين Universal وHeavy Forwarder؟

- A. الـ Heavy أسرع في الشبكة بس
- B. الـ Heavy بيعمل parsing وrouting وfiltering، والـ Universal بيجمع ويبعت بس
- C. الـ Universal بيفهرس والـ Heavy لا
- D. مفيش فرق

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ HF نسخة Splunk كاملة بتعمل parsing قبل الإرسال. الـ UF خفيف: input phase بس.

</details>

### 2. الـ forwarder شغال والبيانات مش واصلة الـ indexer. أول شيك؟

- A. الترخيص
- B. هل receiving port 9997 مفتوح على الـ indexer؟
- C. حجم الـ index
- D. الـ timezone

<details>
<summary>الإجابة والشرح</summary>

**B** — من غير enable listen على الـ indexer مفيش حد بيستقبل، مهما كان الـ forwarder سليم.

</details>

### 3. أنهي معلومة بتحدد شكل البيانات وطريقة تقطيعها واستخراج حقولها؟

- A. host
- B. source
- C. sourcetype
- D. index

<details>
<summary>الإجابة والشرح</summary>

**C** — الـ sourcetype هو مفتاح إعدادات props.conf كلها: تقطيع، وقت، وحقول.

</details>

## فخاخ الامتحان

- ⚠️ الـ UF مش بيعمل parsing، فإعدادات props.conf اللي على الـ UF مش هتأثر في تقطيع الأحداث؛ مكانها الـ indexer أو الـ HF.
- ⚠️ نسيان فتح receiving port على الـ indexer هو أشهر سبب إن الـ forwarder شغال والبيانات مش واصلة.

## المصادر

- [Onboarding and managing data in Splunk Enterprise](https://lantern.splunk.com/@api/deki/pages/2633/pdf/Onboarding%2band%2bmanaging%2bdata%2bin%2bSplunk%2bEnterprise.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)
- [Consolidate data from multiple hosts](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/forward-data/consolidate-data-from-multiple-hosts) — Splunk Help (official)

---

[⬅ 6. Splunk Authentication Management](/splunk-enterprise-admin/chapters-ar/06-authentication-management/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [8. Distributed Search ➡](/splunk-enterprise-admin/chapters-ar/08-distributed-search/) · [🌐 English version](/splunk-enterprise-admin/chapters/07-getting-data-in/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/08-distributed-search/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>8. Distributed Search</strong></a><a href="/splunk-enterprise-admin/chapters-ar/06-authentication-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>6. Splunk Authentication Management</strong></a></div>
