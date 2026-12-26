---
layout: page
title: "1. Splunk Admin Basics"
permalink: /splunk-enterprise-admin/chapters-ar/01-admin-basics/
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


## أساسيات إدارة Splunk والمكونات

[🌐 English version](/splunk-enterprise-admin/chapters/01-admin-basics/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 1 Introduction + Section 2 Components + Section 3 Installation

السيكشن ده بيرسم خريطة المنصة كلها: مين بيستقبل البيانات، مين بيخزنها ويفهرسها، ومين بيبحث فيها. لو الخريطة دي واضحة في دماغك، باقي الكورس هيبقى تفاصيل على هيكل مفهوم.

## الشرح المفصّل

Splunk منصة بتجمع بيانات الآلات (logs, metrics, events) من كل حتة، تفهرسها، وتخليك تبحث فيها وتحللها في ثواني. المكونات الأساسية: Forwarder بيجمع، Indexer بيخزن ويفهرس، Search Head بيبحث ويعرض، وحواليهم Deployment Server وLicense Manager وCluster Manager للإدارة.

**ليه الموضوع ده مهم:** الامتحان بيبدأ من هنا لأنه بيختبر إنك عارف مين بيعمل إيه. أي سؤال سيناريو بعد كده (بيانات مش واصلة، بحث بطيء، إعداد مش شغال) إجابته بتبدأ بتحديد المكون المسؤول.

### بيشتغل إزاي خطوة بخطوة

1. البيانات بتتولد على جهاز أو تطبيق (ملف لوج، Windows Event Log، API).
2. الـ Universal Forwarder يقرأها ويبعتها على بورت 9997 (مضغوطة افتراضيًا، والتشفير بـ SSL لازم يتظبط صراحة في outputs.conf وinputs.conf، مش بيشتغل لوحده).
3. الـ Indexer يستقبل، يعمل parsing، ويخزن الأحداث في index على شكل buckets.
4. المستخدم يفتح Search Head على بورت 8000 ويكتب بحث SPL.
5. الـ Search Head يوزع البحث على الـ indexers، وكل واحد يبحث في بياناته المحلية.
6. النتائج ترجع تتجمع وتترتب وتتعرض في جداول وداشبوردز وتنبيهات.

## رسمة توضيحية: رحلة البيانات والمكونات

```mermaid
flowchart LR
    SRC["Data Sources<br/>logs · events"] -->|collect| UF["Universal Forwarder"]
    UF -->|":9997"| IDX["Indexer<br/>parse · store"]
    IDX -->|results| SH["Search Head<br/>SPL · dashboards"]
    SH -->|search| IDX
    SH --- USER["User<br/>web :8000"]
    DS["Deployment Server"] -.->|"phone home :8089"| UF
    LM["License Manager"] -.->|usage| IDX
```

## نقاط أساسية

- Indexer: بيستقبل البيانات ويفهرسها ويخزنها في indexes، وبيجاوب على طلبات البحث.
- Search Head: واجهة البحث والداشبوردز؛ بيوزع البحث على الـ indexers ويجمع النتائج.
- Forwarder: بيجمع البيانات من المصدر ويبعتها؛ الـ Universal خفيف، والـ Heavy بيقدر يعمل parsing وrouting.
- Deployment Server: بيوزع الإعدادات والـ apps على الـ forwarders مركزيًا.
- License Manager: بيدير ترخيص حجم البيانات اليومي لكل البيئة.
- Cluster Manager: بيدير Indexer Clustering (نسخ البيانات replication).
- البورتات المهمة: 8000 للويب، 8089 للإدارة والـ REST API، 9997 لاستقبال البيانات من forwarders، 8088 للـ HEC.
- كل حاجة عايشة تحت $SPLUNK_HOME (غالبًا /opt/splunk) والإعدادات في etc/ والبيانات في var/lib/splunk.

## المكونات: مين بيعمل إيه

| المكون | وظيفته | ملحوظة امتحان |
| --- | --- | --- |
| Universal Forwarder | يجمع ويبعت بس | مفيش parsing ولا فهرسة ولا واجهة ويب |
| Heavy Forwarder | يجمع + parsing + routing/filtering | نسخة Splunk كاملة تقريبًا |
| Indexer | parsing + فهرسة + تخزين + بحث محلي | البيانات عايشة عنده في buckets |
| Search Head | يوزع البحث ويجمع النتائج والداشبوردز | مش بيخزن البيانات المفهرسة |
| Deployment Server | يوزع إعدادات على الـ forwarders | مش لأعضاء الـ clusters |
| License Manager | يدير حجم الفهرسة اليومي والـ pools | العداد بيتصفر نص الليل بتوقيته |
| Cluster Manager | يدير Indexer Clustering والنسخ | RF وSF من عنده |
| Deployer | يوزع apps على Search Head Cluster | غير الـ Deployment Server |

## تفاصيل بيحبها الامتحان

- البورتات الافتراضية: Web ‏8000، إدارة splunkd والـ REST ‏8089، استقبال forwarders ‏9997، HEC ‏8088، KV Store ‏8191.
- $SPLUNK_HOME غالبًا /opt/splunk: الإعدادات etc/، البيانات var/lib/splunk، اللوجز var/log/splunk، والـ binaries في bin/.
- تفعيل التشغيل مع الإقلاع: splunk enable boot-start (وغالبًا بيتعمل كمستخدم splunk مش root).
- الـ index الافتراضي لأي بيانات من غير index محدد هو main.
- أول مستخدم admin بيتعمل من etc/system/local/user-seed.conf وقت أول تشغيل، وبعدها الملف ملوش لازمة.
- Splunk بيحب ulimits عالية للملفات المفتوحة (open files) وتعطيل Transparent Huge Pages على لينكس — دي توصيات أداء رسمية بتظهر في أسئلة التركيب.
- كل مكون بيكلم التاني على 8089 للإدارة، والبيانات نفسها بتتحرك على 9997 — متلخبطش قناة الإدارة بقناة البيانات.

## ملفات الإعدادات

`server.conf` · `web.conf` · `inputs.conf` · `outputs.conf`

## أوامر مهمة

```bash
splunk start | stop | restart | status
splunk version
splunk show splunkd-port
splunk list index
```

## أمثلة عملية

### خريطة البورتات اللي لازم تحفظها

```
8000   Splunk Web (واجهة البحث)
8089   splunkd management / REST API
9997   receiving من الـ forwarders
8088   HTTP Event Collector (HEC)
8191   KV Store
```

سؤال الامتحان المفضل: الـ forwarder بيبعت على أنهي بورت؟ 9997. والـ Search Head بيكلم الـ peers على 8089.

### أوامر يومية من الـ CLI

```
$SPLUNK_HOME/bin/splunk status
$SPLUNK_HOME/bin/splunk version
$SPLUNK_HOME/bin/splunk list index
$SPLUNK_HOME/bin/splunk show splunkd-port
```

$SPLUNK_HOME غالبًا /opt/splunk على لينكس. الإعدادات في etc/ والبيانات المفهرسة في var/lib/splunk.

### Apps و Add-Ons (Section 4 في الكورس)

```
etc/apps/<app_name>/
  default/   ← إعدادات جاية مع الـ app (متعدلش فيها)
  local/     ← تعديلاتك انت
  bin/       ← سكربتات
  lookups/   ← ملفات CSV
```

الـ App حزمة كاملة (dashboards + إعدادات)، والـ Add-On نوع خاص من الـ apps هدفه إدخال بيانات مصدر معين (TA = Technology Add-on).

### سيناريو: «البيانات مش ظاهرة في البحث» — ترتيب التشخيص

```
# 1) الخدمة شغالة أصلًا؟
splunk status
# النتيجة المتوقعة: splunkd is running (PID: ...)

# 2) الـ index موجود؟
splunk list index | grep app_logs

# 3) Splunk نفسه بيشتكي من حاجة؟
# بحث: index=_internal log_level=ERROR | head 20

# 4) البيانات وصلت بأي metadata؟
# بحث: index=* earliest=-1h | stats count by index, host, sourcetype
```

امشِ بالترتيب ده: خدمة ← index ← أخطاء داخلية ← metadata. أغلب مشاكل «مفيش بيانات» بتطلع sourcetype أو host مختلف عن اللي بتبحث بيه، مش ضياع فعلي.

### أول تشغيل: admin والتشغيل مع الإقلاع

```
# etc/system/local/user-seed.conf (قبل أول تشغيل بس)
[user_info]
USERNAME = admin
PASSWORD = <كلمة-سر-قوية>

# بعد التركيب على لينكس:
splunk enable boot-start -user splunk
splunk start
```

الـ user-seed بيتنفذ مرة واحدة وقت أول تشغيل وبعدها ملوش أي تأثير. والتشغيل كمستخدم splunk مش root ممارسة أمان وأداء معتمدة.

## لاب عملي: لاب: جولة في تركيبة Splunk عندك

1. شغّل splunk status واتأكد إن splunkd وsplunkweb شغالين.
2. افتح الويب على بورت 8000 وسجّل دخول، وبص على Settings > Server settings > General settings ودوّن اسم الجهاز والـ timezone.
3. من الـ CLI شغّل splunk list index واكتب أسماء الـ indexes اللي عندك.
4. ادخل مجلد $SPLUNK_HOME/etc/apps وعدّ الـ apps المركبة، وافتح واحدة وشوف فرق default عن local.
5. شغّل بحث index=_internal | head 5 وشوف لوجز Splunk نفسه.

**النتيجة المتوقعة:** تبقى عارف مكان كل حاجة: النسخة، البورتات، الـ indexes، ومجلدات الإعدادات — وتقدر تشرح مين بيستقبل ومين بيخزن ومين بيبحث من غير ما تبص.

## أسئلة للتدريب

### 1. الـ Universal Forwarder بيبعت البيانات للـ indexer على أنهي بورت افتراضيًا؟

- A. 8000
- B. 8089
- C. 9997
- D. 8088

<details>
<summary>الإجابة والشرح</summary>

**C** — 9997 هو بورت الاستقبال (receiving). 8000 للويب، 8089 للإدارة والـ REST، و8088 للـ HEC.

</details>

### 2. أنهي مكون مسؤول عن تخزين البيانات المفهرسة والرد على طلبات البحث؟

- A. Search Head
- B. Indexer
- C. Deployment Server
- D. Universal Forwarder

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ Indexer بيفهرس ويخزن ويبحث محليًا. الـ Search Head بيوزع البحث ويجمع النتائج، مش بيخزن البيانات.

</details>

### 3. عايز توزع إعدادات inputs.conf على 200 جهاز عليهم forwarders. تستخدم إيه؟

- A. License Manager
- B. Cluster Manager
- C. Deployment Server
- D. Search Head

<details>
<summary>الإجابة والشرح</summary>

**C** — الـ Deployment Server بيوزع deployment apps على الـ forwarders حسب server classes.

</details>

## فخاخ الامتحان

- ⚠️ الـ Search Head مش بيخزن البيانات المفهرسة؛ البحث بيتنفذ على الـ indexers والنتائج بتتجمع عنده.
- ⚠️ الـ Universal Forwarder ملوش واجهة ويب للبحث ولا بيفهرس؛ هو مجرد ناقل بيانات خفيف.

## المصادر

- [Topology components](https://help.splunk.com/en/data-management/splunk-validated-architectures/introduction-to-splunk-validated-architectures/topology-components) — Splunk Help (official)
- [Splunk Enterprise Certified Admin — certification page](https://www.splunk.com/en_us/training/certification-track/splunk-enterprise-certified-admin.html) — Splunk (official)

---

[⬆ الفهرس](/splunk-enterprise-admin/ar/) · [2. License Management ➡](/splunk-enterprise-admin/chapters-ar/02-license-management/) · [🌐 English version](/splunk-enterprise-admin/chapters/01-admin-basics/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/02-license-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>2. License Management</strong></a><span style="flex:1"></span></div>
