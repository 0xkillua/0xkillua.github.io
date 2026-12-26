---
layout: page
title: "4. Splunk Indexes"
permalink: /splunk-enterprise-admin/chapters-ar/04-indexes/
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


## الـ Indexes والـ Buckets والـ Retention

[🌐 English version](/splunk-enterprise-admin/chapters/04-indexes/)

> **وزن الموضوع في الامتحان:** 10%
>
> في الكورس: Section 6 Splunk Indexes

أهم سيكشن مع اتنين تانيين (10% من الامتحان). الـ index هو مكان تخزين البيانات المفهرسة، وبيتكون من buckets بتعيش دورة حياة من hot لحد frozen. الـ retention بيتحكم فيه بالحجم أو بالعمر، أيهما ييجي الأول.

## الشرح المفصّل

الـ index هو مخزن البيانات المفهرسة، وبيتكون من buckets: كل bucket مجلد فيه البيانات الخام مضغوطة (rawdata) وملفات فهرسة (tsidx). الـ bucket بيكبر وينضج من hot لـ warm لـ cold وبعدين frozen.

**ليه الموضوع ده مهم:** ده 10% من الامتحان، وهو قلب إدارة التخزين والـ retention. أسئلة كتير بتلف حوالين: البيانات هتعيش قد إيه؟ هتتمسح إمتى؟ وأنهي إعداد بيتحكم في ده؟

### بيشتغل إزاي خطوة بخطوة

1. الأحداث الجديدة بتتكتب في hot bucket مفتوح للكتابة والبحث في نفس الوقت.
2. لما الـ hot bucket يوصل لحجم أو عمر معين، يتقفل ويبقى warm، ويتفتح hot جديد.
3. الـ warm buckets القديمة بتتنقل لـ cold (تخزين أرخص وأبطأ) حسب إعدادات indexes.conf.
4. لما الـ bucket يعدي حد الـ retention (حجم maxTotalDataSizeMB أو عمر frozenTimePeriodInSecs)، يبقى frozen: يتمسح أو يتأرشف بره Splunk.
5. الـ fishbucket بيخزن بصمات الملفات ومواضع القراءة عشان البيانات متتفهرسش مرتين.
6. فحص السلامة بالـ hashes (enableDataIntegrityControl) بيأكد إن البيانات متلعبش فيها.

## رسمة توضيحية: دورة حياة الـ bucket

```mermaid
flowchart LR
    HOT["HOT<br/>كتابة + بحث<br/>homePath"] --> WARM["WARM<br/>مقفول، بيتفتش<br/>homePath"]
    WARM --> COLD["COLD<br/>تخزين أرخص<br/>coldPath"]
    COLD --> FROZEN["FROZEN<br/>حذف أو أرشيف خارجي"]
    FROZEN -.->|استرجاع يدوي| THAWED["THAWED<br/>thawedPath"]
    RET["retention: maxTotalDataSizeMB أو frozenTimePeriodInSecs<br/>اللي يتحقق الأول بيحكم"] -.-> COLD
```

## نقاط أساسية

- دورة حياة الـ bucket: hot (بيتكتب فيه وبيتفتش) ← warm (اتقفل للكتابة) ← cold (أرخص تخزين) ← frozen (يتمسح أو يتأرشف بره Splunk).
- كل bucket فيه rawdata (البيانات الخام مضغوطة journal.gz) وملفات tsidx للفهرسة.
- indexes.conf: homePath للـ hot/warm، coldPath للـ cold، thawedPath للبيانات المسترجعة من الأرشيف.
- الـ retention: maxTotalDataSizeMB للحجم الكلي، وfrozenTimePeriodInSecs للعمر؛ اللي يتحقق الأول هو اللي يتنفذ.
- الـ fishbucket هو index داخلي (_fishbucket) بيخزن بصمات الملفات (CRC) ومواضع القراءة عشان الـ monitor ميعيدش فهرسة نفس البيانات.
- فحص السلامة: enableDataIntegrityControl بيخزن hashes للـ buckets، وsplunk check-integrity بيتحقق منها.
- indexes جاهزة: main (افتراضي)، _internal (لوجز Splunk نفسه)، _audit (نشاط المستخدمين).

## حالات الـ bucket

| الحالة | بيتكتب فيه؟ | بيتفتش؟ | مكانه |
| --- | --- | --- | --- |
| Hot | أيوه | أيوه | homePath |
| Warm | لا، اتقفل | أيوه | homePath |
| Cold | لا | أيوه، أبطأ | coldPath |
| Frozen | لا | لا | بره Splunk: حذف أو أرشيف |
| Thawed | لا | أيوه بعد الاسترجاع | thawedPath |

