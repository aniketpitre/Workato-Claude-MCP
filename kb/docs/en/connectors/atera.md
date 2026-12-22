---
url: https://docs.workato.com/en/connectors/atera.md
description: >-
  Create, retrieve, search, update, and delete Atera tickets, alerts, contacts,
  and customers, and trigger recipes on new tickets and alerts.
---

# Atera

[Atera](https://www.atera.com/) is an IT management platform for managed service providers (MSPs) and IT teams. It combines helpdesk ticketing, remote monitoring and management of devices, alerts, and customer and contact management. The Atera connector creates, retrieves, searches, updates, and deletes records, adds ticket comments, and triggers on new tickets and alerts.

## API version

The Atera connector uses the [Atera API](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API).

## Install Atera from the community library

Complete the following steps to install the Atera connector from the [community library](https://www.workato.com/browse/connectors):

1. Open the recipe editor and search for a connector. Alternatively, you can search for a connector in the [community library](https://www.workato.com/browse/connectors).
   
   ![Search for recipe editor](/assets/search-on-recipe-editor.VrZpf8zl.png)_Search for community connectors in the recipe editor_
   
2. Select the community connector you plan to install.
   
3. Click **Install** to install the connector from the community library.
   
   ![Click install](/assets/install-connector.BXpGZP9K.png)_Click **Install**_
   
4. Select **Release connector**. Alternatively, select **Review code** to review and modify the connector code before releasing it to the workspace.
   
   ![Release connector](/assets/release-and-review.kWToLwmF.png)_Release the connector_
   
5. Summarize any changes you made to the connector, then click **Release** to allow workspace collaborators to use the connector in recipes.
   
   ![The Confirm release dialog](/assets/release.CpEhhA-6.png)_The **Confirm release** dialog_
   

## Connection setup

The Atera connector uses API key authentication. API access requires a paid Atera subscription and isn't available on the free trial.

### Atera setup

Complete the following steps to generate an Atera API key:

1. Log in to the [Atera portal](https://app.atera.com/) with an administrator account.
   
2. Go to **Admin > Data management > API**.
   
3. Click **Create new token**.
   
4. Select an expiration date for the token in the **Expiration** field.
   
5. Select any **IP restrictions**.
   
6. Assign scopes in the **Permissions** field.
   
7. Copy and save the token. This is your API key.
   

### Connect to Atera using an API key

Complete the following steps to connect to Atera in Workato:

1. Click **Create > Connection**.
   
2. Search for `Atera` and select it as your app.
   
3. Enter a name for your connection in the **Connection name** field.
   
   ![Atera connection setup](/assets/atera-connection-setup.CSYSItO4.png)_Atera connection setup_
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Enter your Atera API key in the **API key** field. Refer to [Atera setup](#atera-setup) for more information.
   
6. Click **Connect**.
