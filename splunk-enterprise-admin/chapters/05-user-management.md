---
layout: page
title: "5. Splunk User Management"
permalink: /splunk-enterprise-admin/chapters/05-user-management/
mermaid: true
toc: true
---


[🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/05-user-management/)

> **Exam weight:** 5%
>
> In the course: Section 7 Splunk User Management

Permissions in Splunk are role-based, and each role is a set of capabilities, search limits, and allowed indexes. A user inherits the permissions of every role they hold.

## Detailed explanation

Permissions in Splunk are role-based: each role is a set of capabilities (what you can do), search limits (how much), and allowed indexes (what you can see). A user gets the union of all their roles' permissions, and roles can inherit from each other.

**Why it matters:** The exam tests whether you can grant the least privilege needed without breaking people's work. The classic trap: a user cannot see data because the index is not in srchIndexesAllowed, with no error message at all.

### How it works, step by step

1. Define a custom role inheriting from a base role (user or power) instead of building from scratch.
2. Add only the capabilities needed, such as schedule_search or edit_own_objects.
3. Set srchIndexesAllowed (what is allowed) and srchIndexesDefault (what is searched by default).
4. Tune search limits such as srchJobsQuota and dispatch space.
5. Assign users to the role, and test with a test account before rolling it out.

## Diagram: From user to permissions

```mermaid
flowchart LR
    USER["User"] --> R1["role: user"]
    USER --> R2["role: soc_analyst<br/>importRoles = user"]
    R1 --> PERMS["Permissions = union of all"]
    R2 --> PERMS
    PERMS --> CAP["capabilities<br/>what they can do"]
    PERMS --> LIM["search limits<br/>srchJobsQuota"]
    PERMS --> IDX["srchIndexesAllowed<br/>what they can see"]
```

## Key points

- Built-in roles: admin (everything), power (advanced search and knowledge objects), user (basic search), can_delete (deleting events with delete).
- Each role has capabilities (such as schedule_search and edit_own_objects) and limits such as srchJobsQuota and search space.
- srchIndexesAllowed: the indexes the role may search; srchIndexesDefault: those searched by default.
- A role can inherit from another role and add to it, which is the basis for building custom roles.
- Role settings live in authorize.conf, and local users in etc/passwd (encrypted).
- The first admin user is created from user-seed.conf at first startup.

## Built-in roles

| Role | What it can do |
| --- | --- |
| admin | Almost everything; system and user administration |
| power | Advanced search, knowledge objects, scheduling reports |
| user | Basic search and saving its own searches |
| can_delete | Running the delete command to hide events from search |

## Details the exam loves

- Permission = capabilities (what you can do) + search limits (how much) + allowed indexes (what you can see). All three live in authorize.conf.
- srchIndexesAllowed: indexes allowed for searching. srchIndexesDefault: those searched without writing index= in the search.
- A role inherits with importRoles and adds on top — the right way to build custom roles instead of copying from scratch.
- A user gets the union of all their roles' permissions, so adding a role never reduces permissions.
- Important limits: srchJobsQuota (concurrent search jobs), srchDiskQuota (search result disk space), and rtSrchJobsQuota for real-time search.
- Local users live encrypted in etc/passwd and role settings in authorize.conf — do not edit etc/passwd by hand.
- schedule_search capability for scheduled reports, edit_own_objects for editing your own objects, and admin_all_objects for editing everyone's.
- Knowledge objects have sharing permissions: private to the owner, app for the app's users, or global for everyone — and these interact with role permissions.

## Config files

`authorize.conf` · `authentication.conf` · `user-seed.conf`

## Key commands

```bash
splunk add user <name> -role power -password <pw>
splunk list user
splunk edit user <name> -role admin
```

## Worked examples

### authorize.conf: a custom inheriting role

```
[role_soc_analyst]
importRoles = user
srchIndexesAllowed = main;security;network
srchIndexesDefault = security
srchJobsQuota = 5
schedule_search = enabled
```

