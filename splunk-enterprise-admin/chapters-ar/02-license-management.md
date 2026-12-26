---
layout: page
title: "2. License Management"
permalink: /splunk-enterprise-admin/chapters-ar/02-license-management/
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


## إدارة التراخيص وحجم البيانات

[🌐 English version](/splunk-enterprise-admin/chapters/02-license-management/)

> **وزن الموضوع في الامتحان:** 5%
>
> قراية إضافية — الكورس مش بيغطيها بشكل مباشر

ترخيص Splunk Enterprise بيتحسب بحجم البيانات اللي بتتفهرس في اليوم (ingest volume)، مش بعدد المستخدمين ولا حجم التخزين. السيكشن ده بيشرح أنواع التراخيص وإيه اللي بيحصل لما تعدي الحد.

## الشرح المفصّل

ترخيص Splunk Enterprise بيتحسب بحجم البيانات اللي بتتفهرس كل يوم (ingest volume) قبل الضغط، وبيتدار مركزيًا من License Manager بيوزع الحجم على pools لكل مجموعة indexers.

**ليه الموضوع ده مهم:** تجاوز الحجم مش بيوقف الفهرسة، لكنه بيولّد تحذيرات، وتراكمها حسب نوع الترخيص بيوقف البحث (Enterprise الصغير: 45 تحذير في 60 يوم؛ Trial: 5 في 30 يوم). فهم الآلية دي بيفرق بين بيئة شغالة وبيئة مقفولة يوم الامتحان وفي الشغل الحقيقي.

### بيشتغل إزاي خطوة بخطوة

1. كل indexer بيقيس حجم البيانات المفهرسة وبيبعت تقرير للـ License Manager.
2. الـ License Manager يجمع الاستهلاك ويقارنه بحجم الترخيص والـ pool المخصص.
3. العداد بيتصفر كل يوم في نص الليل بتوقيت الـ License Manager.
4. لو الاستهلاك عدى الحد، تتسجل license violation ويظهر تحذير للمشرفين.
5. تراكم التحذيرات فوق حد نوع ترخيصك = مخالفة والبحث يتعطل (ما عدا _internal) لحد ما تتحل المشكلة أو يزيد الترخيص، والفهرسة بتكمل طول الوقت.
6. بيانات _internal مش بتتحسب، فمراقبة Splunk لنفسه مش بتاكل من ترخيصك.

## رسمة توضيحية: حساب الترخيص والمخالفات

```mermaid
flowchart TD
    IDX1["Indexer 1"] -->|usage report| LM["License Manager"]
    IDX2["Indexer 2"] -->|usage report| LM
    LM --> POOL["License Pools"]
    POOL --> CHECK{"الاستهلاك اليومي<br/>عدى الحد؟"}
    CHECK -->|لا| OK["شغل طبيعي"]
    CHECK -->|أيوه| WARN["license warning"]
    WARN --> ACC{"تحذيرات متراكمة<br/>فوق حد النوع؟"}
    ACC -->|لا| OK
    ACC -->|أيوه| VIOL["مخالفة: البحث يقف<br/>الفهرسة تكمل"]
```

## نقاط أساسية

- الترخيص بيقيس الـ indexed volume اليومي قبل أي ضغط، وبيتجدد كل يوم في نص الليل بتوقيت الـ License Manager.
- أنواع: Enterprise (مدفوع)، Trial (60 يوم، 500MB/يوم، بكل المزايا)، Free (500MB/يوم من غير authentication ولا alerting)، Forwarder license للـ UF.
- في البيئة الموزعة، الـ License Manager المركزي بيوزع الحجم على License Pools، وكل indexer بيبعت تقارير استهلاكه له.
- تعدي الحد اليومي بيولّد license warning. شروط المخالفة بتختلف حسب نوع الترخيص: Enterprise أقل من 100GB/يوم بيبقى في مخالفة بعد 45 تحذير في 60 يوم والبحث بيقف، أما Trial فبعد 5 تحذيرات في 30 يوم. الفهرسة بتكمل في الحالتين، وبحث _internal مش بيقف.
- بيانات الـ internal indexes (_internal) مش بتتحسب من الترخيص.
- الترخيص بيتضاف من Settings > Licensing أو من ملف XML في etc/licenses.

