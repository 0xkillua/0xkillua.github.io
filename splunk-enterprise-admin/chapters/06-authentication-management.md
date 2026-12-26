---
layout: page
title: "6. Splunk Authentication Management"
permalink: /splunk-enterprise-admin/chapters/06-authentication-management/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/06-authentication-management/)

> **Exam weight:** 5%
>
> In the course: Section 7 (LDAP lab) + extra reading for SAML and MFA

Splunk can rely on an external identity source instead of local users: LDAP/Active Directory, SAML for SSO, or RADIUS and scripts. The constant idea: the external source proves who you are, and Splunk maps your groups to roles.

## Detailed explanation

Instead of local users, Splunk can rely on an external identity source: LDAP/Active Directory, SAML for SSO, or RADIUS. The external source proves who you are, Splunk maps your groups to roles to determine your permissions, and MFA adds a second verification step.

**Why it matters:** In any real environment, managing thousands of users locally is impractical. The exam focuses on group mapping: a successful login with no group mapping means a user with no permissions.

### How it works, step by step

1. Set authType in authentication.conf to the required method (LDAP, SAML, …).
2. With LDAP: Splunk connects with a bind DN, looks up the user, and verifies the password against the directory.
3. LDAP groups are mapped to Splunk roles (group mapping), which determines permissions.
4. With SAML: the user is redirected to the Identity Provider and returns with an assertion carrying attributes and roles.
5. Enable MFA on top of the base authentication for an extra verification step.
6. Always keep a local admin for emergencies in case the external source goes down.

## Diagram: External authentication and group mapping

```mermaid
flowchart LR
    USER["User"] --> AUTH{"Identity source"}
    AUTH --> LDAP["LDAP / AD<br/>bind DN + verify"]
    AUTH --> SAML["SAML IdP<br/>SSO assertion"]
    LDAP --> MAP["group mapping<br/>groups to roles"]
    SAML --> MAP
    MAP --> ROLES["Splunk roles<br/>actual permissions"]
    MFA["MFA<br/>second verification step"] -.-> AUTH
    LOCAL["local admin<br/>for emergencies"] -.-> ROLES
```

## Key points

- Native authentication is the default; switching is done in authentication.conf via authType.
- With LDAP: Splunk connects with a bind DN, looks up the user, then maps LDAP groups to Splunk roles (group mapping).
- SAML makes Splunk rely on an external Identity Provider (SSO) and receive attributes such as roles.
- MFA is enabled on top of the base authentication (such as Duo or RSA) and adds a second verification step.
- Authentication tokens are used for programmatic REST API access without a password.
- Even with an external source, there is usually a local admin kept for emergencies.

## Authentication methods

| Method | The idea | Note |
| --- | --- | --- |
| Native | Local users in etc/passwd | The default |
| LDAP | Verification against Active Directory/LDAP | Group mapping for permissions |
| SAML | SSO through an Identity Provider | Assertion carrying attributes |
| RADIUS | A RADIUS server for verification | Common with MFA |
| Scripted | A custom verification script | For special cases |

## Details the exam loves

- Switching is done in authentication.conf: authType = Native (default), LDAP, SAML, RADIUS, or Scripted.
- LDAP: Splunk connects with a bindDN to look up the user, verifies the password against the directory, then maps LDAP groups to Splunk roles (group mapping).
- LDAP ports: 389 plain and 636 with SSL. Detailed settings (userBaseDN, groupBaseDN, search filters) live in authentication.conf.
- SAML: the user is redirected to the Identity Provider and returns with an assertion; the returned attributes (such as groups) are mapped to roles.
- MFA is a layer on top of base authentication (Duo or RSA SecurID) adding a second verification step after the password.
- Authentication tokens provide programmatic REST API access without a password, have an expiry, and are managed from Settings > Tokens.
- Even with an external source, keep a local admin for emergencies — if the directory goes down and every account is external, nobody can log in to fix it.
- Authentication changes are picked up with splunk reload auth without a full restart in most cases.

## Config files

`authentication.conf` · `authorize.conf` · `server.conf [sslConfig]`

## Key commands

```bash
splunk reload auth
splunk list user
curl -k https://localhost:8089/services/authentication/users
```

## Worked examples

### authentication.conf: switching the identity source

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

Splunk connects with a bind DN, looks up the user, verifies the password against the directory, then maps their groups to roles.

