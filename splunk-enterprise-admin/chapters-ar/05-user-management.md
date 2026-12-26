---
layout: page
title: "5. Splunk User Management"
permalink: /splunk-enterprise-admin/chapters-ar/05-user-management/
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


## المستخدمين والـ Roles والصلاحيات

[🌐 English version](/splunk-enterprise-admin/chapters/05-user-management/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 7 Splunk User Management

الصلاحيات في Splunk مبنية على roles، وكل role مجموعة capabilities وحدود بحث وindexes مسموحة. المستخدم بيورث صلاحيات كل الـ roles اللي واخدها.

## الشرح المفصّل

الصلاحيات في Splunk مبنية على roles: كل role مجموعة capabilities (يقدر يعمل إيه) وحدود بحث (قد إيه) وindexes مسموحة (يشوف إيه). المستخدم بياخد مجموع صلاحيات كل الـ roles بتاعته، والـ roles تقدر تورث من بعضها.

**ليه الموضوع ده مهم:** الامتحان بيختبر إنك تعرف تدي أقل صلاحيات لازمة من غير ما تكسر شغل الناس. وأشهر فخ: مستخدم مش شايف بيانات لأن الـ index مش في srchIndexesAllowed، من غير أي رسالة خطأ.

### بيشتغل إزاي خطوة بخطوة

1. عرّف role مخصصة وارثة من role أساسية (user أو power) بدل ما تبني من الصفر.
2. ضيف capabilities اللازمة بس، زي schedule_search أو edit_own_objects.
3. حدد srchIndexesAllowed (المسموح) وsrchIndexesDefault (اللي بيتفتش افتراضيًا).
4. ظبط حدود البحث زي srchJobsQuota ومساحة الـ dispatch.
5. اربط المستخدمين بالـ role، وجرّب بحساب تجريبي قبل ما تعمم.

## رسمة توضيحية: من المستخدم للصلاحيات

```mermaid
flowchart LR
    USER["User"] --> R1["role: user"]
    USER --> R2["role: soc_analyst<br/>importRoles = user"]
    R1 --> PERMS["الصلاحيات = مجموع الكل"]
    R2 --> PERMS
    PERMS --> CAP["capabilities<br/>يعمل إيه"]
    PERMS --> LIM["حدود بحث<br/>srchJobsQuota"]
    PERMS --> IDX["srchIndexesAllowed<br/>يشوف إيه"]
```

## نقاط أساسية

- roles جاهزة: admin (كل حاجة)، power (بحث متقدم وknowledge objects)، user (بحث أساسي)، can_delete (حذف الأحداث بـ delete).
- كل role ليها capabilities (زي schedule_search وedit_own_objects) وحدود زي srchJobsQuota ومساحة بحث.
- srchIndexesAllowed: الـ indexes اللي الـ role يقدر يبحث فيها؛ srchIndexesDefault: اللي بتتفتش افتراضيًا.
- الـ role تقدر تورث من role تانية وتضيف عليها، وده الأساس لبناء custom roles.
- إعدادات الـ roles في authorize.conf، والمستخدمين المحليين في etc/passwd (مشفر).
- أول مستخدم admin بيتعمل من user-seed.conf وقت أول تشغيل.

## الـ roles الجاهزة

| Role | يقدر يعمل إيه |
| --- | --- |
| admin | كل حاجة تقريبًا، إدارة النظام والمستخدمين |
| power | بحث متقدم وknowledge objects وجدولة تقارير |
| user | بحث أساسي وحفظ بحثه الخاص |
| can_delete | تشغيل أمر delete لإخفاء أحداث من البحث |

## تفاصيل بيحبها الامتحان

- الصلاحية = capabilities (يعمل إيه) + حدود بحث (قد إيه) + indexes مسموحة (يشوف إيه). التلاتة في authorize.conf.
- srchIndexesAllowed: الـ indexes المسموح البحث فيها. srchIndexesDefault: اللي بيتفتش من غير ما تكتب index= في البحث.
- الـ role بتورث بـ importRoles وبتضيف عليها — دي الطريقة الصح لبناء custom roles بدل النسخ من الصفر.
- المستخدم بياخد مجموع (union) صلاحيات كل الـ roles بتاعته، فإضافة role عمرها ما بتقلل صلاحيات.
- حدود مهمة: srchJobsQuota (عدد وظائف بحث متزامنة)، وsrchDiskQuota (مساحة نتائج البحث على الديسك)، وrtSrchJobsQuota للبحث اللحظي.
- المستخدمين المحليين في etc/passwd مشفرين، وإعدادات الـ roles في authorize.conf — ومتعدلش etc/passwd بإيدك.
- قدرة schedule_search للتقارير المجدولة، وedit_own_objects لتعديل كائناتك، وadmin_all_objects لتعديل كائنات الكل.
- الـ knowledge objects ليها صلاحيات مشاركة: private لصاحبها، أو app لمستخدمي الـ app، أو global للكل — ودي بتتفاعل مع صلاحيات الـ role.

## ملفات الإعدادات

`authorize.conf` · `authentication.conf` · `user-seed.conf`

## أوامر مهمة

```bash
splunk add user <name> -role power -password <pw>
splunk list user
splunk edit user <name> -role admin
```

## أمثلة عملية

### authorize.conf: role مخصصة وارثة

```
[role_soc_analyst]
importRoles = user
srchIndexesAllowed = main;security;network
srchIndexesDefault = security
srchJobsQuota = 5
schedule_search = enabled
```

importRoles بيورّث صلاحيات user ويضيف عليها. srchIndexesAllowed هي المسموح، وDefault هي اللي بيتفتش من غير ما تكتب index=.

### إدارة مستخدمين من الـ CLI

```
splunk add user ahmed -role soc_analyst -password <pw>
splunk list user
splunk edit user ahmed -role power
```

المستخدمين المحليين عايشين في etc/passwd مشفرين، وأول admin بيتعمل من user-seed.conf وقت أول تشغيل.

### SPL: مين بحث في إيه (audit)

```
index=_audit action=search user=*
| stats count as searches by user
| sort - searches

# النتيجة المتوقعة (مثال):
# user    searches
# ahmed   142
# sara    87
```

_audit بيسجل نشاط المستخدمين: دخول، بحث، تعديل كائنات. ده أول مكان تبص فيه في أي تحقيق أمني أو مراجعة صلاحيات.

### حدود بحث واقعية في authorize.conf

```
[role_soc_analyst]
importRoles = user
srchIndexesAllowed = main;security;network
srchIndexesDefault = security
srchJobsQuota = 5
srchDiskQuota = 500
schedule_search = enabled
rtSrchJobsQuota = 0
```

srchJobsQuota يعني 5 وظائف بحث متزامنة كحد أقصى، وsrchDiskQuota مساحة نتائج البحث بالميجا، وrtSrchJobsQuota = 0 بيقفل البحث اللحظي الغالي على الـ role دي.

## لاب عملي: لاب: role محدودة بمستخدم تجريبي

1. من Settings > Roles اعمل role جديدة وارثة من user وسميها lab_role.
2. اديها index واحد بس في Indexes searched by default والمسموح.
3. اعمل مستخدم lab_user بالـ role دي بس.
4. سجّل دخول بـ lab_user واعمل بحث index=* وشوف إيه اللي ظهر وإيه اللي اختفى.
5. ارجع بحساب admin وقارن اللي شفته بصلاحيات الـ role اللي صممتها.

**النتيجة المتوقعة:** تشوف إن غياب الـ index من srchIndexesAllowed بيخفي البيانات بصمت من غير رسالة خطأ — أشهر سبب لشكوى (البحث فاضي).

## أسئلة للتدريب

### 1. مستخدم بيبحث ومش شايف بيانات index معين رغم إنها موجودة. أول حاجة تشيك عليها؟

- A. حجم الـ index
- B. srchIndexesAllowed في الـ role بتاعته
- C. بورت الويب
- D. الترخيص

<details>
<summary>الإجابة والشرح</summary>

**B** — لو الـ index مش في srchIndexesAllowed، البحث بيرجع فاضي من غير خطأ واضح. دي أول محطة في التشخيص.

</details>

### 2. صلاحية can_delete بتسمح بإيه؟

- A. مسح ملفات الـ buckets من الديسك
- B. تشغيل أمر delete اللي بيخفي أحداث من نتائج البحث
- C. مسح مستخدمين
- D. مسح indexes كاملة

<details>
<summary>الإجابة والشرح</summary>

**B** — delete بيخفي الأحداث من البحث (مش بيمسحها فعليًا من الديسك)، وعشان كده صلاحيته منفصلة وحساسة.

</details>

### 3. مستخدم واخد role user وrole power مع بعض. صلاحياته إيه؟

- A. الأقل فيهم
- B. مجموع صلاحيات الاتنين
- C. أول role بس
- D. لازم يختار واحدة وقت الدخول

<details>
<summary>الإجابة والشرح</summary>

**B** — الصلاحيات بتتجمع (union) من كل الـ roles، وده مهم وانت بتصمم أقل صلاحيات لازمة.

</details>

## فخاخ الامتحان

- ⚠️ إعطاء role صلاحية على index مش كفاية لو الـ index مش في srchIndexesAllowed؛ البحث هيرجع فاضي من غير خطأ واضح.
- ⚠️ الـ can_delete مش معناها حذف ملفات: هي صلاحية تشغيل أمر delete اللي بيخفي الأحداث من نتائج البحث.

## المصادر

- [About user authentication](https://help.splunk.com/en/splunk-enterprise/administer/manage-users-and-security/10.6/manage-splunk-platform-users-and-roles/about-user-authentication) — Splunk Help (official)

---

[⬅ 4. Splunk Indexes](/splunk-enterprise-admin/chapters-ar/04-indexes/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [6. Splunk Authentication Management ➡](/splunk-enterprise-admin/chapters-ar/06-authentication-management/) · [🌐 English version](/splunk-enterprise-admin/chapters/05-user-management/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/06-authentication-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>6. Splunk Authentication Management</strong></a><a href="/splunk-enterprise-admin/chapters-ar/04-indexes/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>4. Splunk Indexes</strong></a></div>
