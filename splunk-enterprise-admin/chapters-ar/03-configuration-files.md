---
layout: page
title: "3. Splunk Configuration Files"
permalink: /splunk-enterprise-admin/chapters-ar/03-configuration-files/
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


## ملفات الإعدادات والأسبقية (Precedence)

[🌐 English version](/splunk-enterprise-admin/chapters/03-configuration-files/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 5 Configuration Files precedence and Directory Structure

Splunk كله ملفات .conf: stanzas بين قوسين مربعين وattributes تحتها. أهم مهارة هنا إنك تعرف أنهي نسخة من الإعداد هي اللي شغالة فعلًا لما نفس الإعداد موجود في أكتر من مكان — ودي وظيفة الـ precedence والـ btool.

## الشرح المفصّل

كل سلوك في Splunk متحكم فيه ملفات .conf فيها stanzas وattributes. نفس الإعداد ممكن يوجد في أكتر من مكان، وقواعد الـ precedence (الأسبقية) بتحدد أنهي نسخة تكسب، والـ btool بيوريك النتيجة الفعلية ومصدرها.

**ليه الموضوع ده مهم:** أغلب مشاكل (عدّلت ومفيش حاجة اتغيرت) سببها إن نسخة تانية من الإعداد كسبت. اللي يعرف يقرأ الـ layering ويستخدم btool بيحل في دقائق اللي غيره بيخمن فيه ساعات.

### بيشتغل إزاي خطوة بخطوة

1. Splunk بيقرأ الإعدادات من طبقات: system/default، ثم app default، ثم app local، ثم system/local.
2. الطبقة الأقوى بتكسب: etc/system/local أعلى حاجة، ومتعدلش أبدًا في default.
3. بين الـ apps، الترتيب الأبجدي لاسم الـ app بيحسم التعارض في سياق الـ app.
4. شغّل splunk btool <conf> list --debug عشان تشوف القيمة الفعالة والملف اللي جت منه.
5. بعض التعديلات محتاجة restart، وبعضها بيتلقط بـ debug/refresh — اعرف الفرق لكل ملف.

## رسمة توضيحية: طبقات الإعدادات والأسبقية

```mermaid
flowchart TD
    A["etc/system/local<br/>الأقوى — بيكسب الكل"] --> B["etc/apps/&lt;app&gt;/local<br/>تعديلاتك في الـ app"]
    B --> C["etc/apps/&lt;app&gt;/default<br/>جاي مع الـ app — متعدلش فيه"]
    C --> D["etc/system/default<br/>افتراضيات Splunk — الأضعف"]
    A -.-> BTOOL["splunk btool &lt;conf&gt; list --debug<br/>القيمة الفعالة ومصدرها"]
```

## نقاط أساسية

- متعدلش أبدًا في ملفات default؛ تعديلاتك دايمًا في local عشان متضيعش مع التحديثات.
- الأسبقية من الأقوى للأضعف: etc/system/local، بعدين etc/apps/<app>/local، بعدين etc/apps/<app>/default، وأخيرًا etc/system/default.
- بين الـ apps وبعضها، الترتيب الأبجدي لاسم الـ app بيحسم (الأول أبجديًا يكسب في سياق الـ app).
- كل ملف .conf ليه spec file بيشرح كل attribute: اسم الملف + .spec في etc/system/README.
- بعض التعديلات محتاجة restart، وبعضها بيتلقط بـ debug/refresh أو إعادة تحميل من الواجهة.
- الـ btool بيوريك القيمة الفعالة ومصدرها بالظبط، وهو أول أداة في أي troubleshooting للإعدادات.

## أهم ملفات الإعدادات

| الملف | مسؤول عن |
| --- | --- |
| inputs.conf | المدخلات: monitor وnetwork وscripted وHEC |
| outputs.conf | الـ forwarder يبعت فين وإزاي |
| props.conf | parsing حسب الـ sourcetype: تقطيع ووقت وSEDCMD |
| transforms.conf | تعريفات التحويل: REGEX وDEST_KEY وFORMAT |
| indexes.conf | تعريف الـ indexes والـ retention |
| server.conf | إعدادات عامة: clustering وlicense وqueues وSSL |
| authorize.conf | الـ roles والصلاحيات والحدود |
| authentication.conf | مصدر الهوية: LDAP/SAML/RADIUS |
| distsearch.conf | الـ search peers والمجموعات |
| serverclass.conf | مين يستلم أنهي deployment app |
| deploymentclient.conf | الـ client يعرف الـ Deployment Server منين |
| limits.conf | حدود الأداء زي maxKBps |
| web.conf | واجهة الويب وبورتها |

## تفاصيل بيحبها الامتحان

- الأسبقية في سياق النظام (من الأقوى): etc/system/local ← etc/apps/<app>/local ← etc/apps/<app>/default ← etc/system/default.
- في سياق المستخدم والـ app، مجلد etc/users/<user>/<app>/local هو الأقوى لإعدادات الـ knowledge objects الخاصة بالمستخدم.
- بين الـ apps وبعضها في نفس الطبقة، الترتيب الأبجدي لاسم الـ app بيحسم: الأول أبجديًا بيكسب.
- متعدلش أبدًا في default: التحديث بيستبدله. تعديلاتك دايمًا في local.
- كل ملف .conf ليه spec file في etc/system/README/<name>.conf.spec بيشرح كل attribute وقيمه الافتراضية — مرجعك الأول.
- الـ btool بيقرأ الإعدادات من الديسك زي ما Splunk هيشوفها: splunk btool <conf> list --debug، وsplunk btool check بيتحقق من سلامة الصياغة.
- مش كل تعديل محتاج restart: بعض الإعدادات بتتلقط بـ debug/refresh (https://localhost:8089/debug/refresh) وبعضها لازم restart كامل — اعرف الفرق لكل ملف.
- الـ stanza الافتراضية [default] في ملفات كتير بتحدد قيم تسري على كل الـ stanzas اللي بعدها ما لم تتغطى.

## ملفات الإعدادات

`props.conf` · `inputs.conf` · `outputs.conf` · `server.conf` · `authorize.conf`

## أوامر مهمة

```bash
splunk btool props list --debug
splunk btool inputs list monitor --debug
splunk btool check
splunk show config props
```

## أمثلة عملية

### شكل أي ملف .conf

```
# inputs.conf
[monitor:///var/log/app.log]
index = main
sourcetype = app_log
disabled = false
```

Stanza بين قوسين مربعين، وتحتة attributes بصيغة key = value. كل ملف ليه spec بيشرح كل attribute في etc/system/README/<file>.conf.spec.

### الـ btool: القيمة الفعالة جت منين؟

```
splunk btool props list app_log --debug
splunk btool inputs list monitor --debug
splunk btool check
```

--debug هي الكلمة السحرية: بتوريك اسم الملف اللي كسب لكل إعداد. من غيرها بتشوف القيمة بس.

### ترتيب الأسبقية (الأقوى فوق)

```
etc/system/local          ← بيكسب الكل
etc/apps/<app>/local      ← تعديلاتك في الـ app
etc/apps/<app>/default    ← جاي مع الـ app
etc/system/default        ← افتراضيات Splunk
```

بين الـ apps وبعضها، الأول أبجديًا بيكسب في سياق الـ app. ومتعدلش أبدًا في أي default.

### شكل مخرجات btool --debug فعليًا

```
$ splunk btool props list app_log --debug
/opt/splunk/etc/system/local/props.conf    TZ = UTC
/opt/splunk/etc/apps/lab_app/local/props.conf  SHOULD_LINEMERGE = false
/opt/splunk/etc/system/default/props.conf  TRUNCATE = 10000
```

كل سطر بيقولك القيمة الفعالة والملف اللي كسب بيها. لو TZ جاية من system/local وانت معدلها في الـ app، عرفت فورًا ليه تعديلك مش شغال.

### الـ [default] stanza: قيم تسري على الكل

```
# inputs.conf
[default]
host = web-server-01
index = web

[monitor:///var/log/nginx/access.log]
sourcetype = nginx:access

[monitor:///var/log/nginx/error.log]
sourcetype = nginx:error
index = web_errors
```

الـ stanza التانية ورثت host وindex من default، والتالتة ورثت host بس وغطّت index. ده بيقلل التكرار وغلطات النسخ.

## لاب عملي: لاب: اثبت الأسبقية بنفسك

1. اعمل app تجريبية من الويب (Apps > Create app) اسمها lab_app.
2. في etc/apps/lab_app/local/props.conf حط stanza لسورستايب تجريبي فيه TZ = Africa/Cairo.
3. في etc/system/local/props.conf حط نفس الـ stanza بـ TZ = UTC.
4. شغّل splunk btool props list <sourcetype> --debug وشوف أنهي قيمة كسبت ومن أنهي ملف.
5. امسح إعداد system/local وكرر الـ btool واتأكد إن قيمة الـ app بقت هي الفعالة.

**النتيجة المتوقعة:** تشوف بعينك إن system/local بيكسب الـ app، وإن الـ btool --debug بيقولك المصدر بالظبط — دي مهارة troubleshooting أساسية في الامتحان والشغل.

## أسئلة للتدريب

### 1. نفس الإعداد موجود في system/local وفي app/local بقيم مختلفة. أنهي يكسب؟

- A. app/local
- B. system/local
- C. الأحدث تعديلًا
- D. Splunk بيجمعهم

<details>
<summary>الإجابة والشرح</summary>

**B** — etc/system/local هي الطبقة الأقوى وبتكسب أي app. عشان كده إعداد في app (مش شغال) أول مكان تدور فيه هو system/local.

</details>

### 2. عدّلت ملف في etc/apps/myapp/default وبعد تحديث الـ app تعديلك اختفى. ليه؟

- A. لأن الـ default بيتمسح مع كل restart
- B. لأن التحديث بيستبدل default، والتعديلات مكانها local
- C. لأن الـ app محتاجة صلاحيات admin
- D. لأن الملف كان مقفول

<details>
<summary>الإجابة والشرح</summary>

**B** — القاعدة الذهبية: متعدلش في default أبدًا. تعديلاتك دايمًا في local عشان تعيش بعد التحديثات.

</details>

### 3. عايز تعرف القيمة الفعالة لإعداد والمصدر اللي جت منه. تستخدم إيه؟

- A. splunk list index
- B. splunk btool <conf> list --debug
- C. splunk status
- D. بحث في _internal

<details>
<summary>الإجابة والشرح</summary>

**B** — الـ btool --debug بيوريك كل attribute والملف اللي كسب بيه، وهو أول أداة في أي مشكلة إعدادات.

</details>

## فخاخ الامتحان

- ⚠️ etc/system/local بيكسب أي app، فلو إعداد في app مش شغال، دور عليه الأول في system/local.
- ⚠️ الـ btool من غير --debug بيوريك القيمة بس؛ بـ --debug بيوريك الملف اللي جت منه، وهو ده المهم.

## المصادر

- [Configuration parameters and the data pipeline](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/administer-splunk-enterprise-with-configuration-files/configuration-parameters-and-the-data-pipeline) — Splunk Help (official)

---

[⬅ 2. License Management](/splunk-enterprise-admin/chapters-ar/02-license-management/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [4. Splunk Indexes ➡](/splunk-enterprise-admin/chapters-ar/04-indexes/) · [🌐 English version](/splunk-enterprise-admin/chapters/03-configuration-files/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/04-indexes/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>4. Splunk Indexes</strong></a><a href="/splunk-enterprise-admin/chapters-ar/02-license-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>2. License Management</strong></a></div>
