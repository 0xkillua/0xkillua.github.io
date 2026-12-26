---
layout: page
title: "15. Fine Tuning Inputs"
permalink: /splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/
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


## ضبط أداء المدخلات والـ Queues

[🌐 English version](/splunk-enterprise-admin/chapters/15-fine-tuning-inputs/)

> **وزن الموضوع في الامتحان:** 5%
>
> قراية إضافية — مش متغطي صراحة في الكورس

لما البيانات تبقى كتير، الـ input phase بيبقى عنق الزجاجة: حدود سرعة الـ forwarder، أحجام الـ queues، وإعدادات بتحمي من فقد البيانات أو اختناق الـ indexer.

## الشرح المفصّل

ضبط الأداء في مرحلة الإدخال: حدود سرعة الـ forwarder (maxKBps)، أحجام الـ queues بين المراحل، وإعدادات الأمان مقابل الأداء زي useACK والـ persistent queue.

**ليه الموضوع ده مهم:** لما البيانات تتأخر أو تضيع تحت الحمل، السبب غالبًا هنا. الامتحان بيحب تشخيص عنق الزجاجة: forwarder بطيء؟ queue مليانة؟ ديسك indexer؟

### بيشتغل إزاي خطوة بخطوة

1. قيس الأول: بص على _internal metrics للـ queues والـ thruput قبل أي تعديل.
2. حد سرعة الـ UF الافتراضي 256KBps — ارفعه لو الشبكة والـ indexer يستحملوا.
3. البيانات بتمر parsingQueue ثم indexQueue؛ امتلاء أي واحدة بيبطأ اللي قبلها.
4. أحجام الـ queues من server.conf وبتستهلك ذاكرة، فالزيادة ليها تمن.
5. وازن useACK والـ persistent queue بين ضمان عدم الفقد والأداء.

## رسمة توضيحية: الـ queues وعنق الزجاجة

```mermaid
flowchart LR
    UF["Universal Forwarder<br/>maxKBps = 256 افتراضيًا"] --> PQ["parsingQueue"]
    PQ --> AQ["aggQueue"]
    AQ --> IQ["indexQueue"]
    IQ --> DISK["الكتابة على الديسك<br/>buckets"]
    DIAG["queue مليانة بتشاور على المرحلة اللي بعدها"] -.-> IQ
```

## نقاط أساسية

- حد سرعة الـ UF الافتراضي 256KBps (limits.conf [thruput] maxKBps) وكتير من مشاكل التأخير سببها الحد ده.
- البيانات بتمر بـ queues: parsingQueue وبعدين indexQueue؛ امتلاء queue بيبطأ أو يوقف الاستقبال.
- أحجام الـ queues بتتظبط من server.conf [queue] وبتأثر في الذاكرة المستخدمة.
- إعدادات زي useACK والـ persistent queue بتوازن بين الأمان والأداء.
- مراقبة الأداء من Monitoring Console ومن _internal metrics (queues وthruput).
- ضبط الـ host/source/sourcetype من بدري بيقلل شغل التصحيح بعدين.

## الـ queues في خط المعالجة

| Queue | بين مرحلتين | امتلاؤها بيشاور على |
| --- | --- | --- |
| parsingQueue | Input ← Parsing | parsing تقيل أو transforms معقدة |
| aggQueue | Parsing ← Indexing (تجميع) | ضغط في المعالجة |
| indexQueue | قبل الكتابة على الديسك | ديسك بطيء أو فهرسة مثقلة |

## تفاصيل بيحبها الامتحان

- حد سرعة الـ UF الافتراضي maxKBps = 256KBps في limits.conf [thruput] — أشهر عنق زجاجة صامت، وصفر يعني من غير حد.
- أحجام الـ queues بتتظبط من server.conf [queue] وبتستهلك ذاكرة، فالزيادة ليها تمن ومش حل سحري.
- parallelIngestionPipelines في server.conf بيفتح خطوط معالجة متوازية على الـ indexer (الافتراضي خط واحد) وبيزود قدرة الفهرسة على أجهزة قوية.
- useACK والـ persistent queue بيوازنوا بين ضمان عدم الفقد والأداء — كل ضمان إضافي ليه تكلفة سرعة.
- شخّص قبل ما تعدل: index=_internal source=*metrics.log group=queue وgroup=thruput، وMonitoring Console بيعرض نفس الصورة رسوميًا.
- رفع حد طرف واحد (forwarder) من غير ما الشبكة والـ indexer يستحملوا بينقل عنق الزجاجة بس.
- ضبط host/source/sourcetype صح من الأول بيقلل شغل تصحيح وتحويلات تقيلة بعدين.

## ملفات الإعدادات

`limits.conf` · `server.conf [queue]` · `outputs.conf`

## أوامر مهمة

```bash
index=_internal source=*metrics.log group=queue
splunk btool limits list thruput --debug
```

## أمثلة عملية

### حد سرعة الـ forwarder

```
# limits.conf على الـ Universal Forwarder
[thruput]
maxKBps = 0

# الافتراضي 256KBps — و0 يعني من غير حد
```