## أنواع التراخيص

| النوع | الحجم اليومي | القيود |
| --- | --- | --- |
| Enterprise | حسب العقد | كل المزايا |
| Trial | 500MB لمدة 60 يوم | كل المزايا، وبعدها يتحول Free |
| Free | 500MB | مفيش authentication ولا alerting ولا distributed search |
| Forwarder | — | للـ Universal Forwarder بس |

## تفاصيل بيحبها الامتحان

- الترخيص بيقيس حجم البيانات المفهرسة في اليوم قبل الضغط (ingest)، مش حجم التخزين ولا عدد المستخدمين.
- العداد بيتصفر كل يوم في نص الليل بتوقيت الـ License Manager، مش بتوقيت كل indexer.
- في البيئة الموزعة: License Manager مركزي، والـ indexers (license peers) بيبعتوله تقارير الاستهلاك، والحجم بيتقسم على license pools.
- تجاوز الحد = license warning. المخالفة (violation) لما التحذيرات تتراكم: Enterprise أقل من 100GB/يوم بعد 45 تحذير في 60 يوم، وTrial بعد 5 تحذيرات في 30 يوم.
- وقت المخالفة: البحث بيقف (ما عدا بحث _internal) لكن الفهرسة بتكمل — البيانات مش بتضيع، انت بس مش عارف تبحث فيها.
- بيانات الـ internal indexes (_internal و_audit وغيرها) مش بتتحسب من الترخيص.
- الترخيص بيتضاف من Settings > Licensing أو ملف XML في etc/licenses، والـ License Manager غالبًا محتاج restart بعد إضافة ترخيص جديد.
- بحث الاستهلاك: index=_internal source=*license_usage.log — أهم حقوله type=Usage وst للـ sourcetype وb للحجم بالبايت.

## ملفات الإعدادات

`server.conf [license]` · `etc/licenses/*.xml`

## أوامر مهمة

```bash
splunk list licenses
splunk show license
index=_internal source=*license_usage.log type=Usage
```

## أمثلة عملية

### بحث استهلاك الترخيص: مين بياكل الحجم؟

```
index=_internal source=*license_usage.log type=Usage
| stats sum(b) as bytes by st
| eval GB = round(bytes/1024/1024/1024, 2)
| sort - GB
```

st هي الـ sourcetype. ده أول بحث تعمله لما الاستهلاك يقرب من الحد: تعرف المصدر اللي بياكل الحجم وتتصرف معاه.

### أنواع التراخيص في سطر لكل نوع

```
Enterprise : مدفوع، بحجم يومي متفق عليه
Trial      : 60 يوم، 500MB/يوم، كل المزايا
Free       : 500MB/يوم، من غير users ولا alerts
Forwarder  : للـ Universal Forwarder بس
```

الـ Free مش Trial: مفيش authentication ولا alerting، وده فخ امتحان مشهور.

### SPL: استهلاك النهاردة كنسبة من الحد

```
index=_internal source=*license_usage.log type=Usage earliest=@d
| stats sum(b) as bytes by idx
| eval GB = round(bytes/1024/1024/1024, 2)
| sort - GB

# النتيجة المتوقعة (مثال):
# idx        GB
# main       6.42
# security   2.18
# network    0.35
```

idx هو الـ index وb الحجم بالبايت. قارن المجموع بحد ترخيصك اليومي، ولو قريب منه شوف التوزيع بالـ sourcetype (st) عشان تعرف مين المسؤول.

### سيناريو بالأرقام: إزاي المخالفة بتتكون

