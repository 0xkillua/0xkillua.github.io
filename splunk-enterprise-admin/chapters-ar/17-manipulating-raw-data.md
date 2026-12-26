---
layout: page
title: "17. Manipulating Raw Data"
permalink: /splunk-enterprise-admin/chapters-ar/17-manipulating-raw-data/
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


## تعديل البيانات الخام: Masking وFiltering وRouting

[🌐 English version](/splunk-enterprise-admin/chapters/17-manipulating-raw-data/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 14 LAB Data Onboarding Overview

آخر سيكشن في الـ blueprint: تعديل البيانات قبل ما تتفهرس — إخفاء بيانات حساسة، حذف ضوضاء، أو توجيه أحداث لـ index مختلف. الأدوات: transforms.conf وSEDCMD في props.conf.

## الشرح المفصّل

تعديل البيانات قبل ما تتفهرس: إخفاء حساس (masking بـ SEDCMD)، حذف ضوضاء (nullQueue)، توجيه لـ index تاني، أو تغيير host/sourcetype — بأدوات props.conf وtransforms.conf.

**ليه الموضوع ده مهم:** دي آخر خط دفاع قبل التخزين الدائم: اللي اتخزن مش بيتمسح بسهولة، واللي اترمى مش بيرجع. الامتحان بيركز على REGEX وDEST_KEY وFORMAT وترتيب التنفيذ.

### بيشتغل إزاي خطوة بخطوة

1. props.conf بيستدعي التحويل: TRANSFORMS-<name> = <stanza> حسب الـ sourcetype.
2. transforms.conf بيعرّف REGEX للمطابقة وDEST_KEY/FORMAT للنتيجة.
3. للحذف: DEST_KEY=queue وFORMAT=nullQueue بيرمي الحدث قبل الفهرسة.
4. للإخفاء: SEDCMD في props.conf بحث واستبدال على _raw قبل التخزين.
5. للتوجيه: DEST_KEY=_MetaData:Index بيغير الـ index، وبنفس الأسلوب host وsourcetype.
6. جرّب دايمًا على sourcetype تجريبي الأول — الغلطة هنا صامتة ودائمة.

## رسمة توضيحية: props وtransforms: إخفاء وحذف وتوجيه

```mermaid
flowchart LR
    RAW["Raw Event"] --> PROPS["props.conf<br/>SEDCMD · TRANSFORMS-"]
    PROPS --> TRANS["transforms.conf<br/>REGEX ← DEST_KEY"]
    TRANS --> MASK["متخفي ← Index"]
    TRANS --> DROP["nullQueue — حذف"]
    TRANS --> ROUTE["توجيه لـ index تاني"]
    TRANS --> META["تغيير host / sourcetype"]
```

## نقاط أساسية

- props.conf بيستدعي الـ transform بـ TRANSFORMS-<name> = <transform stanza>، والتعريف نفسه في transforms.conf.
- transforms.conf: REGEX بيطابق، وFORMAT/DEST_KEY بيحددوا النتيجة تروح فين.
- حذف أحداث: DEST_KEY = queue وFORMAT = nullQueue بيرمي الحدث قبل الفهرسة.
- إخفاء بيانات: SEDCMD في props.conf بيعمل بحث واستبدال على _raw قبل التخزين.
- توجيه لـ index تاني: DEST_KEY = _MetaData:Index، وتغيير sourcetype أو host بنفس الأسلوب.
- التعديلات دي index-time: اللي اتخزن خلاص مش بيتعدل، فالغلطة هنا دائمة على البيانات اللي دخلت.

## DEST_KEY في transforms.conf

| DEST_KEY | النتيجة |
| --- | --- |
| queue + FORMAT = nullQueue | رمي الحدث قبل الفهرسة |
| _MetaData:Index | توجيه الحدث لـ index تاني |
| _MetaData:Host | تغيير قيمة host |
| _MetaData:Source | تغيير قيمة source |
| _MetaData:Sourcetype | تغيير الـ sourcetype |
| _raw | استبدال نص الحدث نفسه |

## تفاصيل بيحبها الامتحان

- props.conf بيستدعي: TRANSFORMS-<name> = <stanza> حسب الـ sourcetype، والتعريف (REGEX/DEST_KEY/FORMAT) في transforms.conf.
- SEDCMD في props.conf بحث واستبدال على _raw قبل التخزين — أداة الـ masking الأساسية، والأصل مش بيتخزن.
- كل التعديلات دي index-time: اللي اتخزن خلاص مش بيتعدل، واللي اترمى في nullQueue مش بيرجع.
- transform غلط ممكن يرمي بيانات مهمة بصمت — جرّب دايمًا على sourcetype تجريبي الأول.
- ترتيب تنفيذ الـ transforms بيفرق لما أكتر من واحد بيعدل نفس الحدث؛ الترتيب حسب ترتيب الاستدعاء في props.conf.
- حذف الضوضاء قبل الفهرسة بيوفر ترخيص وتخزين، لأن الترخيص بيتحسب على اللي اتفهرس فعلًا.
- WRITE_META في transforms بيكتب حقول index-time إضافية، بس الإفراط فيها بيبطأ الفهرسة وبيكبر الـ index.

## ملفات الإعدادات

`props.conf` · `transforms.conf`

## أوامر مهمة

```bash
splunk btool transforms list --debug
splunk btool props list <sourcetype> --debug
```

## أمثلة عملية

### SEDCMD: إخفاء رقم بطاقة قبل التخزين

```
# props.conf
[payments]
SEDCMD-mask_card = s/\b(\d{4})\d{8}(\d{4})\b/\1********\2/g
```

البحث والاستبدال بيحصل على _raw قبل الفهرسة، فالرقم الأصلي مش بيتخزن أصلًا. ده المطلوب أمنيًا، بس مفيش رجوع.

### transforms: حذف ضوضاء وتوجيه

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

props بيستدعي، وtransforms بيعرّف: REGEX بيطابق وDEST_KEY/FORMAT بيحددوا المصير. ترتيب التنفيذ بيفرق لما أكتر من transform بيعدل نفس الحدث.

### إخفاء إيميلات قبل التخزين: قبل وبعد

```
# قبل:
user login email=ahmed.sayed@company.local status=ok

# props.conf
[myapp]
SEDCMD-mask_email = s/([\w.]+)@([\w.]+)/***@\2/g

# بعد (اللي اتخزن فعلًا):
user login email=***@company.local status=ok
```

الإخفاء قبل الفهرسة يعني الأصل مش موجود في أي مكان في Splunk. اتأكد دايمًا ببحث بعد التفعيل إن النمط بيطابق كل الصيغ اللي عندك.

### توجيه حسب الـ host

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

# النتيجة: أحداث web-01 وweb-02 تروح web_index،
# وباقي الـ hosts تفضل في الـ index الافتراضي
```

SOURCE_KEY بيخلي المطابقة على الـ metadata مش على نص الحدث — أسرع وأدق لما القرار مبني على المصدر مش المحتوى.

## لاب عملي: لاب: masking + حذف + توجيه

1. اعمل سورستايب تجريبي وملف فيه سطور DEBUG وINFO وأرقام بطاقات وهمية.
2. طبّق SEDCMD يخفي أرقام البطاقات وtransform يرمي DEBUG في nullQueue.
3. ابعت الملف وابحث: اتأكد إن DEBUG اختفى والبطاقات متخفية وINFO موجود.
4. ضيف transform يوجّه ERROR لـ index تاني وكرر التجربة.
5. فكر إيه اللي كان هيحصل لو جربت على سورستايب إنتاجي على طول.

**النتيجة المتوقعة:** بيانات نضيفة من المصدر: حساسية متخفية، ضوضاء محذوفة قبل ما تاكل ترخيص، وأخطاء موجهة لمكانها — وكل ده index-time.

## أسئلة للتدريب

### 1. عايز ترمي أحداث DEBUG قبل ما تتفهرس وتاكل ترخيص. الأداة؟

- A. أمر delete في البحث
- B. transform بـ DEST_KEY=queue وFORMAT=nullQueue
- C. srchIndexesAllowed
- D. followTail

<details>
<summary>الإجابة والشرح</summary>

**B** — nullQueue بيرمي الحدث في مرحلة الـ parsing قبل الفهرسة، فلا بياكل ترخيص ولا تخزين.

</details>

### 2. الـ masking بـ SEDCMD بيحصل إمتى؟

- A. وقت البحث
- B. قبل الفهرسة، على البيانات الخام
- C. عند عرض الداشبورد
- D. عند الأرشفة

<details>
<summary>الإجابة والشرح</summary>

**B** — index-time: الأصل مش بيتخزن. عشان كده التجربة على سورستايب تجريبي الأول إجبارية عمليًا.

</details>

### 3. props.conf وtransforms.conf بيشتغلوا مع بعض إزاي؟

- A. transforms بيستدعي props
- B. props بيستدعي الـ transform بـ TRANSFORMS-<name>، والتعريف في transforms.conf
- C. الاتنين بدائل لبعض
- D. transforms للبحث وprops للفهرسة

<details>
<summary>الإجابة والشرح</summary>

**B** — props مربوط بالـ sourcetype وبيستدعي، وtransforms فيه REGEX وDEST_KEY وFORMAT.

</details>

## فخاخ الامتحان

- ⚠️ الـ masking بـ SEDCMD بيحصل قبل الفهرسة، فالبيانات الأصلية مش بتتخزن أصلًا — ده المطلوب أمنيًا، بس مفيش رجوع.
- ⚠️ transform غلط ممكن يرمي بيانات مهمة في nullQueue بصمت؛ جرّب دايمًا على sourcetype تجريبي الأول.
- ⚠️ ترتيب تنفيذ الـ transforms بيفرق لما أكتر من واحد بيعدل نفس الحدث.

## المصادر

- [Anonymize data (SEDCMD and transforms)](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/9.0/configure-event-processing/anonymize-data) — Splunk Help (official)

---

[⬅ 16. Parsing Phase and Data](/splunk-enterprise-admin/chapters-ar/16-parsing-phase/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [🌐 English version](/splunk-enterprise-admin/chapters/17-manipulating-raw-data/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><span style="flex:1"></span><a href="/splunk-enterprise-admin/chapters-ar/16-parsing-phase/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>16. Parsing Phase and Data</strong></a></div>
