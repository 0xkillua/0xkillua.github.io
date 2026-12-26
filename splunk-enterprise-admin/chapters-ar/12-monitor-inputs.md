---
layout: page
title: "12. Monitor Inputs"
permalink: /splunk-enterprise-admin/chapters-ar/12-monitor-inputs/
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


## مراقبة الملفات والمجلدات

[🌐 English version](/splunk-enterprise-admin/chapters/12-monitor-inputs/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 12 data inputs

الـ monitor input هو أشهر طريقة لجمع اللوجز: Splunk يراقب ملف أو مجلد ويقرأ الجديد بس. التحكم في إيه يتقرأ وإيه يتنسي بيتم بخيارات inputs.conf والـ fishbucket.

## الشرح المفصّل

الـ monitor input بيراقب ملف أو مجلد ويقرأ الجديد بس، مع تحكم في إيه يدخل (whitelist/blacklist) وإيه يتنسي (ignoreOlderThan)، والـ fishbucket بيفتكر وصل لفين في كل ملف.

**ليه الموضوع ده مهم:** أشهر input في الواقع وفي الامتحان. مشاكل إعادة فهرسة نفس البيانات أو فقدان سطور بعد log rotation كلها بتتحل بفهم الـ CRC والـ fishbucket وfollowTail.

### بيشتغل إزاي خطوة بخطوة

1. عرّف [monitor:///path] في inputs.conf مع index وsourcetype وhost.
2. ظبط whitelist/blacklist كـ regex على أسماء الملفات.
3. قرر followTail: يبدأ من آخر الملف ولا يقرأ التاريخ كله.
4. Splunk بيحسب CRC لكل ملف ويخزن موضع القراءة في _fishbucket.
5. مع log rotation، البصمة بتساعد يميز الملف الجديد من القديم فميعيدش القراءة.
6. للأجهزة البعيدة، انشر الـ monitor كـ deployment app من الـ DS.

## رسمة توضيحية: مراقبة الملفات والـ fishbucket

```mermaid
flowchart LR
    DIR["/var/log/myapp/<br/>app.log · debug.log"] --> MON["monitor input<br/>whitelist / blacklist"]
    MON --> FISH["_fishbucket<br/>CRC + موضع القراءة"]
    FISH -->|"جديد بس"| FWD["Forwarder"]
    FWD --> IDX["Indexer"]
    ROT["log rotation<br/>بصمة جديدة = ملف جديد"] -.-> FISH
```

## نقاط أساسية

- التعريف: [monitor:///path] في inputs.conf مع index وsourcetype وhost.
- whitelist/blacklist: regex على أسماء الملفات لتحديد إيه يدخل وإيه يتنسي.
- followTail=true: يبدأ من آخر الملف ويراقب الجديد بس، بدل قراءة الملف كله من الأول.
- ignoreOlderThan: تجاهل ملفات أقدم من مدة معينة عشان ميغرقش في بيانات تاريخية.
- الـ fishbucket بيخزن CRC وموضع القراءة، فإعادة التشغيل مش بتعيد فهرسة القديم.
- crcSalt وinitCrcLength بيتحكموا في بصمة الملف لما ملفات شبه بعض بتتخلط.
- الـ monitor البعيد بيتنشر على الـ forwarders كـ deployment app من الـ DS.

## خيارات monitor اللي بتتسأل

| الخيار | معناه |
| --- | --- |
| whitelist / blacklist | regex على أسماء الملفات: إيه يدخل وإيه يتنسي |
| followTail | ابدأ من آخر الملف وراقب الجديد بس |
| ignoreOlderThan | تجاهل ملفات أقدم من مدة (زي 7d) |
| crcSalt | ملح بيغير بصمة الملف لتمييز ملفات متشابهة |
| initCrcLength | حجم الجزء اللي بيتحسب منه CRC (افتراضيًا 256 بايت) |
| recursive | مراقبة المجلدات الفرعية (افتراضيًا شغالة) |
| host / source / sourcetype / index | الـ metadata لكل حدث |

## تفاصيل بيحبها الامتحان

- التعريف: [monitor:///path] في inputs.conf — تلات شرطات بعد النقطتين في لينكس.
- الـ fishbucket بيخزن CRC وموضع القراءة لكل ملف، فإعادة التشغيل مش بتعيد فهرسة القديم.
- المراقبة recursive افتراضيًا: مجلد واحد ممكن يلقط ملفات من كل المجلدات الفرعية لو مش مفلتر.
- log rotation: لو بصمة الملف الجديد اتغيرت عن المتوقع، Splunk ممكن يعيد قراءته أو يفوّت سطور — crcSalt بيحل حالات التشابه.
- الملفات المضغوطة (.gz) بتتقرأ وبتتفك تلقائيًا في الـ monitor عادةً.
- للأجهزة البعيدة، الـ monitor بيتنشر كـ deployment app من الـ Deployment Server بدل تعديل كل جهاز.
- تشخيص مشاكل المراقبة من _internal: مصادر زي FileClassifierManager وtaillog.

## ملفات الإعدادات

`inputs.conf [monitor://...]`

## أوامر مهمة

```bash
splunk add monitor /var/log -index main
splunk list monitor
index=_internal source=*taillog* OR source=*FileClassifierManager*
```

## أمثلة عملية

### monitor على مجلد مع فلترة

```
[monitor:///var/log/myapp]
index = app_logs
sourcetype = myapp
whitelist = \.log$
blacklist = debug\.log$
ignoreOlderThan = 7d
followTail = 0
```

whitelist/blacklist regex على أسماء الملفات. ignoreOlderThan بيحميك من غرق بيانات تاريخية، وfollowTail بيبدأ من آخر الملف.

### ليه البيانات مش بتتكرر بعد restart؟

```
_fishbucket  ←  بيخزن لكل ملف:
               CRC (بصمة أول جزء من الملف)
               موضع القراءة وصل لفين
```

لو ملفات شبه بعض بتتلخبط، crcSalt وinitCrcLength بيظبطوا البصمة. وlog rotation الغلط ممكن يعيد قراءة ملف.

### Monitor مقابل Batch

```
# monitor: يراقب الملف ويقرأ الجديد باستمرار
[monitor:///var/log/app.log]
index = main

# batch: يقرأ الملف مرة واحدة وبعدين يتصرف فيه
[batch:///var/spool/import]
index = main
move_policy = sinkhole

# sinkhole = امسح الملف بعد القراءة
```

الـ batch لملفات بتترمي في مجلد مرة واحدة (تقارير دورية مثلًا)، والـ monitor للوجز الحية. الخلط بينهم يعني يا تكرار يا فقدان.

### إعدادات حسب اسم الملف (source stanza)

```
# props.conf
[source::/var/log/myapp/.../debug.log]
TRANSFORMS-drop = drop_debug

[source::/var/log/myapp/.../audit.log]
TZ = UTC

# ... تعني أي مجلدات فرعية بينهما
```

الـ source-based stanza بيخليك تعامل ملفات مختلفة من نفس الـ monitor بمعاملة مختلفة من غير ما تفصل الـ inputs.

## لاب عملي: لاب: monitor وrotation

1. اعمل مجلد تجريبي فيه ملفين: app.log وdebug.log واكتب سطور في الاتنين.
2. عرّف monitor على المجلد بـ whitelist ياخد app.log بس، واتأكد إن debug مش بيوصل.
3. ضيف سطور جديدة في app.log وراقب وصولها لحظيًا في البحث.
4. دوّر الملف: rename app.log لـ app.log.1 واعمل app.log جديد بسطور مختلفة، وشوف إيه اللي اتفهرس.
5. اعمل restart للـ forwarder واتأكد إن القديم متعادش.

**النتيجة المتوقعة:** تفهم شغل الـ fishbucket والـ CRC عمليًا: الجديد بس بيوصل، والقديم مش بيتكرر، والفلترة بالاسم شغالة.

## أسئلة للتدريب

### 1. followTail = true معناها إيه؟

- A. متابعة الملف بعد حذفه
- B. البدء من آخر الملف ومراقبة الجديد بس
- C. قراءة الملف من الأول كل مرة
- D. تجاهل الملفات القديمة

<details>
<summary>الإجابة والشرح</summary>

**B** — followTail بيعدي التاريخ ويراقب اللي جاي. عكسه قراءة الملف كله من الأول.

</details>

### 2. monitor على مجلد لقط ملفات من مجلدات فرعية مش مقصودة. ليه؟

- A. لأن الـ monitor recursive افتراضيًا
- B. لأن الـ whitelist غلط
- C. لأن الـ fishbucket مليان
- D. لأن الـ sourcetype عام

<details>
<summary>الإجابة والشرح</summary>

**A** — المراقبة بتنزل للمجلدات الفرعية افتراضيًا، فالفلترة بالـ whitelist/blacklist ضرورية.

</details>

### 3. بعد log rotation البيانات اتفهرست من الأول. المشتبه الأول؟

- A. الترخيص
- B. بصمة الملف CRC اتغيرت فاتعامل كملف جديد
- C. بورت الاستقبال
- D. الـ timezone

<details>
<summary>الإجابة والشرح</summary>

**B** — تغيير الاسم/المحتوى ممكن يغير البصمة. crcSalt بيحل حالات كتير من دي.

</details>

## فخاخ الامتحان

- ⚠️ تغيير اسم الملف أو تدويره (log rotation) ممكن يخلي Splunk يعيد قراءته لو البصمة اتغيرت؛ crcSalt بيحل حالات كتير.
- ⚠️ monitor على مجلد بيقرأ بشكل recursive افتراضيًا، فممكن يلقط ملفات مش مقصودة من مجلدات فرعية.

## المصادر

- [GDI — Getting data in](https://lantern.splunk.com/@api/deki/pages/5818/pdf/GDI%2b-%2bGetting%2bdata%2bin.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)

---

[⬅ 11. Forwarder Management](/splunk-enterprise-admin/chapters-ar/11-forwarder-management/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [13. Network and Scripted Inputs ➡](/splunk-enterprise-admin/chapters-ar/13-network-scripted-inputs/) · [🌐 English version](/splunk-enterprise-admin/chapters/12-monitor-inputs/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/13-network-scripted-inputs/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>13. Network and Scripted Inputs</strong></a><a href="/splunk-enterprise-admin/chapters-ar/11-forwarder-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>11. Forwarder Management</strong></a></div>
