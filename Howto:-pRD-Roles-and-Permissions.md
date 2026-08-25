# 1. Introduction

This How-to was last updated on 25 August 2026 at 15:30BST. 

This How-to is written as a planned aid to Developers and New Users alike in how Permissions Work within PRD. 

We apologise in advance if it comes across a touch patronising but we write this with the assumption that a pRD user is starting from the ground up and has no web development experience - we all started somewhere :)

<br>

# 2. Glossary of Terms Used


## 2.1 - Accordian 

An expandable/collapsable area. You'll see lots of them across pRD. They are designed to tuck settings away, until you need them and avoid your workspace becoming too cluttered.

---

## 2.2 - Custom Roles/On-the-fly Roles 

Roles that you create for your use case as an Admin. Please also see "Roles" below.

---

## 2.3 - Default Roles

Roles that are installed by pRD automatically at the time you install pRD. Please also see "Roles" below.

---

## 2.4 - Dynamic Permissions

Permissions that relate to viewing or moderating tables. These match the number of the table that you create so that you have one permission for moderating and one permission for viewing for each table that you create. They are created automatically when you create a table and deleted automatically when you delete a table.

---

## 2.5 - Founding Admin(istrator)

The First User who is the Administrator, always the person that installed pRD or at least the account that was created at the time of the install.

---

## 2.6 - Global Features

pRD functionality that makes wide sweeping changes for every user - with the exception of Language and Date and Time display settings that can be overriden by any user (including an Admin(istrator)) in their profile.

---

## 2.7 - Grants

You can read grants as "gives" or "provides" - similar to everyday language!

---

## 2.8 - Modules

Modules are collected groups of features that an Admin can turn on or off depending on how they want their pRD install to be used. Permissions relating to modules that are turned off disappear out of the permissions tab within Admin -> Site Settings -> Roles & Permissions automatically and reappear when the Module is turned back on.

---

## 2.9 - Permissions/Permissions Keys

Permissions allow a user to do something or not do something - just like in every-day life - no different! The key part allows them to be called upon by Developers of pRD to do new things. Admins can't turn off their permissions, they get them all and permissions only disappear for them when they turn a module relating to that permission off.

---

## 2.10 - Role

A group that you name whatever you like that you allocate permissions to. You then allocate users to these roles. Some roles are built into pRD - we call these default roles, you can also create custom roles.

---

## 2.11. Static Permissions

Permissions that are written into everybody's install of pRD - no matter how you use it.

---

# 3. Starting Point - Key Presumptions

1. The Founding Administrator cannot turn permissions off for themselves with the exception of a Module being disabled hiding the permissions associated with that Module to avoid clutter. 

2. If a permission is disabled or becomes irrelevant, it will not be visible in the navigation menu so, by reverse logic, if you don't see a Navigation Menu that you feel you should, please start by seeing if the Module is enabled in the Admin User Interface (in your web browser) and whether the permission has been granted to the Role that the User belongs to.

3. That you have a basic understanding of Roles - a Role is a group of permissions. For the user to get ("inherit") the permissions, they must be made a member of the role group.

4. Static Permissions: Global features (Settings, Audit Logs) are defined in db/permissions_registry.php.

5. Dynamic Permissions: Table-scoped features (view_table_X, moderate_table_X) are generated/removed automatically when schema changes but never reused.

6. If you are somebody who would just like to use pRD on your own, without a team of Volunteers/Collaborators, (we internally call this "Lone Admin Mode"), and you choose to turn the Moderation Workflow module off, you'll need to rely on the edit_records permission instead because, ordinarily, edits are by suggestion and, when an edit is suggested, it ordinarily lands in the Moderation section for final approval. The edit_records permission grants an override to allow you to directly edit a record. You can use the edit_records permission with or without the Moderation Workflow turned on. This provides the choice to an Admin as to whether they want to be held to standards by other Collaborators or they may wish to be King of the Castle - your choice!

7. The Golden Rule: The founding admin cannot be locked out, and modules must be enabled before their related permissions take effect.

---

# 4. Built in Default Roles

## pRD has four (4) built in Default Permission Roles at the time of Install: **

| Role | What the Role is Designed For | Anything Special? |
| --- | --- | --- |
| Administrator | Grants all pRD Powers (OK, Permissions!)  | The First Administrator Has All Permissions and Cannot Remove Them |
| Moderator | Can Pick up Suggest Edits, Approve/Decline Them and Override Them | They are the next most powerful role after Administrator by default. |
| User | Can Access the Data Entry Module and Enter Data | Not really! |
| Guest | This is a Visitor Who is not logged in | You can either totally hide everything from them or you can choose to allow the guest to View tables (per table), Whether they can Download Data and Whether they can view the Leaderboard (if the Users and Leaderboard Modules are Enabled).|
| On-the-fly Roles | Whatever You Want this role/these roles to do | You can create as many of them as you like, name them what you like and allocate whatever permissions you want. We wanted pRD to be flexible to your use case, not for you to have to appease us.|

Because a successful login is hard-coded to route to the Data Entry view, if the Data Entry permission is not granted to the role that your logged in user belongs to, then you should expect to see a 403 (permission denied) error when that user lands logged in. 

It is set like this on the basis that it is presumed across pRD (whether rightly or wrongly, that's for you to decide!) that a Moderator who has permission to manage data and amend data can not harm the Admin's goals when using pRD by having access to the Data Entry dialogue. In other words, the Moderator effectively can enter data entry (by means of overriding Suggest Edits) in their Moderation area anyway and an Admin has all permissions). The least you'd want a logged in user to do is to enter data entry. A guest can be set to view data, with or without export capabilities) without logging in at all (as defined by the Guest role).

