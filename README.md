🔁 HIGH-LEVEL USER FLOW
Login / Signup
      ↓
Organization Hub
(Create Org | Join Org | My Orgs)
      ↓
Select Organization (Context)
      ↓
Organization Workspace
(Contacts | Audiences | Templates | Campaigns | Logs | Settings*)


* Settings visible only to Admin

🟧 1️⃣ AUTH SCREENS
🟢 LOGIN
+--------------------------+
|        LOGIN             |
+--------------------------+
| Email:    [__________]   |
| Password: [__________]   |
|                          |
| [ Login ]                |
|                          |
| New user? Sign Up        |
+--------------------------+

🟢 SIGN UP
+--------------------------+
|        SIGN UP           |
+--------------------------+
| Name:     [__________]   |
| Email:    [__________]   |
| Password: [__________]   |
|                          |
| [ Sign Up ]              |
|                          |
| Already have account?    |
+--------------------------+

👉 Backend

POST /auth/login

POST /users

🟦 2️⃣ ORGANIZATION HUB (AFTER LOGIN)
+------------------------------------------------+
| 👤 Welcome, Atharv                             |
+------------------------------------------------+

[ + Create Organization ]

-----------------------------------------------
| 🌐 Browse Organizations                      |
| ------------------------------------------- |
| Sunshine Realty        [ Join ]              |
| King Developers        [ Join ]              |
-----------------------------------------------

-----------------------------------------------
| 🏢 My Organizations                          |
| ------------------------------------------- |
| Sunshine Realty     (Admin)   [ Enter ]      |
| Atharv Realty       (Admin)   [ Enter ]      |
| King Developers     (Agent)   [ Enter ]      |
-----------------------------------------------

👉 Backend

POST /organizations

POST /organizations/{id}/join

GET /me/organizations

🟨 3️⃣ ORGANIZATION WORKSPACE (ORG CONTEXT ACTIVE)
+------------------------------------------------+
| Org: Sunshine Realty   Role: Admin            |
+------------------------------------------------+

| Contacts | Audiences | Templates | Campaigns | Logs | Settings |
-----------------------------------------------------
|                                                 |
|   Selected module content here                  |
|                                                 |
-----------------------------------------------------

👉 JWT contains
user_id + org_id + role

🟩 4️⃣ CONTACTS MODULE
CONTACT LIST
+---------------- CONTACTS ---------------------+
| [ + Add Contact ]   [ Filter 🔍 ]             |
-------------------------------------------------
| Name   | Email        | Interest | Location   |
-------------------------------------------------
| Rahul  | r@gmail.com  | 2BHK     | Pune       |
| Amit   | a@gmail.com  | Villa    | Mumbai    |
-------------------------------------------------

➕ ADD CONTACT
+------------- ADD CONTACT ------------------+
| Name:         [________]                   |
| Email:        [________]                   |
| Phone:        [________]                   |
| Interest:     [ 2BHK ▼ ]                   |
| Location:     [ Pune ▼ ]                   |
| Budget:       [________]                   |
| PropertyType: [ Apartment ▼ ]              |
|                                            |
| [ Save Contact ]                            |
+--------------------------------------------+

👉 Backend

POST /contacts

GET /contacts

🟪 5️⃣ AUDIENCES MODULE
AUDIENCE LIST
+---------------- AUDIENCES -------------------+
| [ + Create Audience ]                       |
------------------------------------------------
| Audience Name        | Contacts Count       |
------------------------------------------------
| 2BHK Pune Buyers     | 22                   |
| Villa Mumbai Buyers  | 15                   |
------------------------------------------------

➕ CREATE AUDIENCE
+------------- CREATE AUDIENCE ----------------+
| Audience Name: [ 2BHK Pune Buyers ]          |
|                                              |
| Filters:                                     |
| Interest:  [ 2BHK ▼ ]                        |
| Location:  [ Pune ▼ ]                        |
| Budget:    [ Min ] - [ Max ]                 |
|                                              |
| [ Create Audience ]                          |
+----------------------------------------------+

👉 Backend

POST /audiences

GET /audiences

🟦 6️⃣ EMAIL TEMPLATES MODULE (WITH AI)
TEMPLATE LIST
+------------- EMAIL TEMPLATES ----------------+
| [ + Create Template ]  [ 🤖 AI Generate ]   |
------------------------------------------------
| Template Name   | Subject                   |
------------------------------------------------
| 2BHK Offer      | Exclusive 2BHK Deal       |
| Villa Launch    | New Luxury Villas         |
------------------------------------------------

➕ CREATE TEMPLATE (MANUAL)
+------------- CREATE TEMPLATE ----------------+
| Template Name: [___________]                |
| Subject:       [___________]                |
| Body (HTML):                                |
| +------------------------------------------+|
| | <h1>Hello {{name}}</h1>                  ||
| +------------------------------------------+|
|                                            |
| [ Save Template ]                           |
+--------------------------------------------+

🤖 AI TEMPLATE GENERATOR
+----------- AI TEMPLATE GENERATOR ------------+
| Property Type: [ 2BHK ▼ ]                   |
| Location:      [ Pune ▼ ]                   |
| Offer:         [ Starting at 50L ]          |
| Tone:          [ Friendly ▼ ]               |
|                                            |
| [ Generate with AI ]                        |
+--------------------------------------------+


User can edit → save as normal template.

👉 Backend

POST /templates

GET /templates

POST /templates/ai-generate

🟥 7️⃣ CAMPAIGNS MODULE
CAMPAIGN LIST
+---------------- CAMPAIGNS -------------------+
| [ + Create Campaign ]                       |
------------------------------------------------
| Name            | Audience | Status         |
------------------------------------------------
| Jan Offer       | 2BHK Pune| Completed      |
| Villa Launch    | Mumbai   | Sending        |
------------------------------------------------

