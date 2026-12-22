---
url: https://docs.workato.com/en/data-orchestration/data-pipeline-recipe/configure-notion.md
description: >-
  Set up Notion as a data pipeline source to extract pages, data sources,
  blocks, comments, and users from the Notion REST API and sync them to your
  destination.
---

# Configure Notion as a data pipeline source

Set up Notion as a data pipeline source to extract pages, data sources, blocks, comments, and users into your destination.

Use this guide to review the features and prerequisites, connect Notion as a data pipeline source, configure the pipeline, and understand the supported objects, sync modes, schema handling, sensitive data handling, and limitations.

## Features supported

The following features are supported when you use Notion as a pipeline source:

- **Cloud connectivity**: Connect to the Notion REST API over https with an OAuth 2.0 public integration or an API key from an internal integration. An on-prem agent isn't required. Refer to [Supported connection types](#supported-connection-types) for more information.
- **Object-level selection**: Select the Notion objects you plan to sync as separate tables in your destination. Refer to [Supported objects](#supported-objects) for the full list.
- **Full sync and incremental sync**: The `pages`, `data_sources`, `blocks`, and `comments` objects support incremental sync. The `users` object syncs in full on each run. Refer to [Sync modes](#sync-modes) for more information.
- **Delete tracking**: Full sync marks records deleted in Notion in your destination, and incremental sync does the same for `pages` and `data_sources`. Refer to [Delete tracking](#delete-tracking) for more information.
- **Custom property support**: Database properties you define in Notion sync as JSON in the `properties` column.
- **Schema drift detection and handling**: Detect and apply schema changes automatically with **Auto-sync new fields**, or keep the schema fixed with **Block new fields**.
- **Field-level data protection**: Hash or replicate sensitive fields as is before the data reaches your destination.
- **Configurable sync frequency**: Schedule syncs on a time-based interval or with a cron expression. The minimum supported interval is `15` minutes.

## Prerequisites

Connecting Notion as a data pipeline source requires:

- A Notion account with access to the workspace and pages you plan to sync
- A Notion integration with the required capabilities enabled. Refer to [Required capabilities](#required-capabilities) for the list.
- Credentials for your chosen authentication method. Refer to [Supported connection types](#supported-connection-types) for the credentials each method requires.

## Required capabilities

Enable the following capabilities on your Notion integration to sync the supported objects:

| Notion capability | Workato objects |
| --- | --- |
| Read content | `pages`, `data_sources`, `blocks` |
| Read content and Read comments | `comments` |
| Read user information | `users` |

**Read user information** without email addresses is sufficient to sync `users`. Notion returns email addresses in the `person` column if you grant the option that includes them.

> **ENABLE CAPABILITIES BEFORE YOU SYNC**
> 
> A connection without the **Read comments** capability extracts zero `comments` rows and doesn't return an error. Reconnect OAuth 2.0 connections after you change capabilities. Refer to [Restricted pages and missing capabilities](#restricted-pages-and-missing-capabilities) for more information.

## Supported connection types

Notion data pipelines support two authentication methods:

- **OAuth 2.0 (public integration)**: Authorize Workato to access your Notion workspace through a public integration. This method requires a custom OAuth profile. Refer to [Connect to Notion](#connect-to-notion) for setup steps.
- **API key (internal integration)**: Provide the integration token from an internal integration. The integration can access only the workspace it belongs to and the pages you share with it. Refer to [Connect to Notion](#connect-to-notion) for setup steps.

## Connect to Notion

Complete the following steps to connect Notion as a data pipeline source:

Connect to Notion

**OAuth 2.0 (public integration)**

Complete the following steps to connect Notion with OAuth 2.0:

- [Create a custom OAuth profile](#create-a-custom-oauth-profile): Store the credentials of a Notion public integration in Workato.
- [Connect to Notion with OAuth 2.0](#connect-to-notion-with-oauth-2-0): Create the connection in Workato.

### Create a custom OAuth profile

Complete the following steps to create a custom OAuth profile in Workato:

1. Go to **Tools > Custom OAuth profiles** in Workato and click **\+ New custom profile**.
   
2. Use the **Application** drop-down menu to select **Notion**.
   
3. Enter a name in the **Name** field. The name must follow these rules:
   
   - Can include spaces but no other special characters.
   - Must be unique for your account.
4. Click **Create new app**. Keep the Workato tab open.
   

Complete the following steps to generate a client ID and client secret in Notion:

1. Sign in to the Notion [Integrations Dashboard](https://www.notion.so/profile).
   
2. Click **Integrations** under **Listings**.
   
3. Click **\+ Create a new integration**.
   
4. Enter an **Integration name**.
   
5. Upload an icon to identify the integration.
   
6. Use the **Associated workspace** drop-down menu to scope the connection to a specific workspace.
   
7. Enter `https://www.workato.com/oauth/callback` in the **Redirect URIs** field.
   
8. Click **Create**.
   
9. Click **Configure integration settings** in the modal that appears.
   
10. Copy and save the **OAuth Client ID** and **OAuth Client Secret** for use in Workato.
    
    > **SAVE YOUR CREDENTIALS**
    > 
    > The client secret is only displayed once. If you lose it, you must refresh it or create a new integration.
    

Return to the Workato tab and enter the values in the **Client ID** and **Client secret** fields, then click **Save**. Refer to [Custom OAuth profiles](/en/custom-oauth-profiles) for more information.

### Connect to Notion with OAuth 2.0

Complete the following steps to create the connection in Workato:

1. Select **Create > Connection** or press C twice.
   
2. Search for `Notion` and select it as your app.
   
3. Enter a name in the **Connection name** field.
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Select **OAuth 2.0 (public integration)** in the **Authentication type** field.
   
6. Use the **Custom OAuth profile** drop-down menu to select the custom OAuth profile you created for Notion.
   
7. Select **Connect** to open Notion's authorization prompt.
   
8. Sign in to Notion and select the pages to share when Notion prompts you to authorize your integration. Workato displays a success message when the connection is established.
   

**API key (internal integration)**

Complete the following steps to connect Notion with an API key:

- [Generate an integration token](#generate-an-integration-token): Create an internal integration in Notion and copy its secret.
- [Connect to Notion with an API key](#connect-to-notion-with-an-api-key): Create the connection in Workato.

### Generate an integration token

Complete the following steps to generate an integration token in Notion:

1. Sign in to the Notion [Integrations Dashboard](https://www.notion.so/profile/integrations/public).
   
2. Select **Internal integrations**.
   
3. Select **Create a new integration**.
   
4. Enter an **Integration name**.
   
5. Upload an icon to identify the integration.
   
6. Use the **Associated workspace** drop-down menu to scope the connection to a specific workspace.
   
7. Click **Create**.
   
8. Click **Configure integration settings** in the modal that appears.
   
9. Copy and save the **Internal integration secret** for use in Workato.
   

An internal integration can read only the pages and databases that you share with it, and their child pages. Share each top-level page or database you plan to sync with the integration in Notion. Workato can't sync pages that you don't share.

### Connect to Notion with an API key

Complete the following steps to create the connection in Workato:

1. Select **Create > Connection** or press C twice.
   
2. Search for `Notion` and select it as your app.
   
3. Enter a name in the **Connection name** field.
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Select **API key (internal integration)** in the **Authentication type** field.
   
6. Paste the internal integration secret you copied from Notion into the **Integration token** field.
   
7. Select **Connect** to verify and save the connection. Workato displays a success message when the connection is established.
   

## Configure the pipeline

Complete the following steps to configure Notion as your data pipeline source:

1. Select **Create > Data pipeline** or press C+I.
   
2. Enter a name for the data pipeline in the **Data pipeline name** field.
   
   ![Data pipeline setup](/assets/set-up-pipeline.Cxx6hIk2.png)_Data pipeline setup_
   
3. Use the **Location** drop-down menu to select the project where you plan to store the data pipeline.
   
4. Click **Start building**.
   
5. Click the **Extract new/updated records from source app** trigger. This trigger defines how the pipeline retrieves data from Notion.
   
   ![Configure the Extract new/updated records from source app trigger](/assets/choose-source-app.B2OOUpgY.png)_Configure the Extract new/updated records from source app trigger_
   
6. Use the **Your Connected Source Apps** drop-down menu to select **Notion**.
   
7. Choose the Notion connection you plan to use for this pipeline. Alternatively, click **\+ New connection** to create a new connection.
   
8. Click **Add object** to open the **Add new objects** panel.
   
9. Search or browse the list of available Notion objects, select the objects you plan to sync, and click **Add**.
   
10. Optional. Click the gear icon next to an object to open its **Sync mode** settings. Use the **Sync mode** drop-down menu to select **Full sync** or **Incremental**, then click **Save**.
    
11. Review and customize the schema for each selected object. The pipeline automatically fetches an object's schema when you select it. This ensures the destination matches the source.
    
    Expand an object to view associated fields. Keep all fields selected to extract all available data, or deselect specific fields to exclude them from data extraction and schema replication.
    
12. Optional. Configure field-level data protection by expanding an object and choosing how to handle each field:
    
    - **Replicate as is**: Data values at the source replicate identically to the destination.
    - **Hash**: Hash sensitive data values in the field before syncing to your destination.
    
    Workato recommends hashing personally identifiable information (PII) and other sensitive fields. Refer to [Sensitive data handling](#sensitive-data-handling) for a list of fields that commonly contain PII.
    
13. Click **Add object** again to add more objects. Repeat this step to include additional Notion objects in your pipeline.
    
14. Use the **Choose how to handle schema changes** drop-down menu to select a schema drift handling option:
    
    - **Auto-sync new fields**: Automatically detects and syncs new fields added in the source.
    - **Block new fields**: Keeps the schema fixed after the pipeline starts. You must add new fields manually. This option may cause the destination to fall out of sync if the source schema updates.
    
    Refer to [Schema replication and schema drift management](/en/data-orchestration/data-pipeline-recipe/concepts#schema-drift) for more information.
    
15. Optional. Enter a value in the **Concurrency limit** field to cap the number of concurrent operations. Leave the field blank to use the default quota set by Workato. The maximum value you can enter is `100`. Notion pipelines run no more than `5` concurrent operations regardless of the value you enter.
    
16. Choose either a standard time-based schedule or define a custom cron expression in the **Frequency** field. This determines how often the pipeline syncs data from Notion to the destination.
    
    **Time-based schedule**
    
    1. Select the **Time unit**, such as **Minutes**, **Hours**, or **Days**.
       
    2. Specify the sync interval in the **Trigger every** field.
       
       For example, the pipeline syncs every 6 hours if you select **Hours** as the **Time unit** and enter `6` in the **Trigger every** field.
       
       The minimum interval you can set is 15 minutes.
       
    3. Select a start date for the historical data sync in the **When first started, this pipeline should pick up records from** field. This defines the earliest date from which the pipeline extracts records. The pipeline picks up all available records from the source if you leave this field blank.
       
       You can't change this value after you run the pipeline.
       
    4. Click **Save** to save your progress before you [configure your data pipeline destination](/en/data-orchestration/data-pipeline-recipe/configure-pipeline-destinations#configure‒how‒data‒is‒loaded‒in‒the‒workato‒data‒pipeline).
       
    
    **Cron-based scheduling**
    
    1. Use the **Time unit** drop-down menu to select **Custom schedule**.
       
    2. Enter an expression in the **Cron expression** field using the format:
       
       ```text
       [minute] [hour] [day of month] [month] [day of week]
       ```
       
       The minimum interval for cron schedules is 15 minutes.
       
       For example, enter the following expression to sync every day at 8:00 AM UTC:
       
       ```text
       0 8 * * *
       ```
       
    3. Optional. Select a **Timezone** for the cron expression. Leave blank to use `Etc/UTC`.
       
    4. Select a start date for the historical data sync in the **When first started, this pipeline should pick up records from** field. This defines the earliest date from which the pipeline extracts records. The pipeline picks up all available records from the source if you leave this field blank.
       
       You can't change this value after you run the pipeline.
       
    5. Click **Save** to save your progress before you [configure your data pipeline destination](/en/data-orchestration/data-pipeline-recipe/configure-pipeline-destinations#configure‒how‒data‒is‒loaded‒in‒the‒workato‒data‒pipeline).
       
    

## Supported objects

Notion data pipelines sync data from the Notion REST API. The following table lists the supported objects. Each object syncs as a separate table in your destination:

| Object | Sync mode | Delete tracking | Notes |
| --- | --- | --- | --- |
| `pages` | Full sync, incremental | Yes | Standalone pages and database rows. Database properties sync in the `properties` column. |
| `data_sources` | Full sync, incremental | Yes | The data sources that hold your database rows. |
| `blocks` | Full sync, incremental | Full sync only | Content blocks of each page. Re-syncs when the parent page changes. Refer to [Limitations](#limitations). |
| `comments` | Full sync, incremental | Full sync only | Comments on each page. Re-syncs when the parent page changes. |
| `users` | Full sync | Yes | Workspace members and bots. Contains PII. |

## Sync modes

Notion data pipelines support full sync and incremental sync. You can choose either mode for each object that supports both. Refer to the [Supported objects](#supported-objects) table to see the sync modes for each object.

### Full sync

A full sync reads all available records from Notion for the selected object on every run. The `users` object uses full sync, because Notion doesn't provide a last-edited timestamp for users.

Every Notion object has a primary key, so a full sync merges records into the existing destination table and records deleted in Notion stay in the table.

### Incremental sync

An incremental sync extracts only records that changed since the last successful run. The first run starts from the date you set in the **When first started, this pipeline should pick up records from** field. The pipeline extracts all available records if you leave the field blank. The pipeline compares each record's last edited time with that date. For `blocks` and `comments`, it uses the last edited time of the parent page.

- **`pages`** and **`data_sources`**: Use the last edited time of each record as the incremental cursor.
- **`blocks`** and **`comments`**: Re-read every block or comment on each page whose last edited time is after the cursor. The pipeline doesn't extract only the blocks or comments that changed within the page.

### Delete tracking

Delete tracking depends on the sync mode:

- **Full sync**: Workato compares each run against the previous sync and marks records that no longer appear in Notion as deleted in the destination. This applies to every object, including `users`, which always uses full sync.
- **Incremental sync**: The pipeline also reads the `pages` and `data_sources` items you moved to the trash since the previous run. These records sync with `in_trash` and `_workato_is_deleted` set to `true`. Deletions aren't detected for `blocks` and `comments`, so deleted blocks and comments stay in your destination until you switch the object to full sync.

Refer to [Synthetic columns](#synthetic-columns) for the destination column this sets.

## Schema and data type handling

The following considerations apply to schema and data types when you sync data from Notion:

### Custom properties

Database rows have properties that you define in Notion, such as `title`, `select`, `status`, `relation`, `people`, `date`, and `created_time` properties. Each property has a type that determines the structure of its value. All properties sync together as JSON in the `properties` column of the `pages` table. Workato doesn't flatten properties into separate columns by type. Standalone pages contain only the `title` property.

### Nested and list-valued fields

Nested objects and arrays, such as `parent`, `created_by`, `cover`, `icon`, `title`, `description`, and `rich_text`, sync as JSON in a single column. Workato doesn't flatten these fields.

### Block content

The `content` column of the `blocks` table contains the block's type-specific payload as JSON. The `type` column identifies the block type, such as a paragraph, heading, or to-do item. The `parent_page_id` column contains the ID of the page that the block belongs to.

### Timestamps

`created_time` and `last_edited_time` sync as timestamps with a time zone.

### Synthetic columns

Workato adds the following synthetic column to destination tables:

| Column | Type | Purpose |
| --- | --- | --- |
| `_workato_is_deleted` | Boolean | Set to `true` for records Workato detects as deleted. Refer to [Delete tracking](#delete-tracking) for more information. |

## Sensitive data handling

Notion objects can contain PII and other sensitive information, including user details and free-form content that your team writes in pages and comments. The following objects commonly contain sensitive fields:

| Object | Sensitive fields |
| --- | --- |
| `users` | `name`, `avatar_url`, `person` |
| `pages` | `properties` |
| `data_sources` | `title`, `description`, `properties` |
| `blocks` | `content` |
| `comments` | `rich_text` |

The `person` column of the `users` table contains email addresses if the integration has the **Read user information** capability with email addresses. The `properties`, `content`, and `rich_text` columns contain whatever your team enters in Notion, so they can contain PII depending on your workspace.

Use the **Hash** option in field-level data protection during pipeline configuration to protect PII before it reaches your destination. Refer to the [Configure the pipeline](#configure-the-pipeline) steps for more information.

## Limitations

The following limitations apply when you use Notion as a data pipeline source:

### Pages must be shared with the integration

Workato syncs only the pages that your Notion integration can access. Share each page or database you plan to sync with an internal integration in Notion. OAuth 2.0 connections can access only the pages the authorizing user grants during authorization. Refer to [Connect to Notion](#connect-to-notion) for setup steps.

### Restricted pages and missing capabilities

The pipeline reads `blocks` and `comments` one page at a time. The pipeline skips a page, extracts no rows for it, and continues with the next page if Notion rejects the request with a `restricted_resource` error. Notion returns this error for pages it manages itself, such as the People directory that OAuth 2.0 connections can see.

Notion returns the same error when the integration is missing a capability. A connection without **Read comments** extracts zero `comments` rows and doesn't report an error. A connection without **Read content** fails the sync with a permission error, because the pipeline finds pages through Notion's search.

Check that the integration has **Read comments** enabled if the `comments` table stays empty. Reconnect OAuth 2.0 connections after you change capabilities.

Permission errors on any other request fail the sync with the following message:

```text
Notion integration does not have permission to access this resource.
Notion reports: <message>.
Ensure the required capabilities are enabled and pages are shared with
the integration.
```

### Only top-level blocks sync

The `blocks` object contains the blocks directly under each page. Blocks nested inside other blocks, such as the content of a toggle, don't sync.

### Minimum sync frequency

The minimum supported sync interval is `15` minutes.
