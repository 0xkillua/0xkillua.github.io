---
layout: page
title: "6. Splunk Authentication Management"
permalink: /splunk-enterprise-admin/chapters-ar/06-authentication-management/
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


## المصادقة: LDAP وSAML وMFA

[🌐 English version](/splunk-enterprise-admin/chapters/06-authentication-management/)

> **وزن الموضوع في الامتحان:** 5%
>
> في الكورس: Section 7 (LDAP lab) + قراية إضافية لـ SAML وMFA

Splunk يقدر يعتمد على مصدر خارجي للهوية بدل مستخدمين محليين: LDAP/Active Directory، أو SAML للـ SSO، أو RADIUS وسكربتات. الفكرة الثابتة: المصدر الخارجي يثبت مين انت، وSplunk يربط مجموعاتك بـ roles.

## الشرح المفصّل

بدل مستخدمين محليين، Splunk يقدر يعتمد على مصدر هوية خارجي: LDAP/Active Directory، أو SAML للـ SSO، أو RADIUS. المصدر الخارجي يثبت مين انت، وSplunk يربط مجموعاتك بـ roles عشان يحدد صلاحياتك، وMFA بيضيف خطوة تحقق تانية.

**ليه الموضوع ده مهم:** في أي بيئة حقيقية، إدارة آلاف المستخدمين محليًا مش عملية. الامتحان بيركز على فكرة group mapping: تسجيل دخول ناجح من غير ربط مجموعات = مستخدم بلا صلاحيات.

### بيشتغل إزاي خطوة بخطوة

1. ظبط authType في authentication.conf على الطريقة المطلوبة (LDAP أو SAML...).
2. في LDAP: Splunk بيتصل بـ bind DN ويدور على المستخدم ويتحقق من كلمة السر عند الـ directory.
3. مجموعات الـ LDAP بتتربط بـ Splunk roles (group mapping) فتتحدد الصلاحيات.
4. في SAML: المستخدم بيتحول للـ Identity Provider ويرجع بـ assertion فيه attributes وroles.
5. فعّل MFA فوق المصادقة الأساسية لخطوة تحقق إضافية.
6. خلي دايمًا admin محلي للطوارئ لو المصدر الخارجي وقع.

## رسمة توضيحية: المصادقة الخارجية وربط المجموعات

```mermaid
flowchart LR
    USER["User"] --> AUTH{"مصدر الهوية"}
    AUTH --> LDAP["LDAP / AD<br/>bind DN + تحقق"]
    AUTH --> SAML["SAML IdP<br/>SSO assertion"]
    LDAP --> MAP["group mapping<br/>مجموعات ← roles"]
    SAML --> MAP
    MAP --> ROLES["Splunk roles<br/>الصلاحيات الفعلية"]
    MFA["MFA<br/>خطوة تحقق تانية"] -.-> AUTH
    LOCAL["admin محلي<br/>للطوارئ"] -.-> ROLES
```

## نقاط أساسية

- الـ native authentication هو الافتراضي؛ التبديل بيتم من authentication.conf بـ authType.
- في LDAP: Splunk بيتصل بـ bind DN، يدور على المستخدم، وبعدين يربط LDAP groups بـ Splunk roles (group mapping).
- SAML بيخلي Splunk يعتمد على Identity Provider خارجي (SSO) وبيستلم attributes زي الـ roles.
- MFA بيتفعل فوق المصادقة الأساسية (زي Duo أو RSA) وبيضيف خطوة تحقق تانية.
- الـ authentication tokens بتستخدم للوصول البرمجي للـ REST API من غير باسورد.
- حتى مع مصدر خارجي، بيبقى فيه admin محلي للطوارئ غالبًا.

## طرق المصادقة

| الطريقة | الفكرة | ملحوظة |
| --- | --- | --- |
| Native | مستخدمين محليين في etc/passwd | الافتراضي |
| LDAP | التحقق عند Active Directory/LDAP | group mapping للصلاحيات |
| SAML | SSO عبر Identity Provider | assertion فيه attributes |
| RADIUS | خادم RADIUS للتحقق | شائع مع MFA |
| Scripted | سكربت مخصص للتحقق | للحالات الخاصة |

