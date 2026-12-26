---
layout: page
title: "13. Network and Scripted Inputs"
permalink: /splunk-enterprise-admin/chapters-ar/13-network-scripted-inputs/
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


## مدخلات الشبكة والسكربتات

[🌐 English version](/splunk-enterprise-admin/chapters/13-network-scripted-inputs/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 12 data inputs

مش كل البيانات ملفات: فيه أجهزة بتبعت syslog على الشبكة (TCP/UDP)، وفيه بيانات بتتولد بسكربت بيشتغل دوريًا. السيكشن ده بيغطي النوعين وإعداداتهم.

## الشرح المفصّل

مش كل البيانات ملفات: أجهزة الشبكة بتبعت syslog على TCP/UDP، وسكربتات بتولد بيانات دوريًا (scripted inputs). كل نوع ليه إعداداته ومخاطره، خصوصًا فقدان UDP تحت الحمل.

**ليه الموضوع ده مهم:** الامتحان بيختبر اختيار النوع الصح للسيناريو الصح، وإعدادات زي connection_host والـ persistent queue وinterval بصيغتيه (ثواني أو cron).

### بيشتغل إزاي خطوة بخطوة

1. للشبكة: عرّف [tcp://port] أو [udp://port] وحدد sourcetype وindex وconnection_host.
2. UDP سريع بس من غير تأكيد؛ TCP أأمن للبيانات المهمة.
3. فعّل persistent queue لحماية بيانات الشبكة وقت الحمل أو إعادة التشغيل.
4. للسكربت: [script://path] مع interval (ثواني أو cron) وpassAuth لو محتاج صلاحيات.
5. مخرجات السكربت على stdout بتتفهرس كأحداث، فصمم صيغة الإخراج بعناية.

## رسمة توضيحية: مدخلات الشبكة والسكربتات

```mermaid
flowchart LR
    DEV["أجهزة شبكة<br/>syslog"] -->|"TCP/UDP :514"| NET["network input<br/>persistent queue"]
    SCRIPT["scripted input<br/>interval / cron"] -->|stdout| IDX["Indexer"]
    NET --> IDX
    WARN["UDP تحت الحمل بيضيع بصمت"] -.-> NET
```

## نقاط أساسية

- Network inputs: [tcp://port] و[udp://port] في inputs.conf، مع connection_host لتحديد الـ host من الاتصال.
- UDP سريع بس من غير تأكيد وصول، فممكن يضيع بيانات تحت الحمل؛ TCP أأمن.
- الـ persistent queue بيحمي بيانات الشبكة من الضياع وقت إعادة التشغيل أو الحمل.
- Scripted inputs: [script://path] مع interval (ثواني أو cron) وpassAuth لو السكربت محتاج صلاحيات Splunk.
- السكربت عايش في bin بتاع الـ app، ومخرجاته على stdout بتتفهرس كأحداث.
- الـ modular inputs هي النسخة المتقدمة من السكربتات وبتتبني كـ add-ons.

## TCP مقابل UDP للـ syslog

|  | TCP | UDP |
| --- | --- | --- |
| تأكيد وصول | أيوه | لا |
| ضياع تحت الحمل | نادر | ممكن وبصمت |
| الأثر على المرسل | اتصال مفتوح | ابعت وانسَ |
| مناسب لـ | بيانات مهمة | حجم ضخم وتسامح مع فقد بسيط |

## تفاصيل بيحبها الامتحان

- التعريف في inputs.conf: ‏[tcp://port] و[udp://port] مع index وsourcetype وconnection_host.
- connection_host بيحدد قيمة host: من IP المرسل أو DNS lookup أو قيمة ثابتة — مهم لما أجهزة كتير تبعت على نفس البورت.
- الـ persistent queue بيحفظ بيانات الشبكة على الديسك وقت الحمل أو إعادة التشغيل بدل ضياعها من الذاكرة.
- Scripted input: ‏[script://path] مع interval — رقم يعني ثواني، وcron expression يعني جدول. الخلط بينهم بيبوظ التوقيت.
- السكربت عايش في bin بتاع الـ app، ومخرجاته على stdout بتتفهرس كأحداث، وpassAuth بيمرر له صلاحيات Splunk لو محتاج يكلم الـ REST API.
- الـ modular inputs هي النسخة المتقدمة من السكربتات وبتتبني كـ add-ons بتعريف scheme خاص بها.
- بورتات أقل من 1024 (زي 514 للـ syslog) محتاجة صلاحيات root أو توجيه بورت على لينكس — نقطة تركيب بتتسأل.

## ملفات الإعدادات

`inputs.conf [tcp://] [udp://] [script://]`

## أوامر مهمة

```bash
splunk add tcp 514 -index main -sourcetype syslog
splunk list tcp
splunk list script
```

## أمثلة عملية

### syslog على الشبكة

```
[udp://514]
index = network
sourcetype = syslog
connection_host = dns

[tcp://1514]
index = network
sourcetype = syslog
```

UDP سريع بس من غير تأكيد وصول — تحت الحمل بيضيع بيانات بصمت. TCP أأمن. والـ persistent queue بيحمي وقت إعادة التشغيل.

### scripted input: سكربت بيولد بيانات

```
[script://$SPLUNK_HOME/etc/apps/lab/bin/check.sh]
interval = 60
index = main
sourcetype = health_check
passAuth = admin
```

interval رقم = ثواني، ولو cron expression = جدول. مخرجات stdout بتتفهرس كأحداث، والسكربت عايش في bin بتاع الـ app.

### حماية syslog من الضياع: persistent queue

```
# inputs.conf على جهاز التجميع
[tcp://514]
index = network
sourcetype = syslog
connection_host = dns
persistentQueueSize = 100MB

# البيانات بتتكتب على الديسك قبل المعالجة،
# فإعادة التشغيل أو الحمل المفاجئ مش بيضيعها
```

من غير persistent queue، بيانات الشبكة عايشة في الذاكرة لحد ما تتعالج — أي restart في اللحظة الغلط يعني فجوة في البيانات.

### Scripted input بيطلع JSON نضيف

```
# check.py — بيشتغل كل 60 ثانية
import json, time
print(json.dumps({
    "time": int(time.time()),
    "service": "api",
    "status": "ok",
    "latency_ms": 42,
}))

# inputs.conf
[script://$SPLUNK_HOME/etc/apps/lab/bin/check.py]
interval = 60
index = main
sourcetype = health_check
```

كل سطر JSON بيبقى حدث، والحقول بتتستخرج تلقائيًا. صمم مخرجات السكربت كبيانات منظمة من الأول بدل نص حر هتندم عليه في البحث.

## لاب عملي: لاب: سكربت + رسالة شبكة

1. اكتب سكربت صغير بيطبع سطر فيه timestamp وحالة خدمة وهمية.
2. عرّفه scripted input بـ interval 60 ثانية واستنى دقيقتين وابحث عن مخرجاته.
3. اعمل TCP input على بورت تجريبي وابعت رسالة بـ nc أو telnet.
4. قارن: أنهي وصل أسرع؟ وأنهي ممكن يضيع لو الشبكة زحمت؟
5. اتأكد إنك فاهم الفرق بين interval بالثواني وبالـ cron.

**النتيجة المتوقعة:** نوعين inputs شغالين بإيدك، وفهم إن اختيار TCP/UDP قرار أمان بيانات مش مجرد بورت.

## أسئلة للتدريب

### 1. أكبر مخاطرة في UDP syslog؟

- A. بطء الاتصال
- B. ضياع بيانات تحت الحمل من غير ما تعرف
- C. استهلاك ترخيص أعلى
- D. محتاج شهادات

<details>
<summary>الإجابة والشرح</summary>

**B** — UDP من غير تأكيد وصول. تحت الحمل الحزم بتقع بصمت، وعشان كده TCP أو persistent queue للبيانات المهمة.

</details>

### 2. interval = 300 في scripted input معناها إيه؟

- A. كل 300 دقيقة
- B. كل 300 ثانية
- C. الساعة 3:00
- D. 300 مرة في اليوم

<details>
<summary>الإجابة والشرح</summary>

**B** — الرقم ثواني. الجدولة بالساعة والدقيقة بتتكتب cron expression.

</details>

### 3. connection_host في network input بيحدد إيه؟

- A. اسم الـ indexer
- B. قيمة حقل host بتتاخد من الاتصال (IP أو DNS)
- C. بورت الاتصال
- D. الـ sourcetype

<details>
<summary>الإجابة والشرح</summary>

**B** — بيحدد الـ host بتاع الحدث من مصدر الاتصال بدل قيمة ثابتة لكل اللي بيبعتوا على نفس البورت.

</details>

## فخاخ الامتحان

- ⚠️ فتح بورت UDP للـ syslog من غير ما تفكر في الضياع تحت الحمل غلطة إنتاج كلاسيكية.
- ⚠️ interval في الـ scripted input لو رقم يبقى ثواني، ولو cron expression يبقى جدول؛ الخلط بينهم بيبوظ التوقيت.

## المصادر

- [GDI — Getting data in](https://lantern.splunk.com/@api/deki/pages/5818/pdf/GDI%2b-%2bGetting%2bdata%2bin.pdf?stylesheet=default&mt-language=JA) — Splunk Lantern (official)

---

[⬅ 12. Monitor Inputs](/splunk-enterprise-admin/chapters-ar/12-monitor-inputs/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [14. Agentless Inputs ➡](/splunk-enterprise-admin/chapters-ar/14-agentless-inputs/) · [🌐 English version](/splunk-enterprise-admin/chapters/13-network-scripted-inputs/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/14-agentless-inputs/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>14. Agentless Inputs</strong></a><a href="/splunk-enterprise-admin/chapters-ar/12-monitor-inputs/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>12. Monitor Inputs</strong></a></div>
