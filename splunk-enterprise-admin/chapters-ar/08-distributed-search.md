---
layout: page
title: "8. Distributed Search"
permalink: /splunk-enterprise-admin/chapters-ar/08-distributed-search/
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


## البحث الموزع وSearch Head Clustering

[🌐 English version](/splunk-enterprise-admin/chapters/08-distributed-search/)

> **وزن الموضوع في الامتحان:** 10%
>
> في الكورس: Section 8 + Section 13 (distributed labs) + تثبيت نظري

تاني سيكشن تقيل (10%). لما البيانات تكبر، الـ Search Head بيوزع البحث على indexers كتير (search peers) ويجمع النتائج. ولما المستخدمين يكبروا، الـ Search Head Clustering بيوزع الحمل وبيشارك الإعدادات بين أكتر من Search Head.

## الشرح المفصّل

لما البيانات والمستخدمين يكبروا، البحث بيبقى موزع: Search Head يبعت البحث لـ indexer peers كتير، كل واحد يبحث في بياناته، والنتائج تتجمع عند الـ SH. وSearch Head Clustering بيشارك الإعدادات والـ knowledge objects بين أكتر من SH.

**ليه الموضوع ده مهم:** 10% من الامتحان. الخلط بين SHC (للمستخدمين والإعدادات) وIndexer Clustering (لنسخ البيانات) من أشهر الفخاخ، وفهم التوزيع بيشرح ليه بحث سريع وبحث تاني بطيء.

### بيشتغل إزاي خطوة بخطوة

1. المستخدم يكتب بحث على الـ Search Head.
2. الـ SH يبعت البحث لكل search peer معرف في distsearch.conf (أو search group محددة).
3. كل peer ينفذ البحث على الـ buckets المحلية عنده ويرجع النتائج الجزئية.
4. الـ SH يجمع ويرتب ويعمل التجميعات النهائية ويعرض النتيجة.
5. في SHC: الـ captain بينسق الشغل، والـ deployer بيوزع الـ apps على الأعضاء.
6. التوسع: indexers أكتر لسرعة بحث وفهرسة، وSHs أكتر لمستخدمين متزامنين.

## رسمة توضيحية: البحث الموزع

```mermaid
flowchart LR
    USER["User"] -->|SPL| SH["Search Head<br/>تجميع وترتيب"]
    SH -->|search| P1["Indexer Peer 1"]
    SH -->|search| P2["Indexer Peer 2"]
    SH -->|search| P3["Indexer Peer 3"]
    P1 -.->|results| SH
    P2 -.->|results| SH
    P3 -.->|results| SH
```

## نقاط أساسية

- في Distributed Search: الـ SH يبعت البحث لكل peer، كل peer يبحث في بياناته المحلية، والنتائج ترجع تتجمع وتترتب عند الـ SH.
- الـ peers بيتعرفوا في distsearch.conf أو من Settings > Distributed Search، وممكن يتجمعوا في search groups.
- Search Head Cluster: مجموعة SHs بتشارك الـ knowledge objects والإعدادات، وليها captain بينسق الشغل وdeployer بيوزع الـ apps.
- Indexer Cluster مختلف: ده لنسخ البيانات (replication factor وsearch factor) وبيديره Cluster Manager.
- التوسع الأفقي: indexers أكتر = بحث وفهرسة أسرع؛ SHs أكتر = مستخدمين وبحث متزامن أكتر.
- الاتصال بين الـ SH والـ peers بيتم على بورت الإدارة 8089 وبيحتاج ثقة/مصادقة متبادلة.

## Search Head Cluster مقابل Indexer Cluster

|  | SHC | Indexer Cluster |
| --- | --- | --- |
| بيكبر إيه | عدد المستخدمين والبحث المتزامن | حماية البيانات وسرعة الفهرسة/البحث |
| بيشارك إيه | إعدادات وknowledge objects | نسخ من الـ buckets |
| المدير | Captain + Deployer | Cluster Manager |
| مفاهيم مفتاحية | captain, deployer, KV Store | replication factor, search factor |

## تفاصيل بيحبها الامتحان

- البحث بيتنفذ على كل search peer في بياناته المحلية، والـ Search Head بيجمع ويرتب ويعمل التجميعات النهائية.
- الـ peers بيتعرفوا في distsearch.conf أو من Settings > Distributed search، وممكن يتجمعوا في search groups عشان بحث معين يروح لمجموعة معينة.
- الاتصال بين الـ SH والـ peers على بورت الإدارة 8089 وبيحتاج مصادقة متبادلة (pass4SymmKey أو شهادات).
- Indexer Clustering: replication factor (RF) عدد نسخ البيانات، وsearch factor (SF) عدد النسخ القابلة للبحث فورًا. المعتاد RF=3 وSF=2.
- Search Head Cluster بيحتاج 3 أعضاء على الأقل عمليًا، وليه captain بينسق الشغل وdeployer بيوزع الـ apps والإعدادات.
- الـ Deployment Server مش بيوزع على أعضاء أي cluster — SHC ليه deployer والـ indexer cluster ليه Cluster Manager.
- غياب peer وقت البحث = نتائج ناقصة مع تحذير، مش بحث واقف تمامًا.
- أمر الحالة: splunk show shcluster-status للـ SHC، وsplunk show cluster-status للـ indexer cluster.