## تفاصيل بيحبها الامتحان

- التبديل من authentication.conf: authType = Native (افتراضي) أو LDAP أو SAML أو RADIUS أو Scripted.
- LDAP: Splunk بيتصل بـ bindDN يدور على المستخدم، يتحقق من كلمة السر عند الـ directory، وبعدين يربط مجموعات LDAP بـ Splunk roles (group mapping).
- بورتات LDAP: ‏389 عادي و636 بـ SSL. والإعدادات التفصيلية (userBaseDN وgroupBaseDN وفلاتر البحث) في authentication.conf.
- SAML: المستخدم بيتحول للـ Identity Provider ويرجع بـ assertion؛ الـ attributes اللي راجعة (زي المجموعات) بتتربط بالـ roles.
- MFA طبقة فوق المصادقة الأساسية (Duo أو RSA SecurID) وبتضيف خطوة تحقق تانية بعد كلمة السر.
- Authentication tokens للوصول البرمجي للـ REST API من غير كلمة سر، وليها مدة صلاحية وبتتدار من Settings > Tokens.
- حتى مع مصدر خارجي، احتفظ بـ admin محلي للطوارئ — لو الـ directory وقع وكل الحسابات خارجية محدش هيدخل يصلح.
- تغييرات المصادقة بتتلقط بـ splunk reload auth من غير restart كامل في أغلب الحالات.

## ملفات الإعدادات

`authentication.conf` · `authorize.conf` · `server.conf [sslConfig]`

## أوامر مهمة

```bash
splunk reload auth
splunk list user
curl -k https://localhost:8089/services/authentication/users
```

## أمثلة عملية

### authentication.conf: تبديل مصدر الهوية

```
[authentication]
authType = LDAP

[LDAP]
host = ad.company.local
port = 389
bindDN = cn=splunk,ou=service,dc=company,dc=local
userBaseDN = ou=users,dc=company,dc=local
groupBaseDN = ou=groups,dc=company,dc=local
```

Splunk بيتصل بـ bind DN، يدور على المستخدم، يتحقق من كلمة السر عند الـ directory، وبعدين يربط مجموعاته بـ roles.

### الفكرة الثابتة في كل الطرق

```
LDAP / SAML / RADIUS  →  يثبت انت مين (authentication)
group mapping         →  يحدد صلاحياتك (roles)
MFA                   →  خطوة تحقق تانية فوق الكل
```

تسجيل دخول ناجح من غير group mapping = مستخدم داخل بس بلا صلاحيات تقريبًا. دي جملة الامتحان.

### SAML: من assertion لصلاحيات

```
المستخدم يفتح Splunk Web (8000)
   ↓ تحويل للـ Identity Provider
يسجل دخول هناك (وكلمة السر مش عند Splunk أصلًا)
   ↓ IdP يرجّع SAML assertion فيه:
     nameID = ahmed@company.local
     groups = soc-team, all-staff
   ↓ Splunk يربط groups بـ roles:
     soc-team → role_soc_analyst
```

نفس فكرة LDAP بالظبط: الهوية بره، والصلاحيات بالـ mapping جوه. لو الـ assertion رجع من غير groups، المستخدم يدخل بلا صلاحيات تقريبًا.

### Authentication token للـ API

```
# إنشاء token (كمشرف، من الإعدادات أو REST)
curl -k -u admin:<pw> https://localhost:8089/services/authorization/tokens \
  -d name=ahmed -d audience=automation -d expires_on=+30d

# استخدامه بعد كده من غير كلمة سر:
curl -k -H "Authorization: Bearer <token>" \
  https://localhost:8089/services/server/info
```

الـ token ليه مدة صلاحية وaudience بيحدد استخداماته، وبيتلغي من Settings > Tokens. ده الطريق الصح للأتمتة بدل تخزين كلمات سر في سكربتات.

## لاب عملي: لاب: ارسم خطة ربط LDAP (أو نفذها لو عندك AD)