A User - perhaps not the best wording - should be read as "Data Entry User". 

---

# 5. List of Permissions and What They Do (In Order of Accordians)

The following is a list of Permissions, what they do (in standard English) and sets out how permissions are required by each other. This sometimes trips people up. "This Permission is Required By" means that another permission can't work without it. "This Permission Requires" looks at it the other way around and says "This permission cannot work without some other permission". Nearly always, the reason that two permissions have a relationship can be traced back to how security works under the bonnet and how your sensitive data is protected in practice from prying eyes.

## **Core System & Settings**

| Permission | What the Permission Does | This Permission is Required by | This Permission Requires | Dev Key |
| --- | --- | --- |---|--|
| Access Data Entry | Grants Access For Role Members to Use The Data Entry Module  | None | None | access_data_entry |
| Access Profile | Grants Access For Role Members to View and Set User Settings In Their Profile | None | None | access_profile |
| Delete Records | Grants Access For Role Members to Delete Records  | None | View Table X* | delete_records|
| Edit Records | Grants Access For Role Members to Direct Edit Records Without Going Through Moderation Workflow Module  | None | View Table X* | edit_records|
| Export Data | Grants Access For Role Members to Export Data on the Search Table  | None | View Table X* | export_data|
| Manage Audit Logs | Grants Access For a Role to The Audit Log Tab Within Settings  | None | None | manage_audit_logs |
| Manage Columns | Grants Access for a Role to Manage Dynamic Columns Within Admin -> Manage Tables | None | Manage Tables Permission | manage_columns |
| Manage Notices | Grants Access for a Role to Manage Notices Within Admin -> Settings -> Site Notices Tab | None | None | manage_notices |
| Manage Settings | Grants Access for a Role to Manage and View Settings in Admin -> Settings | Every Tab in Settings | None | manage_settings |
| Manage Tables | Grants Access for a Role to Admin -> Manage Tables | Manage Columns | None | manage_tables |
| Purge Audit Entry | Grants Access for a Role to a Purge Audit Entry button on a Record's History | None | None | purge_audit_entry |
| View As Guest | Allows Viewing of the Search Page | None | View Table X* | view_as_guest |
| View Error Logs | Grants Access for a Role to View Error Logs Within Admin -> Settings -> Error Log Tab | None | None | view_error_logs |
| View User Full Names | Grants An Override of Individual User Preferences and Displays User's Full Names to people in that role | None | None | view_user_full_names |

_*Note: Please replace `x` with your actual table number!_


## **Users and Gamification Module**

| Permission | What the Permission Does | This Permission is Required by | This Permission Requires | Dev Key |
| --- | --- | --- |---|--|
| Access Onboarding | Grants Access for a Role to Every User that is within the role being routed to the User Onboarding Wizard. | None | Module: User Management & Multi-User Access Being Turned on | access_onboarding |
| Invite Users | Grants Access for a Role to Invite New Users (Register Them) | None | Module: User Management & Multi-User Access Being Turned on | invite_users |
| Manage Users | Grants Access for a Role to Manage Existing Users (Reset Passwords, Disable 2FA etc) | None | Module: User Management & Multi-User Access Being Turned on | manage_users |
| View Leaderboard | Grants Access for a Role to View Leaderboard (Who's done the most data entry and modding) | None | Module: User Management & Multi-User Access and Module: Leaderboard & Gamification being turned on | view_leaderboard |

## **Moderation Workflow**

| Permission | What the Permission Does | This Permission is Required by | This Permission Requires | Dev Key |
| --- | --- | --- |---|--|
| Access Suggest Edit | Grants Access for a Role to Suggest Edit functionality on records which then sends the suggestion to the Moderation Queue. | None | None | suggest_edit |
| Moderate Suggestions | Grants Access for a Role to Moderation functionality | None | None | moderate_suggestions |

## **Portals and Submissions Module**

| Permission | What the Permission Does | This Permission is Required by | This Permission Requires | Dev Key |
| --- | --- | --- |---|---|
| Manage Feedback | Grants Access for a Role to the Feedback Dashboard where Front End Feedback Forms Go | None | None | manage_feedback |
| Manage Volunteers | Grants Access for a Role to the Volunteer Dashboard where Front End Volunteer application Forms Go | None | None | manage_volunteers |
| Submit Feedback | Enables/Disables the Front End Feedback Form | None | None | submit_feedback |
| Submit Volunteer | Enables/Disables the Front End Volunteer Application Form | None | None | submit_volunteer |

## **Dynamic Tables and Records**

| Permission | What the Permission Does | This Permission is Required by | This Permission Requires | Dev Key |
| --- | --- | --- | --- | --- |
| Moderate Table x | There will be a Moderate setting for each of the tables you have created. | Moderate Suggestions, Module: Moderation Workflow To Be Turned On | View Table x*, Moderate Suggestions, Module: Moderation Workflow to be turned on | moderate_table_x*
| View Table x | There will be a setting for each of the tables that you have created. | Export Data | View As Guest and/or Access Data Entry | view_table_x* |

_*Note: Please replace `x` with your actual table number!_

Table Keys are created when you create a table and deleted when you delete a table but the key will always be a new number, for example, if you delete table 2 and create table 3, table 3 will always have a permissions key created in tandem with the new table number: view_table_3 and moderate_table_3 - not reusing view_table 2 and moderate_table_2 which will have been burnt and will never get reused.
