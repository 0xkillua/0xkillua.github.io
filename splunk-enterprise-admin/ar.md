---
layout: page
title: "Splunk Enterprise Admin — النسخة العربية"
permalink: /splunk-enterprise-admin/ar/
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


[🌐 English version](/splunk-enterprise-admin/)

نوت بوك مذاكرة لشهادة **Splunk Enterprise Certified Administrator**: شرح مفصّل بالعربي مع المصطلحات التقنية بالإنجليزية زي ما بتظهر في الامتحان، ورسومات توضيحية، وأمثلة عملية، ولاب لكل فصل، وأسئلة تدريبية بإجابات مشروحة، وفخاخ الامتحان. النسخة الإنجليزية الكاملة في [`README.md`](/splunk-enterprise-admin/) ومجلد [`chapters/`](/splunk-enterprise-admin/).

## إزاي تذاكر منها

- كل فصل ملف مستقل في مجلد [`chapters-ar/`](/splunk-enterprise-admin/ar/)، مرتب بترتيب مواضيع الامتحان (exam blueprint).
- ابدأ بالشرح والرسمة، بعدين الأمثلة، وطبّق اللاب بإيدك على هوم لاب قبل ما تحل الأسئلة.
- الأسئلة إجاباتها مخفية في قسم قابل للطي — حل الأول، وبعدين افتح الإجابة واقرأ الشرح حتى لو إجابتك صح.
- الرسومات بصيغة [Mermaid](https://mermaid.js.org/) وبتظهر مرسومة على GitHub على طول من غير ملفات صور.
- أتقل 3 مواضيع في الامتحان (10% لكل واحد): **Indexes** و**Distributed Search** و**Forwarder Management** — اديهم وقت زيادة.

## الفصول

| # | الفصل | Chapter | وزن الامتحان |
| --- | --- | --- | --- |
| 1 | [أساسيات إدارة Splunk والمكونات](/splunk-enterprise-admin/chapters-ar/01-admin-basics/) | Splunk Admin Basics | 5% |
| 2 | [إدارة التراخيص وحجم البيانات](/splunk-enterprise-admin/chapters-ar/02-license-management/) | License Management | 5% |
| 3 | [ملفات الإعدادات والأسبقية (Precedence)](/splunk-enterprise-admin/chapters-ar/03-configuration-files/) | Splunk Configuration Files | 5% |
| 4 | [الـ Indexes والـ Buckets والـ Retention](/splunk-enterprise-admin/chapters-ar/04-indexes/) | Splunk Indexes | 10% |
| 5 | [المستخدمين والـ Roles والصلاحيات](/splunk-enterprise-admin/chapters-ar/05-user-management/) | Splunk User Management | 5% |
| 6 | [المصادقة: LDAP وSAML وMFA](/splunk-enterprise-admin/chapters-ar/06-authentication-management/) | Splunk Authentication Management | 5% |
| 7 | [إدخال البيانات وأنواع الـ Forwarders](/splunk-enterprise-admin/chapters-ar/07-getting-data-in/) | Getting Data In | 5% |
| 8 | [البحث الموزع وSearch Head Clustering](/splunk-enterprise-admin/chapters-ar/08-distributed-search/) | Distributed Search | 10% |
| 9 | [مراحل معالجة البيانات الثلاثة](/splunk-enterprise-admin/chapters-ar/09-getting-data-in-staging/) | Getting Data In – Staging | 5% |
| 10 | [إعداد الـ Forwarders والـ outputs.conf](/splunk-enterprise-admin/chapters-ar/10-configuring-forwarders/) | Configuring Forwarders | 5% |
| 11 | [إدارة الـ Forwarders بالـ Deployment Server](/splunk-enterprise-admin/chapters-ar/11-forwarder-management/) | Forwarder Management | 10% |
| 12 | [مراقبة الملفات والمجلدات](/splunk-enterprise-admin/chapters-ar/12-monitor-inputs/) | Monitor Inputs | 5% |
| 13 | [مدخلات الشبكة والسكربتات](/splunk-enterprise-admin/chapters-ar/13-network-scripted-inputs/) | Network and Scripted Inputs | 5% |
| 14 | [المدخلات بدون Agent: WMI وHEC](/splunk-enterprise-admin/chapters-ar/14-agentless-inputs/) | Agentless Inputs | 5% |
| 15 | [ضبط أداء المدخلات والـ Queues](/splunk-enterprise-admin/chapters-ar/15-fine-tuning-inputs/) | Fine Tuning Inputs | 5% |
| 16 | [مرحلة الـ Parsing: تقطيع الأحداث والوقت](/splunk-enterprise-admin/chapters-ar/16-parsing-phase/) | Parsing Phase and Data | 5% |
| 17 | [تعديل البيانات الخام: Masking وFiltering وRouting](/splunk-enterprise-admin/chapters-ar/17-manipulating-raw-data/) | Manipulating Raw Data | 5% |

## ملحوظات

- الشرح والأمثلة والأسئلة مكتوبة خصيصًا للنوت بوك دي، ومبنية على مفاهيم التوثيق الرسمي لـ Splunk، والمصادر الرسمية مربوطة تحت كل فصل.
- شهادة **Splunk Core Certified Power User** متطلب سابق قبل حجز امتحان الـ Administrator.

</div>