### The constant idea in every method

```
LDAP / SAML / RADIUS  →  proves who you are (authentication)
group mapping         →  determines your permissions (roles)
MFA                   →  a second verification step on top of everything
```

A successful login with no group mapping = a user who is in but has almost no permissions. That is the exam sentence.

### SAML: from assertion to permissions

```
User opens Splunk Web (8000)
   ↓ redirect to the Identity Provider
Logs in there (the password is not with Splunk at all)
   ↓ IdP returns a SAML assertion containing:
     nameID = ahmed@company.local
     groups = soc-team, all-staff
   ↓ Splunk maps groups to roles:
     soc-team → role_soc_analyst
```

Exactly the same idea as LDAP: identity outside, permissions through mapping inside. If the assertion returns without groups, the user enters with almost no permissions.

### Authentication token for the API

```
# Creating a token (as an admin, from settings or REST)
curl -k -u admin:<pw> https://localhost:8089/services/authorization/tokens \
  -d name=ahmed -d audience=automation -d expires_on=+30d

# Using it afterwards without a password:
curl -k -H "Authorization: Bearer <token>" \
  https://localhost:8089/services/server/info
```

The token has an expiry and an audience defining its uses, and is revoked from Settings > Tokens. This is the right path for automation instead of storing passwords in scripts.

## Hands-on lab: Lab: draw an LDAP integration plan (or implement it if you have AD)

1. If you have AD or OpenLDAP in the lab: from Settings > Authentication methods choose LDAP and fill in the connection details and bind DN.
2. Create a group mapping: one group mapped to one role (for example soc_analyst).
3. Try logging in with a user from the group and verify their permissions with an actual search.
4. If you have no directory: read authentication.conf.spec and list the steps in order and the details you would need from the AD team.
5. Either way: confirm there is a working local admin for emergencies.

**Expected result:** You understand integration is two stages: identity proof outside Splunk, and permissions inside Splunk through mapping — and that SAML is the same idea but SSO through an Identity Provider.

## Practice questions

### 1. An LDAP user logs in successfully but sees nothing. The most likely cause?

- A. The password is wrong
- B. Their groups are not mapped to roles (missing group mapping)
- C. Port 8000 is closed
- D. The license expired

<details>
<summary>Answer &amp; explanation</summary>

**B** — A successful login means identity was proven, but permissions come from mapping groups to roles. Without mapping the user is nearly naked.

</details>

### 2. What is SAML mainly used for in Splunk?

- A. Encrypting forwarder data
- B. Single sign-on (SSO) through an external Identity Provider
- C. Replicating data between indexers
- D. Compressing events

<details>
<summary>Answer &amp; explanation</summary>

**B** — SAML redirects you to the IdP and returns you with an assertion carrying your identity and attributes such as roles.

</details>

### 3. Why keep a local admin even after enabling LDAP?

- A. Because it is faster
- B. For emergencies if the external identity source goes down
- C. Because LDAP does not support admin
- D. For the CLI only

<details>
<summary>Answer &amp; explanation</summary>

**B** — If the directory goes down and every account is external, nobody can log in to fix it. The local admin is the emergency key.

</details>

## Exam traps

- ⚠️ Mapping LDAP groups to roles is what grants permissions; a successful login with no mapping means a user with almost no permissions.
- ⚠️ SAML changes how you log in through the web, but the CLI and API have other authentication paths.

## Sources

- [Manage Splunk user roles with LDAP](https://help.splunk.com/en/splunk-cloud-platform/administer/manage-users-and-security/10.3.2512/use-ldap-as-an-authentication-scheme/manage-splunk-user-roles-with-ldap) — Splunk Help (official)
- [About user authentication](https://help.splunk.com/en/splunk-enterprise/administer/manage-users-and-security/10.6/manage-splunk-platform-users-and-roles/about-user-authentication) — Splunk Help (official)

---

[⬅ 5. Splunk User Management](/splunk-enterprise-admin/chapters/05-user-management/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [7. Getting Data In ➡](/splunk-enterprise-admin/chapters/07-getting-data-in/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/06-authentication-management/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/05-user-management/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>5. Splunk User Management</strong></a><a href="/splunk-enterprise-admin/chapters/07-getting-data-in/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>7. Getting Data In</strong></a></div>