1. لو عندك AD أو OpenLDAP في اللاب: من Settings > Authentication methods اختر LDAP واملأ بيانات الاتصال والـ bind DN.
2. اعمل group mapping: مجموعة واحدة تتربط بـ role واحدة (مثلًا soc_analyst).
3. جرّب تسجيل دخول بمستخدم من المجموعة واتأكد من صلاحياته فعليًا ببحث.
4. لو معندكش directory: اقرأ authentication.conf.spec وحدد الخطوات بالترتيب والبيانات اللي هتحتاجها من فريق الـ AD.
5. في الحالتين: اتأكد إن فيه admin محلي شغال للطوارئ.

**النتيجة المتوقعة:** تفهم إن الربط مرحلتين: إثبات هوية بره Splunk، وصلاحيات جوه Splunk بالـ mapping — وإن SAML نفس الفكرة بس SSO عبر Identity Provider.

## أسئلة للتدريب

### 1. مستخدم LDAP بيسجل دخول بنجاح بس مش شايف أي حاجة. السبب الأرجح؟

- A. كلمة السر غلط
- B. مجموعاته مش مربوطة بـ roles (group mapping ناقص)
- C. بورت 8000 مقفول
- D. الترخيص خلص

<details>
<summary>الإجابة والشرح</summary>

**B** — الدخول نجح يعني الهوية اتثبتت، لكن الصلاحيات بتيجي من ربط المجموعات بالـ roles. من غير mapping المستخدم شبه عريان.

</details>

### 2. الـ SAML في Splunk بيستخدم لإيه أساسًا؟

- A. تشفير بيانات الـ forwarders
- B. تسجيل دخول موحد SSO عبر Identity Provider خارجي
- C. نسخ البيانات بين indexers
- D. ضغط الأحداث

<details>
<summary>الإجابة والشرح</summary>

**B** — SAML بيحولك للـ IdP ويرجعك بـ assertion فيه هويتك وattributes زي الـ roles.

</details>

### 3. ليه بنحتفظ بـ admin محلي حتى بعد تفعيل LDAP؟

- A. لأنه أسرع
- B. للطوارئ لو مصدر الهوية الخارجي وقع
- C. لأن LDAP مش بيدعم admin
- D. عشان الـ CLI بس

<details>
<summary>الإجابة والشرح</summary>

**B** — لو الـ directory وقع وكل الحسابات خارجية، محدش هيعرف يدخل يصلح. الـ admin المحلي هو مفتاح الطوارئ.

</details>

## فخاخ الامتحان

- ⚠️ ربط LDAP groups بالـ roles هو اللي بيدي الصلاحيات؛ مجرد نجاح تسجيل الدخول من غير mapping يعني مستخدم بلا صلاحيات تقريبًا.
- ⚠️ الـ SAML بيغير طريقة الدخول من الويب، لكن الـ CLI والـ API ليهم مسارات مصادقة تانية.

## المصادر

- [Manage Splunk user roles with LDAP](https://help.splunk.com/en/splunk-cloud-platform/administer/manage-users-and-security/10.3.2512/use-ldap-as-an-authentication-scheme/manage-splunk-user-roles-with-ldap) — Splunk Help (official)
- [About user authentication](https://help.splunk.com/en/splunk-enterprise/administer/manage-users-and-security/10.6/manage-splunk-platform-users-and-roles/about-user-authentication) — Splunk Help (official)

---

[⬅ 5. Splunk User Management](/splunk-enterprise-admin/chapters-ar/05-user-management/) · [⬆ الفهرس](/splunk-enterprise-admin/ar/) · [7. Getting Data In ➡](/splunk-enterprise-admin/chapters-ar/07-getting-data-in/) · [🌐 English version](/splunk-enterprise-admin/chapters/06-authentication-management/)

</div>

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="rtl"><a href="/splunk-enterprise-admin/chapters-ar/07-getting-data-in/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>الفصل التالي ←</small><br><strong>7. Getting Data In</strong></a><a href="/splunk-enterprise-admin/chapters-ar/05-user-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>→ الفصل السابق</small><br><strong>5. Splunk User Management</strong></a></div>