## تفاصيل بيحبها الامتحان

- القيم الافتراضية المهمة: maxTotalDataSizeMB = 500000 (500GB)، وfrozenTimePeriodInSecs = 188697600 ثانية (حوالي 6 سنين) — يعني من غير ضبط، البيانات بتعيش سنين.
- حجم الـ hot bucket: maxDataSize = auto يعني 750MB، وauto_high_volume يعني 10GB للـ indexes عالية الحجم.
- الـ retention شغال بشرطين مع بعض: الحجم الكلي maxTotalDataSizeMB والعمر frozenTimePeriodInSecs، وأول شرط يتحقق بيرمي أقدم buckets.
- كل bucket مجلد اسمه بيبدأ بـ db_ (أو rb_ للنسخ replicated) وفيه rawdata/journal.gz للبيانات الخام مضغوطة وملفات .tsidx للفهرسة.
- الـ bucket بيتحول من hot لـ warm لما يوصل لحجم maxDataSize أو عمر maxHotSpanSecs أو عدد hot buckets يوصل لحده.
- الأرشفة بدل الحذف: coldToFrozenDir بينقل الـ frozen buckets لمجلد أرشيف، وcoldToFrozenScript بيشغل سكربت مخصص. الاسترجاع يدوي بنقل الـ bucket لـ thawedPath.
- فحص السلامة: enableDataIntegrityControl = true بيخزن hashes، والتحقق بـ splunk check-integrity -index <name>.
- الـ _fishbucket index داخلي بيخزن بصمات الملفات المراقبة ومواضع القراءة، وهو سر عدم تكرار الفهرسة.
- حذف بيانات من index: أمر delete بيخفي من البحث بس، والحذف الفعلي بيتم بتنظيف الـ index (splunk clean eventdata -index <name>) وده بيوقف الخدمة.

## ملفات الإعدادات

`indexes.conf` · `server.conf [diskUsage]`

## أوامر مهمة

```bash
splunk add index <name>
splunk list index
| dbinspect index=main
splunk check-integrity -index <name>
```

## أمثلة عملية

### indexes.conf: index بـ retention واضح

```
[app_logs]
homePath   = $SPLUNK_DB/app_logs/db
coldPath   = $SPLUNK_DB/app_logs/colddb
thawedPath = $SPLUNK_DB/app_logs/thaweddb
maxTotalDataSizeMB = 51200
frozenTimePeriodInSecs = 7776000
```

51200MB يعني 50GB حجم كلي، و7776000 ثانية يعني 90 يوم. اللي يتحقق الأول هو اللي يرمي البيانات لـ frozen.

### dbinspect: بص على الـ buckets من البحث

```
| dbinspect index=app_logs
| stats count by state

| dbinspect index=main
| table bucketId state sizeOnDiskMB startEpoch endEpoch
```

state هتوريك hot/warm/cold. ده أسرع طريق تعرف توزيع بياناتك وحجم كل bucket.

### دورة حياة الـ bucket

```
HOT    بيتكتب فيه وبيتفتش (homePath)
WARM   اتقفل للكتابة، لسه بيتفتش (homePath)
COLD   تخزين أرخص (coldPath)
FROZEN يتمسح أو يتأرشف بره Splunk
```

كل bucket مجلد فيه rawdata (journal.gz مضغوط) وملفات tsidx. الـ frozen مش مرحلة تخزين جوه Splunk.

### حساب retention بالأرقام قبل ما تكتب الإعداد

```
المدخل اليومي الخام:        20GB/يوم
مدة الاحتفاظ المطلوبة:      90 يوم
الحجم الخام الكلي:          20 × 90 = 1800GB
بعد الضغط (تقريبًا 15%):    ≈ 270GB على الديسك

# indexes.conf
[app_logs]
maxTotalDataSizeMB = 512000
frozenTimePeriodInSecs = 7776000
```

512000MB يعني 500GB سقف أمان، و7776000 ثانية يعني 90 يوم. اللي يتحقق الأول بيحكم: لو الحجم اتملى قبل 90 يوم، أقدم بيانات هتتأرشف بدري — راجع أرقامك دايمًا.

### استرجاع bucket مؤرشف (thawed)

```
# 1) انسخ مجلد الـ bucket من الأرشيف لمسار الاسترجاع
cp -r /archive/app_logs/db_1712345678_1712000000_42 \
      $SPLUNK_DB/app_logs/thaweddb/

# 2) أعد بناء ملفات الفهرسة لو ناقصة
splunk rebuild $SPLUNK_DB/app_logs/thaweddb/db_1712345678_1712000000_42

# 3) restart، وبعدين ابحث في الفترة القديمة
splunk restart
```