➕ CREATE CAMPAIGN
+------------- CREATE CAMPAIGN ----------------+
| Campaign Name: [___________]                |
| Select Audience: [ 2BHK Pune ▼ ]             |
| Select Template: [ 2BHK Offer ▼ ]            |
| Schedule: ( ) Send Now  ( ) Later           |
|                                            |
| [ Send Campaign ]                           |
+--------------------------------------------+

👉 Backend

POST /campaigns

POST /campaigns/{id}/send

(background job created)

🟫 8️⃣ MESSAGE LOGS / HISTORY
+---------------- MESSAGE LOGS ----------------+
| Campaign: Jan Offer                         |
------------------------------------------------
| Email            | Contact | Status | Time  |
------------------------------------------------
| r@gmail.com      | Rahul   | Sent   | 10:30 |
| a@gmail.com      | Amit    | Failed | --    |
------------------------------------------------

👉 Backend

GET /campaigns/{id}/messages

🟥 9️⃣ SETTINGS (ADMIN ONLY)
🔗 EMAIL INTEGRATIONS
+---------- EMAIL INTEGRATION ----------------+
| Provider:     [ SendGrid ▼ ]               |
| API Key:      [ ************* ]            |
| Sender Email: [ info@org.com ]             |
|                                            |
| [ Save Integration ]                       |
+--------------------------------------------+

👉 Backend

POST /integrations

GET /integrations

Used by background job while sending campaigns.

✅ Backend API ↔ Frontend Screen Mapping Table

🟧 0️⃣ AUTH SCREENS
🔹 LOGIN
Frontend Action	Backend API	Request	Response	DB Tables
User enters email + password	POST /auth/login	{ email, password }	{ user_id, organizations[] }	users, organization_users
User selects one organization	POST /auth/select-org	{ user_id, org_id }	{ token: JWT }	—
🔹 SIGN UP
Frontend Action	Backend API	Request	Response	DB Tables
Create account	POST /users	{ name, email, password }	{ user_id }	users
🟦 1️⃣ ORGANIZATION HUB
🔹 Create Organization
Action	API	Request	Response	Tables
Admin creates org	POST /organizations	{ name }	{ org_id }	organizations, organization_users
🔹 Browse Organizations
Action	API	Request	Response	Tables
Show all orgs	GET /organizations	—	[ {org_id, name} ]	organizations
Join org	POST /organizations/{id}/join	—	{ message }	organization_users
🔹 My Organizations
Action	API	Request	Response	Tables
Show all user orgs	GET /me/organizations	—	[ { org_id, role } ]	organization_users
🟨 2️⃣ ORGANIZATION WORKSPACE

No API until module selected.

JWT contains:

user_id + org_id + role

🟩 3️⃣ CONTACTS MODULE
🔹 List Contacts
Action	API	Request	Response	Tables
View contacts	GET /contacts	filters	[ contacts ]	contacts
🔹 Add Contact
Action	API	Request	Response	Tables
Add new contact	POST /contacts	{name, email, phone, interest, location, ...}	{ contact_id }	contacts
🟪 4️⃣ AUDIENCE MODULE
🔹 List Audiences
Action	API	Request	Response	Tables
View audiences	GET /audiences	—	[ audiences ]	audiences
🔹 Create Audience
Action	API	Request	Response	Tables
Create audience with filters	POST /audiences	{ name, filters }	{audience_id, matched_contacts}	audiences, audience_contacts
🟦 5️⃣ TEMPLATE MODULE
🔹 List Templates
Action	API	Request	Response	Tables
View templates	GET /templates	—	[ templates ]	email_templates
🔹 Create Template
Action	API	Request	Response	Tables
Add template	POST /templates	{name, subject, body_html}	{ template_id }	email_templates
🔹 AI Generate Template
Action	API	Request	Response	Tables
Generate AI template	POST /templates/ai-generate	{ property_type, location, offer, tone }	{ subject, body_html }	—
🟥 6️⃣ CAMPAIGNS MODULE
🔹 List Campaigns
Action	API	Request	Response	Tables
View campaigns	GET /campaigns	—	[ campaigns ]	campaigns
🔹 Create Campaign
Action	API	Request	Response	Tables
Add campaign	POST /campaigns	{name, audience_id, template_id, schedule}	{ campaign_id }	campaigns
🔹 Send Campaign
Action	API	Request	Response	Tables
Trigger send	POST /campaigns/{id}/send	—	{ job_id }	background_jobs
🟫 7️⃣ MESSAGE LOGS (History)
🔹 View Message Logs
Action	API	Request	Response	Tables
List email results	GET /campaigns/{id}/messages	—	[ {email, status, time} ]	campaign_messages
🟥 8️⃣ ADMIN SETTINGS: INTEGRATIONS
🔹 Get Integration
Action	API	Request	Response	Tables
Load provider config	GET /integrations	—	{provider, sender_email, ...}	integration_settings
🔹 Add Integration
Action	API	Request	Response	Tables
Save provider (SendGrid/Mailgun)	POST /integrations	{provider, api_key, config}	{ id }	integration_settings
🟩 9️⃣ ADMIN SETTINGS: ORGANIZATION USERS
🔹 List Users
Action	API	Request	Response	Tables
View organization users	GET /organizations/{id}/users	—	[ users ]	organization_users
🔹 Invite New User
Action	API	Request	Response	Tables
Admin invites agent	POST /organizations/{id}/users	{ email }	{ message }	organization_users
