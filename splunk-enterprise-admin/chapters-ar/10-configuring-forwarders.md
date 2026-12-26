---
layout: page
title: "10. Configuring Forwarders"
permalink: /splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/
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


## إعداد الـ Forwarders والـ outputs.conf

[🌐 English version](/splunk-enterprise-admin/chapters/10-configuring-forwarders/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 10 Forwarder Deployment Topologies

الـ outputs.conf هو عقل الـ forwarder في قرار (ابعت فين وإزاي): مجموعات indexers، توزيع حمل، تأكيد استلام، تشفير. والخيارات الإضافية بتفرق بين بيئة شغالة وبيئة بتضيع بيانات.

## الشرح المفصّل

الـ outputs.conf بيتحكم الـ forwarder يبعت فين وإزاي: مجموعات indexers، توزيع حمل (autoLB)، تأكيد استلام (useACK)، ضغط وتشفير. والـ UF ليه حد سرعة افتراضي ممكن يبقى عنق زجاجة.

**ليه الموضوع ده مهم:** إعداد غلط هنا يعني بيانات بتضيع أو indexer واحد شايل كل الحمل. الامتحان بيحب أسئلة السيناريو: ليه البيانات متأخرة؟ ليه indexer مليان والتاني فاضي؟

### بيشتغل إزاي خطوة بخطوة

1. عرّف مجموعة وجهة في outputs.conf: [tcpout:<group>] وserver= قائمة الـ indexers.
2. حدد defaultGroup في [tcpout] عشان البيانات تروح للمجموعة الصح.
3. فعّل autoLB=true عشان الحمل يتوزع بدل ما يلزق في أول indexer.
4. قرر useACK حسب حساسية البيانات: تأكيد استلام مقابل أداء.
5. راجع حد السرعة maxKBps في limits.conf لو البيانات بتتأخر.
6. راقب اتصالات tcpout من _internal metrics للتأكد إن التوزيع شغال.

## رسمة توضيحية: توزيع الحمل مقابل النسخ

```mermaid
flowchart TD
    UF["Universal Forwarder<br/>outputs.conf"] -->|autoLB| I1["Indexer 1"]
    UF -->|autoLB| I2["Indexer 2"]
    HF["Heavy Forwarder"] -->|clone| GA["Group A — prod"]
    HF -->|clone| GB["Group B — archive"]
    ACK["useACK = تأكيد استلام، أمان أعلى وأداء أقل"] -.-> UF
```

## نقاط أساسية

- outputs.conf: [tcpout] defaultGroup بيحدد المجموعة الافتراضية، و[tcpout:<group>] server= قائمة الـ indexers.
- autoLB=true بيوزع البيانات على الـ indexers بالتناوب؛ من غيره الـ forwarder بيلزق في أول indexer متاح.
- useACK=true بيخلي الـ forwarder يستنى تأكيد استلام قبل ما يعتبر البيانات اتبعتت (أمان أعلى، أداء أقل).
- البيانات ممكن تتضغط وتتشفر بـ SSL بين الـ forwarder والـ indexer.
- الـ UF ليه حد سرعة افتراضي (maxKBps في limits.conf، 256KBps) وممكن يبقى عنق زجاجة لو مش متظبط.
- الـ cloning (إرسال نفس البيانات لأكتر من مجموعة) مختلف عن الـ load balancing (توزيعها).

## خيارات outputs.conf المهمة

| الخيار | معناه |
| --- | --- |
| defaultGroup | المجموعة الافتراضية اللي البيانات تروح لها |
| server | قائمة الـ indexers في المجموعة (host:9997) |
| autoLB | توزيع الحمل على أعضاء المجموعة بالتناوب |
| autoLBFrequency | كل قد إيه يبدل الوجهة (افتراضيًا 30 ثانية) |
| useACK | انتظار تأكيد استلام قبل اعتبار البيانات اتبعتت |
| compressed | ضغط البيانات أثناء الإرسال |
| sslCertPath / sslPassword | تشفير الاتصال بـ SSL |

## تفاصيل بيحبها الامتحان

- من غير autoLB الـ forwarder بيلزق في أول indexer متاح — أشهر سبب hotspot في بيئة فيها أكتر من indexer.
- Load balancing بيقسم البيانات على المجموعة، وcloning بيبعت نسخة كاملة لأكتر من مجموعة — متلخبطهمش.
- التوجيه الانتقائي: _TCP_ROUTING في inputs.conf أو transforms بيودي أحداث معينة لمجموعة معينة.
- useACK تأكيد استلام على مستوى الشبكة، مش تأكيد إن البيانات اتفهرست واتخزنت نهائيًا.
- حد سرعة الـ UF الافتراضي maxKBps = 256 في limits.conf [thruput]، وصفر يعني من غير حد.
- مراقبة الاتصالات: index=_internal source=*metrics.log group=tcpout_connections.
- الـ forwarder بيخزن البيانات مؤقتًا في queue لو الوجهة واقعة، وبيبعتها لما ترجع — بس الـ queue ليها حد، فالانقطاع الطويل ممكن يضيع بيانات.

## ملفات الإعدادات

`outputs.conf` · `limits.conf [thruput]` · `server.conf`

## أوامر مهمة

```bash
splunk list forward-server
splunk btool outputs list --debug
index=_internal source=*metrics.log group=tcpout_connections
```

## أمثلة عملية

### outputs.conf: مجموعة وجهة مع توزيع حمل

```
[tcpout]
defaultGroup = indexers

[tcpout:indexers]
server = idx1:9997, idx2:9997, idx3:9997
autoLB = true
useACK = true
```

autoLB بيوزع على الكل بالتناوب. من غيره الـ forwarder بيلزق في أول indexer متاح ويعمل hotspot.

### Load balancing مقابل Cloning

```
autoLB   : البيانات بتتقسم على أعضاء المجموعة
cloning  : نفس البيانات بتروح لأكتر من مجموعة كاملة
useACK   : استنى تأكيد الاستلام قبل اعتبارها اتبعتت
```

الخلط بين التوزيع والنسخ سؤال امتحان جاهز. والـ ACK تأكيد شبكة، مش تأكيد فهرسة نهائية.

### تشفير الاتصال بين forwarder وindexer

```
# outputs.conf على الـ forwarder
[tcpout:indexers]
server = idx1:9997, idx2:9997
autoLB = true
useACK = true
sslCertPath = $SPLUNK_HOME/etc/auth/server.pem
sslPassword = <password>
sslVerifyServerCert = true
```

الضغط شغال افتراضيًا، لكن التشفير لازم يتظبط صراحة على الطرفين (forwarder وindexer). بيانات حساسة على شبكة غير موثوقة من غير SSL مخاطرة حقيقية.

### توجيه انتقائي: أحداث معينة لمجموعة معينة

```
# inputs.conf على الـ forwarder
[monitor:///var/log/security.log]
index = security
sourcetype = security_log
_TCP_ROUTING = secure_group

# outputs.conf
[tcpout:secure_group]
server = secure-idx:9997
useACK = true
```

_TCP_ROUTING بيودي الـ input ده لمجموعة وجهة محددة بدل الافتراضية — مفيد لعزل بيانات حساسة أو توجيه نسخة أرشيف.

## لاب عملي: لاب: وزّع الحمل وراقبه

1. على الـ UF بتاعك افتح outputs.conf وعرّف مجموعة فيها الـ indexer الحقيقي وواحد تاني (حقيقي أو وهمي).
2. فعّل autoLB = true واعمل restart للـ forwarder.
3. ابعت بيانات وابحث: index=_internal source=*metrics.log group=tcpout_connections
4. لاحظ الاتصالات بتتنقل بين الوجهات، وإيه اللي بيحصل لما وجهة تقع.
5. جرّب useACK = true وقارن إحساس الأداء والأمان.

**النتيجة المتوقعة:** تفهم الفرق العملي بين التوزيع والنسخ، وإن حد السرعة الافتراضي maxKBps (256KBps) ممكن يكون سبب تأخير البيانات.

## أسئلة للتدريب

### 1. كل الـ forwarders بتبعت لـ indexer واحد والتاني فاضي. السبب الأرجح؟

- A. autoLB مش مفعّل
- B. الترخيص صغير
- C. useACK مفعّل
- D. الـ sourcetype غلط

<details>
<summary>الإجابة والشرح</summary>

**A** — من غير autoLB الـ forwarder بيلزق في أول وجهة متاحة. التفعيل بيوزع الحمل على المجموعة.

</details>

### 2. useACK = true بيضمن إيه بالظبط؟

- A. إن البيانات اتفهرست واتخزنت نهائيًا
- B. إن الـ indexer أكّد استلام البيانات على مستوى الشبكة
- C. إن البيانات اتشفرت
- D. إن البحث هيبقى أسرع

<details>
<summary>الإجابة والشرح</summary>

**B** — ACK تأكيد استلام، مش ضمان فهرسة. أمان أعلى مقابل أداء أقل.

</details>

### 3. عايز نفس البيانات توصل لمجموعة إنتاج ومجموعة أرشيف مع بعض. ده اسمه إيه؟

- A. Load balancing
- B. Cloning
- C. Replication factor
- D. Search groups

<details>
<summary>الإجابة والشرح</summary>

**B** — النسخ الكامل لأكتر من مجموعة = cloning. التوزيع بيقسم البيانات، النسخ بيكررها.

</details>

## فخاخ الامتحان

- ⚠️ من غير autoLB، كل الـ forwarders ممكن تلزق في indexer واحد وتعمل hotspot.
- ⚠️ useACK بيأكد الاستلام على مستوى الشبكة، مش إن البيانات اتفهرست واتخزنت نهائيًا.

## المصادر

- [Consolidate data from multiple hosts](https://help.splunk.com/en/data-management/forward-data/universal-forwarder-manual/10.4/forward-data/consolidate-data-from-multiple-hosts) — Splunk Help (official)
- [Data collection architecture](https://lantern.splunk.com/@api/deki/pages/5820/pdf/Data%2bcollection%2barchitecture.pdf?stylesheet=default&mt-language=ES) — Splunk Lantern (official)

---

[⬅ 9. Getting Data In – Staging](/splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [11. Forwarder Management ➡](/splunk-enterprise-admin/chapters-ar/11-forwarder-management/) · [🌐 English version](/splunk-enterprise-admin/chapters/10-configuring-forwarders/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/11-forwarder-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>11. Forwarder Management</strong></a><a href="/splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>9. Getting Data In – Staging</strong></a></div>