importRoles inherits user's permissions and adds to them. srchIndexesAllowed is what is allowed, and Default is what is searched without writing index=.

### Managing users from the CLI

```
splunk add user ahmed -role soc_analyst -password <pw>
splunk list user
splunk edit user ahmed -role power
```

Local users live encrypted in etc/passwd, and the first admin is created from user-seed.conf at first startup.

### SPL: who searched what (audit)

```
index=_audit action=search user=*
| stats count as searches by user
| sort - searches

# Expected result (example):
# user    searches
# ahmed   142
# sara    87
```

_audit records user activity: logins, searches, object changes. It is the first place to look in any security investigation or permissions review.

### Realistic search limits in authorize.conf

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

srchJobsQuota means at most 5 concurrent search jobs, srchDiskQuota is search-result space in MB, and rtSrchJobsQuota = 0 closes expensive real-time search for this role.

## Hands-on lab: Lab: a restricted role with a test user

1. From Settings > Roles create a new role inheriting from user and name it lab_role.
2. Give it only one index in both allowed and searched-by-default indexes.
3. Create a user lab_user with only this role.
4. Log in as lab_user, run a search index=*, and see what appeared and what vanished.
5. Go back to the admin account and compare what you saw with the role permissions you designed.

**Expected result:** You see that an index missing from srchIndexesAllowed hides data silently with no error message — the most common cause of the “search is empty” complaint.

## Practice questions

### 1. A user searches and cannot see data from a certain index even though it exists. What is the first thing to check?

- A. The index size
- B. srchIndexesAllowed in their role
- C. The web port
- D. The license

<details>
<summary>Answer &amp; explanation</summary>

**B** — If the index is not in srchIndexesAllowed, the search returns empty with no clear error. This is the first stop in diagnosis.

</details>

### 2. What does the can_delete permission allow?

- A. Deleting bucket files from disk
- B. Running the delete command, which hides events from search results
- C. Deleting users
- D. Deleting whole indexes

<details>
<summary>Answer &amp; explanation</summary>

**B** — delete hides events from search (it does not actually erase them from disk), which is why its permission is separate and sensitive.

</details>

### 3. A user holds both the user role and the power role. What are their permissions?

- A. The lesser of the two
- B. The union of both roles' permissions
- C. Only the first role
- D. They must choose one at login

<details>
<summary>Answer &amp; explanation</summary>

**B** — Permissions combine (union) across all roles, which matters when you design least privilege.

</details>

## Exam traps

- ⚠️ Giving a role access to an index is not enough if the index is not in srchIndexesAllowed; the search returns empty with no clear error.
- ⚠️ can_delete does not mean deleting files: it is the permission to run the delete command, which hides events from search results.

## Sources

- [About user authentication](https://help.splunk.com/en/splunk-enterprise/administer/manage-users-and-security/10.6/manage-splunk-platform-users-and-roles/about-user-authentication) — Splunk Help (official)

---

[⬅ 4. Splunk Indexes](/splunk-enterprise-admin/chapters/04-indexes/) · [⬆ Table of contents](/splunk-enterprise-admin/) · [6. Splunk Authentication Management ➡](/splunk-enterprise-admin/chapters/06-authentication-management/) · [🌐 النسخة العربية](/splunk-enterprise-admin/chapters-ar/05-user-management/)

<!-- chapter-nav -->
<hr>
<div style="display:flex;gap:1rem;flex-wrap:wrap;margin:1.5rem 0" dir="ltr"><a href="/splunk-enterprise-admin/chapters/04-indexes/" style="flex:1;text-align:left;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>← Previous chapter</small><br><strong>4. Splunk Indexes</strong></a><a href="/splunk-enterprise-admin/chapters/06-authentication-management/" style="flex:1;text-align:right;padding:.8rem 1rem;border:1px solid var(--btn-border-color,#888);border-radius:.6rem;text-decoration:none"><small>Next chapter →</small><br><strong>6. Splunk Authentication Management</strong></a></div>