```
ترخيص Trial: حد 500MB/يوم

اليوم 1: فهرست 620MB  ← license warning (1)
اليوم 2: فهرست 480MB  ← تمام، مفيش تحذير
اليوم 3: فهرست 700MB  ← warning (2)
...
5 تحذيرات في 30 يوم    ← مخالفة: البحث يقف
                         الفهرسة تكمل، و_internal شغال
```

تجاوز يوم واحد مش كارثة؛ الكارثة تراكم التحذيرات. وعشان كده مراقبة الاستهلاك اليومي أهم من رد الفعل بعد الوقوف.

## لاب عملي: لاب: اقرأ ترخيصك واستهلاكك

1. افتح Settings > Licensing وشوف نوع الترخيص والحجم اليومي المسموح والاستهلاك الحالي.
2. شغّل بحث license_usage اللي فوق وحدد أكتر sourcetype بيستهلك عندك.
3. بص على تبويب License pools لو موجود، وافهم كل pool مخصص لمين.
4. قارن الأرقام دي ببعض: نوع ترخيصك، حدك اليومي، وأكبر مستهلك عندك.

**النتيجة المتوقعة:** تعرف تجاوب: الترخيص بيتحسب على إيه، بيتصفر إمتى، وإيه اللي بيحصل لو عديت الحد (تحذير، وبتراكمه البحث يقف والفهرسة تكمل).

## أسئلة للتدريب

### 1. ترخيص Splunk Enterprise بيتحسب على أساس إيه؟

- A. عدد المستخدمين
- B. حجم البيانات المخزنة على الديسك بعد الضغط
- C. حجم البيانات المفهرسة يوميًا قبل الضغط
- D. عدد الـ indexers

<details>
<summary>الإجابة والشرح</summary>

**C** — الترخيص على الـ indexed volume اليومي قبل أي ضغط، والعداد بيتصفر نص الليل بتوقيت الـ License Manager.

</details>

### 2. عديت حد الترخيص اليومي مرة واحدة. إيه اللي بيحصل فورًا؟

- A. الفهرسة بتقف
- B. بيتسجل license warning والفهرسة والبحث بيكملوا
- C. البيانات الزيادة بتتمسح
- D. Splunk بيقفل خالص

<details>
<summary>الإجابة والشرح</summary>

**B** — تجاوز واحد = تحذير بس. البحث بيقف لما التحذيرات تتراكم فوق حد نوع ترخيصك (Enterprise الصغير 45 في 60 يوم، Trial خمسة في 30 يوم)، والفهرسة بتكمل حتى وقتها.

</details>

### 3. أنهي بيانات مش بتتحسب من حجم الترخيص؟

- A. بيانات index=main
- B. بيانات _internal
- C. بيانات HEC
- D. بيانات الـ forwarders

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ internal indexes زي _internal مش بتتحسب، فمراقبة Splunk لنفسه مش بتاكل من ترخيصك.

</details>

## فخاخ الامتحان

- ⚠️ الترخيص على حجم الفهرسة اليومي، مش على حجم البيانات المخزنة على الديسك بعد الضغط.
- ⚠️ الـ Free license مش نسخة تجريبية بكل المزايا: مفيش users/roles ولا alerts، وده بييجي في الامتحان.

## المصادر

- [About license violations](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/manage-splunk-licenses/about-license-violations) — Splunk Help (official)

---

[⬅ 1. Splunk Admin Basics](/splunk-enterprise-admin/chapters-ar/01-admin-basics/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [3. Splunk Configuration Files ➡](/splunk-enterprise-admin/chapters-ar/03-configuration-files/) · [🌐 English version](/splunk-enterprise-admin/chapters/02-license-management/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/03-configuration-files/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>3. Splunk Configuration Files</strong></a><a href="/splunk-enterprise-admin/chapters-ar/01-admin-basics/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>1. Splunk Admin Basics</strong></a></div>
