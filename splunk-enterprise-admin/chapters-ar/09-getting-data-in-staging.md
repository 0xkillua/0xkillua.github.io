---
layout: page
title: "9. Getting Data In – Staging"
permalink: /splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/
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


## مراحل معالجة البيانات الثلاثة

[🌐 English version](/splunk-enterprise-admin/chapters/09-getting-data-in-staging/)

> **وزن الموضوع في الامتحان:** 5%
>
> تثبيت نظري بجانب Section 9 وSection 14 في الكورس

سيكشن قصير لكنه مفتاح فهم كل اللي جاي: البيانات بتمر بثلاث مراحل — input ثم parsing ثم indexing — وكل إعداد في Splunk بيشتغل في مرحلة معينة وعلى مكون معين.

## الشرح المفصّل

البيانات بتمر بثلاث مراحل: input (استقبال وتعيين metadata)، parsing (تقطيع أحداث واستخراج وقت وتحويلات)، indexing (كتابة وفهرسة). كل إعداد بيشتغل في مرحلة معينة وعلى مكون معين.

**ليه الموضوع ده مهم:** دي الخريطة اللي بتفسر نص أخطاء الإعدادات: props.conf على الـ UF مش بيغير تقطيع الأحداث لأنه مبيعملش parsing أصلًا. من غير الخريطة دي هتعدل في المكان الغلط كل مرة.

### بيشتغل إزاي خطوة بخطوة

1. Input phase على الـ forwarder أو الـ indexer: استقبال الخام وتعيين host/source/sourcetype والترميز.
2. Parsing phase على أول indexer أو Heavy Forwarder: line breaking وtimestamp وtransforms.
3. Indexing phase على الـ indexer: كتابة الأحداث في buckets وبناء tsidx.
4. بعد كده البحث بيقرأ من الـ index — أي تعديل index-time مش بيأثر في اللي اتخزن خلاص.

## رسمة توضيحية: المراحل الثلاثة ومكان كل واحدة

```mermaid
flowchart LR
    IN["INPUT<br/>forwarder / indexer<br/>inputs.conf"] --> PARSE["PARSING<br/>indexer / heavy fwd<br/>props + transforms"]
    PARSE --> INDEX["INDEXING<br/>indexer<br/>indexes.conf"]
    INDEX --> SEARCH["SEARCH<br/>search head"]
    NOTE["إعداد parsing على الـ UF = بلا أثر"] -.-> PARSE
```

## نقاط أساسية

- Input phase: استقبال البيانات الخام وتعيين host/source/sourcetype والترميز (charset).
- Parsing phase: تقطيع الأحداث (line breaking)، استخراج الـ timestamp، وتطبيق transforms زي الإخفاء والحذف والتوجيه.
- Indexing phase: كتابة الأحداث في الـ index وبناء ملفات tsidx.
- الـ UF بيشتغل في input phase بس؛ الـ parsing بيحصل على أول indexer أو Heavy Forwarder يقابل البيانات.
- معرفة المرحلة بتحدد مكان الإعداد: props.conf للـ parsing لازم يكون على الـ indexer/HF مش على الـ UF.

## المراحل: مكانها وملفاتها

| المرحلة | بتحصل فين | ملفات الإعدادات |
| --- | --- | --- |
| Input | Forwarder أو indexer | inputs.conf |
| Parsing | Indexer أو Heavy Forwarder | props.conf + transforms.conf |
| Indexing | Indexer | indexes.conf |
| Search | Search Head + peers | authorize.conf + knowledge objects |

## تفاصيل بيحبها الامتحان

- Input: استقبال الخام وتعيين host/source/sourcetype والترميز (charset). الـ Universal Forwarder بيشتغل هنا بس.
- Parsing: تقطيع الأحداث (line breaking)، استخراج الـ timestamp، وتطبيق transforms (إخفاء/حذف/توجيه).
- Indexing: كتابة الأحداث في buckets وبناء ملفات tsidx — من هنا البيانات بقت ثابتة.
- Index-time مقابل search-time: إعدادات الـ parsing والـ transforms بتتطبق قبل التخزين ومتغيرش اللي اتخزن، بينما field extractions البحثية بتتطبق وقت البحث.
- أشهر خطأ: تعديل props.conf على الـ Universal Forwarder وتوقع تغيير في التقطيع — الـ UF مبيعملش parsing أصلًا.
- الـ Heavy Forwarder بيعمل parsing، فممكن يخفي أو يرمي أو يوجه بيانات قبل ما توصل الـ indexer — وده بيأثر في الترخيص والحجم.

## ملفات الإعدادات

`props.conf` · `transforms.conf` · `inputs.conf`

## أوامر مهمة

```bash
splunk btool props list <sourcetype> --debug
```

## أمثلة عملية

### المراحل الثلاثة ومكان كل واحدة

