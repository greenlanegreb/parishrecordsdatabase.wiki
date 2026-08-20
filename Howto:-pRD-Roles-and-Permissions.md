# 1. Introduction

This How-to was last updated on 20 August 2026 at 11:55BST. 

This How-to is written as a planned aid to Developers and Users alike in how Permissions Work within PRD. 

# 2. Glossary of Terms Used

---

# 3. Starting Point - Key Presumptions

1. The Founding Administrator cannot turn permissions off for themselves with the exception of a Module being disabled hiding the permissions associated with that Module to avoid clutter. 

2. If a permission is disabled or becomes irrelevant, it will not be visible in the navigation menu so, by reverse logic, if you don't see a Navigation Menu that you feel you should, please start by seeing if the Module is enabled in the Admin User Interface (in your web browser) and whether the permission has been granted to the Role that the User belongs to.

---

# 4. Built in Default Roles

## pRD has four (4) built in Permission Roles at the time of Install: **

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

The following is a list of Permissions, what they do (in standard English) and sets out how permissions are required by each other. 

## **Core System & Settings**

| Permission | What the Permission Does | This Permission is Required by | This Permission Requires | Dev Key |
| --- | --- | --- |---|--|
| Access Data Entry | Grants Access For Role Members to Use The Data Entry Module  | None | None | access_data_entry |
| Access Profile | Grants Access For Role Members to View and Set User Settings In Their Profile | None | None | access_profile |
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
| View Table 1 | There will be a setting for each of the tables that you have created. | Export Data | View As Guest and/or Access Data Entry | view_table_x* |

_*Note: Please replace `x` with your actual table number!_

Table Keys are created when you create a table and deleted when you delete a table but the key will always be a new number, for example, if you delete table 2 and create table 3, table 3 will always have a permissions key created in tandem with the new table number: view_table_3 and moderate_table_3 - not reusing view_table 2 and moderate_table_2 which will have been burnt and will never get reused.