كتير من شكاوى (البيانات متأخرة) سببها الحد الافتراضي ده. ارفعه بس لو الشبكة والـ indexer يستحملوا.

### شخّص عنق الزجاجة من _internal

```
index=_internal source=*metrics.log group=queue
| stats avg(current_size) as avg_size by name

index=_internal source=*metrics.log group=thruput
```

البيانات بتمر parsingQueue وبعدين indexQueue. امتلاء indexQueue غالبًا مشكلة ديسك/فهرسة، مش شبكة.

### خطوط معالجة متوازية على الـ indexer

```
# server.conf على الـ indexer
[general]
parallelIngestionPipelines = 2

# الافتراضي خط واحد. الزيادة بتفيد على أجهزة
# قوية متعددة الأنوية مع حجم فهرسة عالي،
# وبتستهلك ذاكرة ومعالج أكتر
```

متزودش الخطوط وخلاص: قيس الـ queues الأول. لو indexQueue هي المليانة، المشكلة ديسك مش خطوط معالجة.

### قراءة أرقام الـ queues كتشخيص

```
index=_internal source=*metrics.log group=queue
| stats avg(current_size) as avg, max(max_size) as cap by name
| eval fill_pct = round(avg / cap * 100, 1)

# تفسير سريع:
# parsingQueue عالية  ← parsing/transforms تقيلة
# indexQueue عالية    ← ديسك أو فهرسة مثقلة
# الكل هادي والبيانات متأخرة ← بص على maxKBps عند الـ forwarder
```

النسبة المئوية للامتلاء أهم من الرقم الخام. Queue بتلمس 100% بانتظام يعني بيانات بتتأخر أو بتضيع فعلًا.

## لاب عملي: لاب: ارفع الحد وقيس الفرق

1. بص على قيمة maxKBps الحالية عند الـ UF بـ splunk btool limits list thruput --debug.
2. ابعت ملف لوج كبير نسبيًا وقيس وقت وصوله كامل للبحث.
3. ارفع maxKBps (أو خليه 0) واعمل restart للـ forwarder وكرر القياس.
4. راقب الـ queues في _internal أثناء الإرسال في الحالتين.
5. قارن الأرقام قبل وبعد واستنتج عنق الزجاجة الحقيقي فين.

**النتيجة المتوقعة:** تشوف أثر حد السرعة بنفسك، وتفهم إن الضبط على طرف واحد بينقل عنق الزجاجة بس — لازم الطرفين يستحملوا.

## أسئلة للتدريب

### 1. حد سرعة الـ Universal Forwarder الافتراضي كام؟

- A. لا يوجد حد
- B. 256KBps
- C. 10MBps
- D. 1GBps

<details>
<summary>الإجابة والشرح</summary>

**B** — maxKBps الافتراضي 256 في limits.conf [thruput]، وهو سبب كلاسيكي لتأخر البيانات.

</details>

### 2. الـ indexQueue مليانة على طول. المشكلة غالبًا فين؟

- A. الشبكة
- B. الديسك أو سرعة الفهرسة على الـ indexer
- C. الترخيص
- D. الـ sourcetype

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ indexQueue آخر مرحلة قبل الكتابة على الديسك؛ امتلاؤها بيشاور على التخزين/الفهرسة مش على الإرسال.

</details>

### 3. رفعت maxKBps جدًا والبيانات لسه متأخرة. تفسير محتمل؟

- A. عنق الزجاجة انتقل للـ indexer أو الشبكة
- B. الترخيص بيبطأ الإرسال
- C. لازم restart للـ Search Head
- D. الـ monitor محتاج whitelist

<details>
<summary>الإجابة والشرح</summary>

**A** — الضبط منظومة: forwarder وشبكة وindexer. رفع طرف واحد بيكشف حد الطرف اللي بعده.

</details>

## فخاخ الامتحان

- ⚠️ رفع maxKBps من غير ما الـ indexer يستحمل بينقل المشكلة بس؛ الضبط لازم يكون على الطرفين.
- ⚠️ امتلاء الـ indexQueue معناه غالبًا مشكلة ديسك أو فهرسة، مش مشكلة شبكة.

## المصادر

- [Setting up deployment server apps (maxKBps thruput)](https://lantern.splunk.com/@api/deki/pages/5791/pdf/Setting%2bup%2bdeployment%2bserver%2bapps%2bfor%2bthe%2benterprise%2benvironment.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)
- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 14. Agentless Inputs](/splunk-enterprise-admin/chapters-ar/14-agentless-inputs/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [16. Parsing Phase and Data ➡](/splunk-enterprise-admin/chapters-ar/16-parsing-phase/) · [🌐 English version](/splunk-enterprise-admin/chapters/15-fine-tuning-inputs/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/16-parsing-phase/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>16. Parsing Phase and Data</strong></a><a href="/splunk-enterprise-admin/chapters-ar/14-agentless-inputs/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>14. Agentless Inputs</strong></a></div>