الـ frozen مش بيترجع بزرار؛ الاسترجاع يدوي بنقل الـ bucket لـ thawedPath. عشان كده قرار الأرشفة مقابل الحذف قرار امتثال (compliance) مش مجرد تخزين.

## لاب عملي: لاب: اعمل index وراقب الـ buckets

1. من Settings > Indexes اعمل index جديد اسمه lab_index بـ max size صغير (مثلًا 1GB).
2. ابعت بيانات تجريبية: ارفع ملف لوج صغير من Add Data ووجّهه لـ lab_index.
3. شغّل | dbinspect index=lab_index وشوف الـ bucket وحالته وحجمه.
4. على الديسك، ادخل $SPLUNK_DB/lab_index/db وبص على مجلد الـ bucket وجواه rawdata.
5. غيّر frozenTimePeriodInSecs لقيمة صغيرة جدًا في indexes.conf واعمل restart وراقب إيه اللي هيحصل للبيانات القديمة.

**النتيجة المتوقعة:** تربط بين اللي شايفه في البحث (dbinspect) واللي على الديسك (مجلدات buckets)، وتفهم إن الـ retention شغال بالحجم والعمر مع بعض.

## أسئلة للتدريب

### 1. index عنده maxTotalDataSizeMB وfrozenTimePeriodInSecs. أنهي بيحكم حذف البيانات؟

- A. الحجم بس
- B. العمر بس
- C. اللي يتحقق الأول منهم
- D. الأكبر قيمة فيهم

<details>
<summary>الإجابة والشرح</summary>

**C** — الاتنين شغالين مع بعض، وأول حد يتحقق بيرمي أقدم buckets لـ frozen. نسيان واحد فيهم فخ مشهور.

</details>

### 2. إيه وظيفة الـ fishbucket؟

- A. تخزين البيانات المؤرشفة
- B. حفظ بصمات الملفات ومواضع القراءة عشان البيانات متتفهرسش مرتين
- C. نسخ البيانات بين الـ indexers
- D. ضغط الـ buckets القديمة

<details>
<summary>الإجابة والشرح</summary>

**B** — _fishbucket بيخزن CRC وموضع القراءة لكل ملف مراقب، فإعادة التشغيل مش بتعيد فهرسة القديم.

</details>

### 3. البيانات وصلت frozen. ده معناه إيه؟

- A. اتنقلت لتخزين أرخص جوه Splunk
- B. اتمسحت أو اتأرشفت بره Splunk حسب الإعداد
- C. بقت read-only بس لسه بتتفتش
- D. اتضغطت أكتر

<details>
<summary>الإجابة والشرح</summary>

**B** — frozen نهاية الحياة جوه Splunk: يا حذف يا أرشفة خارجية بـ coldToFrozenDir/Script، والاسترجاع بيبقى يدوي لـ thawedPath.

</details>

## فخاخ الامتحان

- ⚠️ الـ frozen مش مرحلة تخزين جوه Splunk: البيانات يا تتمسح يا تتنقل لأرشيف خارجي بـ coldToFrozenScript/Dir.
- ⚠️ الـ retention بالحجم وبالعمر شغالين مع بعض؛ ناس كتير بتفتكر واحد فيهم بس هو اللي بيحكم.
- ⚠️ حذف bucket يدويًا من الديسك من غير ما Splunk يعرف ممكن يكسر الـ index؛ استخدم أوامر Splunk نفسها.

## المصادر

- [Configure index storage](https://help.splunk.com/en/data-management/manage-splunk-enterprise-indexers/10.0/manage-index-storage/configure-index-storage) — Splunk Help (official)
- [Set a retirement and archiving policy](https://help.splunk.com/en/data-management/manage-splunk-enterprise-indexers/10.4/back-up-and-archive-your-indexes/set-a-retirement-and-archiving-policy) — Splunk Help (official)

---

[⬅ 3. Splunk Configuration Files](/splunk-enterprise-admin/chapters-ar/03-configuration-files/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [5. Splunk User Management ➡](/splunk-enterprise-admin/chapters-ar/05-user-management/) · [🌐 English version](/splunk-enterprise-admin/chapters/04-indexes/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/05-user-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>5. Splunk User Management</strong></a><a href="/splunk-enterprise-admin/chapters-ar/03-configuration-files/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>3. Splunk Configuration Files</strong></a></div>
