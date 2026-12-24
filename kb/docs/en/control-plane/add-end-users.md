---
url: https://docs.workato.com/en/control-plane/add-end-users.md
description: Add end users to Control plane and assign them to end-user groups.
---

# Add an end user manually

You can manually add end users without SSO configuration. Manually adding end users is suitable for development and testing phases. Workato recommends that you use SAML-based SSO for scalable end user management. You can assign the user to end-user groups when you manually add a user.

Workato adds users to the default `Everyone` group automatically.

Complete the following steps to manually add an end user:

1. Sign in to Workato.
   
2. Expand the workspaces menu.
   
3. Click **Control plane**. Control plane opens in a new tab by default.
   
4. Sign in using your Control plane credentials or SSO.
   
5. Go to **End user access > End users**.
   
6. Click **\+ Add end user**.
   
7. Enter the user's name in the **Full name** field.
   
   ![Add an end user](/assets/add-end-user.qkHLXM8b.png)_Add an end user_
   
8. Enter the user's email in the **Email address** field.
   
   > **UNIQUE EMAIL REQUIRED**
   > 
   > The email address you enter must be unique. An error message displays if the system detects an existing email that matches the email you entered.
   
9. Optional. Select the groups to add the user to from the **End-user groups** drop-down menu.
   
10. Click **Add**.
