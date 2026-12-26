---
layout: page
title: "16. Parsing Phase and Data"
permalink: /splunk-enterprise-admin/chapters-ar/16-parsing-phase/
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


## مرحلة الـ Parsing: تقطيع الأحداث والوقت

[🌐 English version](/splunk-enterprise-admin/chapters/16-parsing-phase/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 14 Data Onboarding + قراية إضافية للتفاصيل

هنا البيانات الخام بتتحول لأحداث: فين الحدث بيبدأ ويخلص (line breaking)، وإيه وقته (timestamp extraction)، وبأي timezone. أغلب مشاكل جودة البيانات بتتولد في المرحلة دي وبتتصلح في props.conf.

## الشرح المفصّل

هنا الخام بيبقى أحداث: فين الحدث بيبدأ ويخلص (line breaking)، ووقته إيه (timestamp extraction)، وبأي timezone. كل ده في props.conf على الـ indexer أو الـ Heavy Forwarder.

**ليه الموضوع ده مهم:** أغلب مشاكل جودة البيانات بتتولد هنا: أحداث ملزقة في بعض، أو وقت غلط يخفي البيانات من البحث. والكورس بيغطيه جزئيًا بس، فده موضوع قراءة إضافية مهم.

### بيشتغل إزاي خطوة بخطوة

1. Splunk بيحاول افتراضيًا يجمع الأسطر المتعددة (SHOULD_LINEMERGE) بناءً على أنماط الوقت.
2. ظبط LINE_BREAKER أو BREAK_ONLY_BEFORE لتحديد حدود الحدث بدقة.
3. حدد استخراج الوقت بـ TIME_PREFIX وTIME_FORMAT وMAX_TIMESTAMP_LOOKAHEAD.
4. ظبط TZ لو مصدر البيانات في منطقة زمنية مختلفة عن الـ indexer.
5. جرّب كل ده في Data Preview قبل الاعتماد، وبعدين انقله لـ props.conf.
6. افتكر TRUNCATE: الأحداث الأطول من الحد بتتقطع.

## رسمة توضيحية: من أسطر خام لأحداث

```mermaid
flowchart LR
    RAW["أسطر خام متعددة<br/>ERROR + stack trace"] --> PROPS["props.conf<br/>LINE_BREAKER · TIME_FORMAT · TZ"]
    PROPS --> E1["Event 1 — ERROR<br/>_time مستخرج"]
    PROPS --> E2["Event 2 — INFO"]
    PROPS --> E3["Event 3 — WARN"]
    E1 --> IDX["Index"]
    E2 --> IDX
    E3 --> IDX
```

## نقاط أساسية

- افتراضيًا Splunk بيحاول يجمع الأسطر المتعددة في حدث واحد (SHOULD_LINEMERGE) بناءً على أنماط الوقت.
- LINE_BREAKER بيحدد فاصل الأحداث بـ regex، وBREAK_ONLY_BEFORE بيبدأ حدث جديد عند نمط معين.
- استخراج الوقت: TIME_PREFIX وTIME_FORMAT وMAX_TIMESTAMP_LOOKAHEAD بيحددوا فين الوقت وبأي صيغة.
- TZ في props.conf بيظبط الـ timezone لو المصدر في منطقة زمنية مختلفة.
- لو مفيش timestamp قابل للاستخراج، Splunk بيستخدم وقت الاستقبال/تعديل الملف، وده بيلخبط التحليل.
- Data Preview في واجهة إضافة البيانات بيخليك تجرب إعدادات الـ parsing قبل ما تعتمدها.
- TRUNCATE بيحدد أقصى طول للحدث؛ الأحداث الأطول بتتقطع.

## إعدادات props.conf للـ parsing

| الإعداد | وظيفته | افتراضي/ملحوظة |
| --- | --- | --- |
| SHOULD_LINEMERGE | تجميع أسطر متعددة في حدث واحد | true افتراضيًا |
| LINE_BREAKER | regex فاصل الأحداث | افتراضيًا فواصل الأسطر |
| BREAK_ONLY_BEFORE | ابدأ حدث جديد عند نمط معين | مع SHOULD_LINEMERGE |
| TIME_PREFIX | regex قبل الـ timestamp | بيضيّق مكان البحث عن الوقت |
| TIME_FORMAT | صيغة الوقت بـ strptime | زي %Y-%m-%d %H:%M:%S |
| MAX_TIMESTAMP_LOOKAHEAD | أقصى حروف يدور فيها على الوقت | 128 افتراضيًا |
| TZ | المنطقة الزمنية للمصدر | زي Africa/Cairo |
| TRUNCATE | أقصى طول للحدث بالبايت | 10000 افتراضيًا |
| CHARSET | ترميز البيانات | UTF-8 غالبًا |

## تفاصيل بيحبها الامتحان

- إعدادات الـ parsing في props.conf على الـ indexer أو Heavy Forwarder — وجودها على الـ UF بس ملوش أي أثر.
- لو مفيش timestamp قابل للاستخراج، Splunk بيستخدم وقت الاستقبال أو تعديل الملف، وده بيلخبط أي تحليل زمني.
- SHOULD_LINEMERGE = true مع بيانات سطر-لكل-حدث ممكن يلزق أحداث منفصلة في حدث عملاق — عطّله لما كل سطر حدث.
- غلطة TZ واحدة تخلي الأحداث تبان في المستقبل أو الماضي وتختفي من بحث آخر 24 ساعة الافتراضي.
- TRUNCATE الافتراضي 10000 بايت: الأحداث الأطول بتتقطع من آخرها بصمت — مهم مع stack traces وJSON كبير.
- Data Preview في Add Data بيخليك تجرب التقطيع والوقت قبل الاعتماد — استخدمه دايمًا مع مصدر جديد.
- ترتيب العمليات: line breaking الأول، وبعده استخراج الوقت، وبعده الـ transforms.

## ملفات الإعدادات

`props.conf`

## أوامر مهمة

```bash
splunk btool props list <sourcetype> --debug
| metasearch index=main | head 5
```

## أمثلة عملية

### props.conf: أحداث متعددة الأسطر ووقت واضح

```
[myapp]
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)(?=\d{4}-\d{2}-\d{2} \d{2}:)
TIME_PREFIX = ^
TIME_FORMAT = %Y-%m-%d %H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 25
TZ = Africa/Cairo
```

LINE_BREAKER بيقطع قبل كل timestamp جديد، وTIME_FORMAT بيقول صيغة الوقت، وTZ بيظبط المنطقة الزمنية لو المصدر في حتة تانية.

### أعراض parsing غلط

```
أحداث ملزقة في حدث عملاق   → SHOULD_LINEMERGE / LINE_BREAKER
أحداث في المستقبل أو الماضي → TZ أو TIME_FORMAT
وقت الحدث = وقت الوصول      → مفيش timestamp اتستخرج
أحداث مقطوعة من آخرها       → TRUNCATE
```

جدول تشخيص سريع: العرض بيشاور على الإعداد. جرّب الإصلاح في Data Preview قبل ما تعتمده.

### props.conf لبيانات JSON سطر-لكل-حدث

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

أربع قرارات في مكان واحد: حدود الحدث، استخراج الحقول وقت الفهرسة، مصدر الوقت وصيغته، وسقف طول الحدث. ده شكل إعداد مصدر حديث نموذجي.

### وقت epoch في اللوجز

```
# سطر خام:
1712345678 user=ahmed action=login status=ok

# props.conf
[myapp]
TIME_PREFIX = ^
TIME_FORMAT = %s
MAX_TIMESTAMP_LOOKAHEAD = 10

# النتيجة: _time = 2024-04-05 19:34:38 (بتوقيت العرض عندك)
```

%s يعني ثواني epoch. لو نسيت TIME_FORMAT، Splunk هيخمن وممكن يطلع وقت غلط بصمت — دايمًا حدد الصيغة صراحة.

## لاب عملي: لاب: ظبط parsing لملف stack traces

1. اعمل ملف لوج تجريبي فيه أحداث متعددة الأسطر (ERROR وبعده stack trace، وبعده INFO).
2. ارفعه من Add Data واستخدم Data Preview وشوف Splunk قطّعه إزاي افتراضيًا.
3. ظبط LINE_BREAKER وTIME_FORMAT في واجهة الـ preview لحد ما كل حدث يبقى سليم بوقته.
4. انقل الإعدادات النهائية لـ props.conf على الـ indexer بسورستايب خاص.
5. ابعت الملف تاني وابحث واتأكد من عدد الأحداث وأوقاتها.

**النتيجة المتوقعة:** أحداث سليمة الحدود والأوقات، وفهم إن إعدادات الـ parsing مكانها الـ indexer/HF وبتتجرب قبل الاعتماد.

## أسئلة للتدريب

### 1. أحداث منفصلة بتتلزق في حدث واحد عملاق. المشتبه الأول؟

- A. TRUNCATE
- B. SHOULD_LINEMERGE أو LINE_BREAKER
- C. الترخيص
- D. maxKBps

<details>
<summary>الإجابة والشرح</summary>

**B** — تجميع الأسطر شغل SHOULD_LINEMERGE وLINE_BREAKER. بيانات سطر-لكل-حدث محتاجة SHOULD_LINEMERGE=false غالبًا.

</details>

### 2. الأحداث بتظهر بتوقيت متأخر ساعتين عن الحقيقة. الإعداد المسؤول؟

- A. TZ في props.conf
- B. whitelist
- C. autoLB
- D. srchIndexesAllowed

<details>
<summary>الإجابة والشرح</summary>

**A** — غلطة timezone بتخلي الأحداث تبان في الماضي أو المستقبل وتختفي من بحثك الافتراضي. TZ بيصلحها من المصدر.

</details>

### 3. أحسن مكان تجرب فيه إعدادات parsing قبل اعتمادها؟

- A. على بيانات الإنتاج مباشرة
- B. Data Preview أثناء إضافة البيانات
- C. في الـ Search Head
- D. في outputs.conf

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ Data Preview بيوريك نتيجة التقطيع والوقت لحظيًا قبل ما أي حاجة تتفهرس فعليًا.

</details>

## فخاخ الامتحان

- ⚠️ إعدادات الـ parsing لازم تكون على الـ indexer أو الـ HF، ووجودها على الـ UF بس مش هيعمل حاجة.
- ⚠️ SHOULD_LINEMERGE=true مع بيانات سطر-لكل-حدث ممكن يلزق أحداث منفصلة في حدث واحد عملاق.
- ⚠️ غلطة timezone واحدة تخلي الأحداث تبان في المستقبل أو الماضي وتختفي من بحثك الافتراضي.

## المصادر

- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 15. Fine Tuning Inputs](/splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [17. Manipulating Raw Data ➡](/splunk-enterprise-admin/chapters-ar/17-manipulating-raw-data/) · [🌐 English version](/splunk-enterprise-admin/chapters/16-parsing-phase/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/17-manipulating-raw-data/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>17. Manipulating Raw Data</strong></a><a href="/splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>15. Fine Tuning Inputs</strong></a></div>