## ملفات الإعدادات

`distsearch.conf` · `server.conf [shclustering]` · `server.conf [clustering]`

## أوامر مهمة

```bash
splunk add search-server <peer>:8089 -remoteUsername admin -remotePassword <pw>
splunk list search-server
splunk show shcluster-status
```

## أمثلة عملية

### تعريف search peer

```
splunk add search-server indexer1:8089 \
  -remoteUsername admin -remotePassword <pw>
splunk list search-server
```

الـ peers بيتعرفوا في distsearch.conf، والاتصال على بورت الإدارة 8089. ممكن تجمعهم في search groups لبحث مخصص.

### SHC مقابل Indexer Cluster — متلخبطش

```
Search Head Cluster : مستخدمين + إعدادات وknowledge objects
                      captain بينسق، deployer بيوزع apps
Indexer Cluster     : نسخ البيانات نفسها (replication)
                      Cluster Manager، RF وSF
```

ده الفخ الكلاسيكي. الأول بيكبر عدد المستخدمين، التاني بيحمي البيانات من ضياع indexer.

### SPL: حالة الـ search peers

```
| rest /services/search/distributed/peers
| table title, status, replicationStatus

# النتيجة المتوقعة (مثال):
# title          status   replicationStatus
# idx1:8089      Up       Successful
# idx2:8089      Up       Successful
# idx3:8089      Down     -
```

peer واقع يعني نتائج ناقصة مع تحذير، مش بحث واقف. الرقم ده لازم يبقى في أي dashboard مراقبة للبيئة الموزعة.

### RF وSF بالأرقام

```
Indexer Cluster: 4 indexers، RF=3، SF=2

كل bucket ليه 3 نسخ على 3 indexers مختلفة
منهم نسختين قابلتين للبحث فورًا (searchable)

وقع indexer واحد:
  ← النسخ لسه موجودة، البحث شغال
  ← الـ Cluster Manager يعيد النسخ لاستعادة RF
وقع اتنين في نفس الوقت:
  ← بعض الـ buckets ممكن تبقى غير قابلة للبحث مؤقتًا
```

RF بيحمي البيانات من الضياع، وSF بيحمي البحث من التوقف. الخلط بينهم أو بينهم وبين SHC فخ امتحان مضمون.

## لاب عملي: لاب: بحث موزع فعلي

1. شغّل indexer تاني في اللاب (VM تانية أو نفس الجهاز ببورتات مختلفة لو مضطر).
2. من الـ Search Head عرّفه كـ search peer من Settings > Distributed search > Search peers.
3. ابعت بيانات لكل indexer في index بنفس الاسم.
4. اعمل بحث واسع وافتح Job Inspector وبص على توزيع الشغل على الـ peers.
5. اقفل peer واحد وكرر البحث ولاحظ التحذير والنتيجة الناقصة.

**النتيجة المتوقعة:** تشوف البحث بيتوزع والنتائج بتتجمع عند الـ SH، وتفهم إن غياب peer يعني نتائج ناقصة مش بحث واقف.

## أسئلة للتدريب

### 1. في distributed search، البحث بيتنفذ فعليًا فين؟

- A. على الـ Search Head بس
- B. على كل indexer peer في بياناته المحلية، والنتائج تتجمع عند الـ SH
- C. على الـ Deployment Server
- D. على الـ forwarder

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ SH يوزع ويجمع ويرتب؛ الشغل التقيل على الـ peers جنب بياناتهم.

</details>

### 2. عندك مستخدمين كتير والبحث بيبطأ من الزحمة. الحل؟

- A. Indexer Clustering
- B. Search Head Clustering
- C. رفع maxKBps
- D. License pool أكبر

<details>
<summary>الإجابة والشرح</summary>

**B** — زحمة مستخدمين = SHC. نسخ البيانات وحمايتها = Indexer Cluster. متبدلهمش.

</details>

### 3. مين بيوزع الـ apps على أعضاء Search Head Cluster؟

- A. Deployment Server
- B. Deployer
- C. Cluster Manager
- D. License Manager

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ deployer للـ SHC، والـ Cluster Manager للـ indexer cluster، والـ Deployment Server للـ forwarders.

</details>

## فخاخ الامتحان

- ⚠️ خلط الـ Search Head Clustering بالـ Indexer Clustering فخ كلاسيكي: الأول للمستخدمين والإعدادات، والتاني لنسخ البيانات.
- ⚠️ الـ deployer هو اللي بيوزع apps على أعضاء SHC، مش الـ Deployment Server.

## المصادر

- [About distributed search](https://help.splunk.com/en/splunk-enterprise/administer/distributed-search/9.4) — Splunk Help (official)
- [About search head clustering](https://help.splunk.com/en/splunk-enterprise/administer/distributed-search/9.4/overview-of-search-head-clustering/about-search-head-clustering) — Splunk Help (official)

---

[⬅ 7. Getting Data In](/splunk-enterprise-admin/chapters-ar/07-getting-data-in/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [9. Getting Data In – Staging ➡](/splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/) · [🌐 English version](/splunk-enterprise-admin/chapters/08-distributed-search/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>9. Getting Data In – Staging</strong></a><a href="/splunk-enterprise-admin/chapters-ar/07-getting-data-in/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>7. Getting Data In</strong></a></div>
