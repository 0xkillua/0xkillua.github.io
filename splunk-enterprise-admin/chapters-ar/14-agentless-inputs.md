---
layout: page
title: "14. Agentless Inputs"
permalink: /splunk-enterprise-admin/chapters-ar/14-agentless-inputs/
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


## المدخلات بدون Agent: WMI وHEC

[🌐 English version](/splunk-enterprise-admin/chapters/14-agentless-inputs/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 12 (HEC) + قراية إضافية لـ WMI وWinEventLog

أحيانًا مينفعش تركب forwarder: بيانات ويندوز بتتجمع بـ WMI وWinEventLog، والتطبيقات الحديثة بتبعت مباشرة على HTTP Event Collector. دول أهم مسارين agentless في الامتحان.

## الشرح المفصّل

أحيانًا مينفعش تركب agent: بيانات ويندوز بتتجمع بـ WinEventLog وWMI وPerfmon، والتطبيقات الحديثة بتبعت JSON مباشرة على HTTP Event Collector بـ token.

**ليه الموضوع ده مهم:** HEC بقى الطريقة الأساسية لبيانات التطبيقات والسحابة، والامتحان بيركز على الـ tokens وقيودها (indexes وsourcetype) وعلى الفرق بين WMI وWinEventLog.

### بيشتغل إزاي خطوة بخطوة

1. لويندوز محلي: WinEventLog لجمع Security/System/Application logs.
2. لويندوز بعيد من غير agent: WMI بيستعلم عن بعد بس أتقل ومحتاج صلاحيات وفتحات شبكة.
3. للتطبيقات: فعّل HEC على بورت 8088 واعمل token مقيد بـ indexes وsourcetype.
4. التطبيق يبعت POST على /services/collector/event مع Authorization: Splunk <token>.
5. useACK في HEC بيأكد الفهرسة الفعلية قبل الرد على المرسل.

## رسمة توضيحية: HEC وبيانات ويندوز بدون agent

```mermaid
flowchart LR
    APP["تطبيق / خدمة سحابية"] -->|"POST :8088 + token"| HEC["HTTP Event Collector"]
    HEC --> IDX["Indexer"]
    WIN["أجهزة ويندوز"] --> WEL["WinEventLog"]
    WIN --> WMI["WMI عن بعد"]
    WEL --> IDX
    WMI --> IDX
    TOK["الـ token بيقيد indexes وsourcetype"] -.-> HEC
```

## نقاط أساسية

- WinEventLog بيجمع Windows Event Logs (Security/System/Application) من الجهاز المحلي أو عن بعد.
- WMI بيستعلم عن بيانات ويندوز عن بعد من غير agent على الجهاز الهدف، لكنه أتقل وأبطأ.
- Perfmon وWinHostMon وWinNetMon لجمع مقاييس الأداء والشبكة والعمليات على ويندوز.
- HEC: نقطة استقبال HTTP على بورت 8088، التطبيق يبعت JSON بـ token في الـ header.
- كل HEC token ليه indexes مسموحة وsourcetype افتراضي، وبيتعرف في inputs.conf [http://name].
- HEC useACK بيأكد إن الحدث اتفهرس فعلًا قبل ما يرد على المرسل.

## مدخلات ويندوز

| النوع | بيجمع إيه |
| --- | --- |
| WinEventLog | Security / System / Application logs |
| WMI | استعلام عن بعد عن بيانات الجهاز من غير agent |
| Perfmon | مقاييس أداء (CPU/memory/disk) |
| WinHostMon | عمليات وخدمات وشبكة الجهاز |
| WinRegistry / WinPrintMon | تغييرات الريجستري والطباعة |

## تفاصيل بيحبها الامتحان

- HEC على بورت 8088 افتراضيًا، والتطبيق بيبعت POST على /services/collector/event (JSON) أو /raw (نص خام).
- كل HEC token مقيد بـ indexes مسموحة وsourcetype افتراضي — الـ token عقد صلاحيات مش مجرد مفتاح.
- useACK في إعدادات HEC بيخلي الرد يستنى تأكيد الفهرسة الفعلية، وده غير ACK الـ forwarders.
- الـ tokens بتتعرّف في inputs.conf تحت [http://<name>] وبتتدار من Settings > Data inputs > HTTP Event Collector.
- WMI عن بعد محتاج صلاحيات وفتحات شبكة (RPC) على أجهزة الهدف، فهو أتقل وأعقد من تركيب UF في بيئات كتير.
- WinEventLog ممكن يشتغل محلي على جهاز ويندوز عليه UF، أو عن بعد من جهاز تجميع.

## ملفات الإعدادات

`inputs.conf [http] [WinEventLog://] [WMI:...]` · `wmi.conf`

## أوامر مهمة

```bash
curl -k https://localhost:8088/services/collector/event -H "Authorization: Splunk <token>" -d '{"event":"hello"}'
splunk list inputstatus
```

## أمثلة عملية

### HEC: ابعت حدث بـ curl

```
curl -k https://localhost:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -d '{"event": "user login ok", "sourcetype": "app", "index": "main"}'
```

الـ token مش مجرد مفتاح: هو مقيد بـ indexes مسموحة وsourcetype افتراضي. وuseACK بيأكد الفهرسة قبل الرد.

### بيانات ويندوز من غير agent

```
WinEventLog : Security / System / Application logs
WMI         : استعلام عن بعد من غير agent (أتقل)
Perfmon     : مقاييس أداء
WinHostMon  : عمليات وخدمات الجهاز
```

WMI عن بعد محتاج صلاحيات وفتحات شبكة على أجهزة الهدف، فهو مش دايمًا الأسهل رغم إنه agentless.

### HEC مع تأكيد فهرسة (ACK)

```
# إرسال مع طلب تأكيد
curl -k https://localhost:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -H "X-Splunk-Request-Channel: 12345678-1234-1234-1234-123456789abc" \
  -d '{"event": {"action": "login", "user": "ahmed"}, "index": "security"}'

# الرد فيه ackId، وبعدين تسأل:
# POST /services/collector/ack  {"acks": [<ackId>]}
# النتيجة: true يعني اتفهرس فعلًا
```

HEC ACK أقوى من ACK الـ forwarders: بيأكد الفهرسة مش مجرد الاستلام. فعّله للبيانات اللي فقدانها غير مقبول.

### WinEventLog بإعدادات واعية

```
# inputs.conf على جهاز ويندوز (أو عبر deployment app)
[WinEventLog://Security]
disabled = false
index = windows
start_from = oldest
current_only = 0
renderXml = true
checkpointInterval = 5
```

renderXml = true بيخلي الحقول منظمة وسهلة الاستخراج، وstart_from بيحدد يبدأ من التاريخ ولا من دلوقتي — قرار بيفرق في حجم أول دفعة بيانات.

## لاب عملي: لاب: HEC token مقيد

1. من Settings > Data inputs > HTTP Event Collector فعّل HEC واعمل token جديد.
2. قيّد الـ token بـ index تجريبي واحد وsourcetype افتراضي.
3. ابعت حدث JSON بـ curl زي المثال وابحث عنه.
4. جرّب تبعت لنفس الـ token بـ index مش مسموح ولاحظ الرفض.
5. جرّب token غلط ولاحظ رسالة الخطأ.

**النتيجة المتوقعة:** تفهم إن الـ token عقد صلاحيات (indexes وsourcetype) مش مجرد باسورد، وإن HEC هو طريق التطبيقات الحديثة والسحابة.

## أسئلة للتدريب

### 1. الـ HEC token بيتحكم في إيه غير الدخول؟

- A. سرعة الشبكة
- B. الـ indexes المسموحة والـ sourcetype الافتراضي
- C. حجم الـ index
- D. عدد المستخدمين

<details>
<summary>الإجابة والشرح</summary>

**B** — كل token ليه قائمة indexes مسموحة وsourcetype، فتسريب token محدود الضرر بتصميمه.

</details>

### 2. HEC بيشتغل على أنهي بورت افتراضيًا؟

- A. 8000
- B. 8089
- C. 8088
- D. 9997

<details>
<summary>الإجابة والشرح</summary>

**C** — 8088 للـ HEC. احفظ الرباعية: 8000 ويب، 8089 إدارة، 9997 forwarders، 8088 HEC.

</details>

### 3. الفرق الأساسي بين WMI وWinEventLog؟

- A. WMI للينكس وWinEventLog لويندوز
- B. WinEventLog بيجمع سجلات أحداث ويندوز، وWMI بيستعلم عن بيانات الجهاز عن بعد
- C. الاتنين نفس الحاجة
- D. WMI أسرع دايمًا

<details>
<summary>الإجابة والشرح</summary>

**B** — WinEventLog متخصص في Event Logs، وWMI استعلام عام عن بعد وأتقل ومحتاج صلاحيات على الهدف.

</details>

## فخاخ الامتحان

- ⚠️ الـ HEC token مش مجرد مفتاح دخول: هو بيقيد الـ indexes والـ sourcetype المسموحة للإرسال.
- ⚠️ WMI عن بعد محتاج صلاحيات وفتحات شبكة على أجهزة الهدف، فهو مش دايمًا الأسهل رغم إنه agentless.

## المصادر

- [Data collection architecture (incl. HEC)](https://lantern.splunk.com/@api/deki/pages/5820/pdf/Data%2bcollection%2barchitecture.pdf?stylesheet=default&mt-language=ES) — Splunk Lantern (official)

---

[⬅ 13. Network and Scripted Inputs](/splunk-enterprise-admin/chapters-ar/13-network-scripted-inputs/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [15. Fine Tuning Inputs ➡](/splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/) · [🌐 English version](/splunk-enterprise-admin/chapters/14-agentless-inputs/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>15. Fine Tuning Inputs</strong></a><a href="/splunk-enterprise-admin/chapters-ar/13-network-scripted-inputs/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>13. Network and Scripted Inputs</strong></a></div>