```
INPUT     استقبال + host/source/sourcetype   (forwarder/indexer)
PARSING   تقطيع أحداث + وقت + transforms     (indexer / heavy fwd)
INDEXING  كتابة buckets + بناء tsidx          (indexer)
```

الـ UF بيشتغل في INPUT بس. أي إعداد parsing على الـ UF لوحده مش هيعمل حاجة.

### سيناريو: عدّلت props.conf ومفيش تغيير

```
# عدّلت على الـ Universal Forwarder:
[app_log]
SHOULD_LINEMERGE = false

# النتيجة: لا شيء. الـ UF مبيعملش parsing.
# الصح: نفس الإعداد على الـ indexer أو Heavy Forwarder
```

ده أشهر سؤال سيناريو في الجزء ده: المشكلة مش في الإعداد، المشكلة في مكانه.

### Index-time مقابل search-time: استخراج الحقول

```
# index-time (props.conf على الـ indexer):
[myjson]
INDEXED_EXTRACTIONS = json
KV_MODE = none

# search-time (props.conf على الـ Search Head):
[myapp]
EXTRACT-user = user=(?<user>\w+)

# الفرق: الأول بيتخزن مع الحدث وبيكبر الـ index،
# التاني بيتحسب وقت البحث وبيتعدل بأثر رجعي
```

قاعدة القرار: اللي محتاجه في كل بحث وبيفلتر بيه كتير ممكن يبقى index-time، والباقي search-time أرخص وأسهل في التعديل.

### سيناريو: إعداد في المكان الغلط

```
# على الـ Universal Forwarder (غلط — مش هيعمل حاجة):
[app_log]
SHOULD_LINEMERGE = false
SEDCMD-mask = s/password=\S+/password=***/g

# الصح: نفس الكلام على الـ indexer أو Heavy Forwarder
# لأن الـ UF بيشتغل input phase بس ومبيعملش parsing
```

ده أخطر سيناريو أمنيًا: فاكر إنك مخفي كلمات السر، وهي بتتخزن خام لأن الإعداد على المكون الغلط. دايمًا اتأكد ببحث فعلي بعد أي masking.

## لاب عملي: لاب: ارسم رحلة حدث

1. اختار مصدر بيانات شغال عندك فعلًا (ملف لوج على جهاز بعيد مثلًا).
2. تتبع رحلته خطوة خطوة: من الملف، للـ forwarder، للشبكة، للـ indexer، للـ bucket، للبحث.
3. جنب كل خطوة اكتب: المرحلة (input/parsing/indexing)، المكون، وملف الإعدادات المسؤول.
4. حدد نقطة واحدة لو وقعت البيانات هتضيع، ونقطة لو غلطت البيانات هتوصل مشوهة.

**النتيجة المتوقعة:** خريطة ذهنية تقدر تحدد بيها مكان أي إعداد وأي مشكلة من غير تخمين.

## أسئلة للتدريب

### 1. إعدادات line breaking لازم تكون على أنهي مكون عشان تشتغل؟

- A. Universal Forwarder
- B. Indexer أو Heavy Forwarder
- C. Search Head
- D. Deployment Server

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ parsing بيحصل على أول indexer أو HF يقابل البيانات. الـ UF بيعديها خام.

</details>

### 2. تعيين الـ sourcetype بيحصل في أنهي مرحلة؟

- A. Parsing
- B. Indexing
- C. Input
- D. Search

<details>
<summary>الإجابة والشرح</summary>

**C** — الـ metadata (host/source/sourcetype) بتتعين في input phase، وبعدين الـ parsing بيشتغل على أساس الـ sourcetype.

</details>

### 3. غيّرت إعداد masking النهاردة. البيانات اللي اتفهرست امبارح هيحصلها إيه؟

- A. هتتعدل بأثر رجعي
- B. مش هتتغير؛ التعديلات index-time بتأثر في اللي جاي بس
- C. هتتمسح
- D. هتتعاد فهرستها تلقائيًا

<details>
<summary>الإجابة والشرح</summary>

**B** — اللي اتخزن خلاص ثابت. عشان كده إعدادات الـ parsing والـ transforms لازم تتجرب قبل الاعتماد.

</details>

## فخاخ الامتحان

- ⚠️ أشهر فخ: تعديل props.conf على الـ Universal Forwarder وتوقع تغيير في تقطيع الأحداث — مش هيحصل لأنه مبيعملش parsing.
- ⚠️ الـ Heavy Forwarder بيعمل parsing، فممكن يطبق transforms قبل ما البيانات توصل الـ indexer.

## المصادر

- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 8. Distributed Search](/splunk-enterprise-admin/chapters-ar/08-distributed-search/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [10. Configuring Forwarders ➡](/splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/) · [🌐 English version](/splunk-enterprise-admin/chapters/09-getting-data-in-staging/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>10. Configuring Forwarders</strong></a><a href="/splunk-enterprise-admin/chapters-ar/08-distributed-search/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>8. Distributed Search</strong></a></div>
