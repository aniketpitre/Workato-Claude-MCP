---
url: >-
  https://docs.workato.com/en/data-orchestration/data-pipeline-recipe/configure-workfront.md
description: >-
  Configure Adobe Workfront as a data pipeline source to extract and sync
  project, task, time, resource, and custom form records to your destination.
---

# Configure Workfront as a data pipeline source

Set up Adobe Workfront as a data pipeline source to extract project, task, time tracking, resource, and custom form records into your destination.

Use this guide to set up a connection, configure your pipeline, add objects, review sync behavior, and understand known limitations.

## Features supported

The following features are supported when you use Workfront as a pipeline source:

- **Cloud connectivity**: Connect to your Workfront instance over HTTPS through `https://<subdomain>.my.workfront.com`. On-prem agents aren't required.
- **Full sync and incremental sync**: Supports full sync for every object and incremental sync for supported objects. Refer to [Sync modes](#sync-modes) for more information.
- **Object-level selection**: Select Workfront objects to sync as separate tables in your destination. Refer to [Supported objects](#supported-objects) for the full list.
- **Custom form data**: Sync custom form fields as individual columns on supported objects, or as rows in dedicated metadata tables for portfolios, programs, and projects. Refer to [Custom form data](#custom-form-data) for more information.
- **Delete tracking**: Detect records deleted in Workfront and mark them as deleted in your destination when an object runs in full sync mode. Refer to [Delete tracking](#delete-tracking) for more information.
- **Schema drift detection and handling**: Detect and apply schema changes automatically with **Auto-sync new fields**, or keep the schema fixed with **Block new fields**.
- **Field-level data protection**: Hash or replicate sensitive fields as is before the data reaches your destination.
- **Configurable sync frequency**: Schedule syncs on a time-based interval or with a cron expression. The minimum supported interval is 15 minutes.

## Prerequisites

Connecting Workfront as a data pipeline source requires:

- A Workfront account and the subdomain of your Workfront instance, such as `mycompany` in `https://mycompany.my.workfront.com`
- Credentials for your chosen authentication method:
  - **OAuth web app**: The client ID and client secret of an OAuth Web App credential for the Workfront API in Adobe Developer Console. Set the credential's redirect URI to `https://www.workato.com/oauth/callback`. Refer to [Migrate from Workfront OAuth2 apps to Adobe Developer Console](https://experienceleague.adobe.com/en/docs/workfront/using/administration-and-setup/configure-integrations/migrate-oauth2-to-developer-console) in the Adobe Workfront documentation to create the credential.
  - **API key**: A Workfront API key. Refer to [Manage API keys](https://experienceleague.adobe.com/en/docs/workfront/using/administration-and-setup/manage-wf/security/manage-api-keys) in the Adobe Workfront documentation to generate or manage API keys.

> **REQUIRED PERMISSIONS**
> 
> The connection inherits the access level of the Workfront user who authorizes it or owns the API key. Use a System Administrator account or a privilege level with view access for objects you plan to sync. Syncing an object the user can't view fails with a permissions error.

## Supported connection types

Workfront data pipelines support the following authentication methods:

- **OAuth web app**: Authorize the connection through an OAuth Web App credential in Adobe Developer Console.
- **API key**: Authenticate with a Workfront API key. The connection uses the access level of the user who generated the key.

> **USE OAUTH WEB APP OR API KEY CONNECTIONS**
> 
> The **Authentication type** drop-down menu also lists **Legacy OAuth code grant** and **OAuth server-to-server**, which work only for recipes. A pipeline that uses a connection with either authentication type fails with an error. Create a separate connection with **OAuth web app** or **API key** for your pipeline.

## Connect to Workfront

Complete the following steps to connect to Workfront:

Connect to Workfront

**OAuth web app**

1. Select **Create > Connection** or press C twice.
   
2. Search for `Workfront` and select it as your app.
   
3. Enter a name in the **Connection name** field.
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Use the **Authentication type** drop-down menu to select **OAuth web app**.
   
6. Enter the client ID of your OAuth Web App credential in the **Client ID** field. You can find it in Adobe Developer Console under **Projects > your project > Credentials**.
   
7. Enter the client secret of your OAuth Web App credential in the **Client secret** field.
   
8. Enter your Workfront subdomain in the **Subdomain** field. For example, enter `mycompany.my` if your Workfront URL is `https://mycompany.my.workfront.com`, or `mycompany.preview` for a Workfront preview instance.
   
9. Enter the Workfront API version in the **API version** field. The field defaults to `19.0`. Refer to the Adobe [API versioning and support schedule](https://experienceleague.adobe.com/en/docs/workfront/using/adobe-workfront-api/api-notes/api-version-support-schedule) for supported versions.
   
10. Optional. Use the **Account timezone** drop-down menu to select the time zone of your Workfront account. Recipes that use this connection convert date and time fields to this time zone. Data pipelines sync timestamps in UTC and ignore this setting.
    
11. Select **Connect**, then sign in to Adobe and authorize Workato when prompted. Workato displays a success message when the connection is established.
    

**API key**

1. Select **Create > Connection** or press C twice.
   
2. Search for `Workfront` and select it as your app.
   
3. Enter a name in the **Connection name** field.
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Use the **Authentication type** drop-down menu to select **API key**.
   
6. Enter your Workfront API key in the **API key** field.
   
7. Enter your Workfront subdomain in the **Subdomain** field. For example, enter `mycompany.my` if your Workfront URL is `https://mycompany.my.workfront.com`, or `mycompany.preview` for a Workfront preview instance.
   
8. Enter the Workfront API version in the **API version** field. The field defaults to `19.0`. Refer to the Adobe [API versioning and support schedule](https://experienceleague.adobe.com/en/docs/workfront/using/adobe-workfront-api/api-notes/api-version-support-schedule) for supported versions.
   
9. Optional. Use the **Account timezone** drop-down menu to select the time zone of your Workfront account. Recipes that use this connection convert date and time fields to this time zone. Data pipelines sync timestamps in UTC and ignore this setting.
   
10. Select **Connect** to verify and save the connection. Workato displays a success message when the connection is established.
    

## Configure the pipeline

Complete the following steps to configure Workfront as your data pipeline source:

1. Select **Create > Data pipeline** or press C+I.
   
2. Enter a name for the data pipeline in the **Data pipeline name** field.
   
   ![Data pipeline setup](/assets/set-up-pipeline.Cxx6hIk2.png)_Data pipeline setup_
   
3. Use the **Location** drop-down menu to select the project where you plan to store the data pipeline.
   
4. Click **Start building**.
   
5. Click the **Extract new/updated records from source app** trigger. This trigger defines how the pipeline retrieves data from Workfront.
   
   ![Configure the Extract new/updated records from source app trigger](/assets/choose-source-app.B2OOUpgY.png)_Configure the Extract new/updated records from source app trigger_
   
6. Use the **Your Connected Source Apps** drop-down menu to select **Workfront**.
   
7. Choose the Workfront connection you plan to use for this pipeline. Alternatively, click **\+ New connection** to create a new connection.
   
8. Click **Add object** to open the **Add new objects** panel.
   
9. Search or browse the list of available Workfront objects, select the objects you plan to sync, and click **Add**.
   
10. Optional. Click the settings icon next to an object and use the **Sync mode** drop-down menu to select a sync mode. Objects that support incremental sync are listed in [Supported objects](#supported-objects). Every other object supports full sync only. Refer to [Sync modes](#sync-modes) for more information.
    
11. Review and customize the schema for each selected object. The pipeline automatically fetches an object's schema when you select it. This ensures the destination matches the source.
    
    Expand an object to view associated fields. Keep all fields selected to extract all available data, or deselect specific fields to exclude them from data extraction and schema replication.
    
12. Optional. Configure field-level data protection by expanding an object and choosing how to handle each field:
    
    - **Replicate as is**: Data values at the source replicate identically to the destination.
    - **Hash**: Hash sensitive data values in the field before syncing to your destination.
    
    Workato recommends hashing personally identifiable information (PII) and other sensitive fields. Refer to [Sensitive data handling](#sensitive-data-handling) for a list of fields that commonly contain PII.
    
13. Click **Add object** again to add more objects. Repeat this step to include additional Workfront objects in your pipeline.
    
14. Use the **Choose how to handle schema changes** drop-down menu to select a schema drift handling option:
    
    - **Auto-sync new fields**: Automatically detects and syncs new fields added in the source.
    - **Block new fields**: Keeps the schema fixed after the pipeline starts. You must add new fields manually. This option may cause the destination to fall out of sync if the source schema updates.
    
    Refer to [Schema replication and schema drift management](/en/data-orchestration/data-pipeline-recipe/concepts#schema-drift) for more information.
    
15. Optional. Enter a value in the **Concurrency limit** field to cap the number of concurrent operations. Leave the field blank to use the default limit set by Workato. Workfront pipelines run at no more than `3` concurrent operations, even if the field hint shows a higher limit.
    
16. > **START DATE SCOPE**
    > 
    > The **When first started, this pipeline should pick up records from** field applies only to objects that support incremental sync. Most of these objects filter on `lastUpdateDate`, and `Journal Entries` filters on `entryDate`. Full-sync-only objects read all available records.
    
    Choose either a standard time-based schedule or define a custom cron expression in the **Frequency** field. This determines how often the pipeline syncs data from Workfront to the destination.
    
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

Workfront data pipelines sync data from the Workfront REST API. Each object syncs as a separate table in your destination. The **Delete tracking** column describes incremental sync for objects that support it. Refer to [Delete tracking](#delete-tracking) for how these objects track deletes in full sync. The following tables list the supported objects, grouped by category:

### Projects and work

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Portfolio` | Full sync, incremental | No |
| `Program` | Full sync, incremental | No |
| `Project` | Full sync, incremental | No |
| `Task` | Full sync, incremental | No |
| `Issue` | Full sync, incremental | No |
| `Document` | Full sync, incremental | No |
| `Assignment` | Full sync | Yes (destination-inferred) |
| `Baseline` | Full sync | Yes (destination-inferred) |
| `Milestone` | Full sync | Yes (destination-inferred) |
| `Work Item` | Full sync | Yes (destination-inferred) |

### Time and expenses

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Hour` | Full sync, incremental | No |
| `Timesheet` | Full sync, incremental | No |
| `Expense` | Full sync, incremental | No |
| `Hour Type` | Full sync | Yes (destination-inferred) |
| `Rate` | Full sync | Yes (destination-inferred) |
| `Reserved Time` | Full sync | Yes (destination-inferred) |
| `Timesheet Profile` | Full sync | Yes (destination-inferred) |

### People and resources

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `User` | Full sync, incremental | No |
| `Resource Pool` | Full sync, incremental | No |
| `Calendar` | Full sync | Yes (destination-inferred) |
| `Group` | Full sync | Yes (destination-inferred) |
| `Legacy Resource Pool` | Full sync | Yes (destination-inferred) |
| `Reportable Budgeted Hour` | Full sync | Yes (destination-inferred) |
| `Resource Manager` | Full sync | Yes (destination-inferred) |
| `Resource Planner Filter` | Full sync | Yes (destination-inferred) |
| `Role` | Full sync | Yes (destination-inferred) |
| `Team` | Full sync | Yes (destination-inferred) |

### Custom form metadata

`Portfolio Metadata`, `Program Metadata`, and `Project Metadata` contain one row for each custom form field on each portfolio, program, or project. Refer to [Custom form data](#custom-form-data) for more information.

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Portfolio Metadata` | Full sync | Yes (destination-inferred) |
| `Program Metadata` | Full sync | Yes (destination-inferred) |
| `Project Metadata` | Full sync | Yes (destination-inferred) |

### Audit trail

`Journal Entries` contains the field-level change history that Workfront records for tracked fields. The object list labels the field-level change history as an audit trail table with high volume.

> **JOURNAL ENTRIES REQUIRE FIELD TRACKING**
> 
> Workfront records journal entries only for fields that a Workfront admin configures for tracking under **Setup > Interface > Update Feeds**. `Journal Entries` syncs zero rows if no fields are tracked. This table can grow to millions of rows on active Workfront instances. Select `Journal Entries` only if you need audit trail data.

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Journal Entries` | Full sync, incremental | No |

## Sync modes

Workfront data pipelines support full sync and incremental sync. The sync mode is configured per object when you add it to your pipeline.

### Full sync

A full sync reads and merges all Workfront records for the selected object into the destination table by primary key. For objects that support incremental sync, a full sync reads only records on or after the pipeline start date, if you set one.

Objects listed with only **Full sync** in the [Supported objects](#supported-objects) tables read every record on each run. `Assignment`, `Reserved Time`, and `Baseline` can't sync incrementally because the Workfront API rejects modification date filters on them. `Assignment` can contain many records, so it may take more time to sync. Refer to [Assignment supports full sync only](#assignment-supports-full-sync-only) for more information.

### Incremental sync

An incremental sync extracts only records that changed since the last successful run. `Portfolio`, `Program`, `Project`, `Task`, `Issue`, `Document`, `Hour`, `Timesheet`, `Expense`, `User`, and `Resource Pool` filter on the `lastUpdateDate` field, which captures both new and updated records.

`Journal Entries` filters on the `entryDate` field. Workfront doesn't change journal entries after it creates them, so each incremental sync adds new entries only.

Refer to the [Supported objects](#supported-objects) tables to see the sync mode for each object.

### Delete tracking

Delete tracking depends on the object's sync mode:

- **Full-sync objects**: Marked **Yes (destination-inferred)**. Workato compares each run's complete record set against the previous run and marks records that no longer appear in Workfront as deleted in your destination.
- **Incremental-capable objects in incremental sync**: Marked **No** in the [Supported objects](#supported-objects) tables. An incremental run reads only changed records, and Workfront doesn't expose deleted records, so deleted records remain in your destination.
- **Incremental-capable objects in full sync**: Workato marks records that the full sync doesn't read as deleted in your destination. The full sync reads records on or after the pipeline start date, and `lastUpdateDate` and `entryDate` only move forward, so a record that has already synced stays inside the window. Records before the start date never sync.

`User` includes the Workfront `isActive` field as a regular column. Deactivated users remain in your destination with `isActive` set to `false`. Workato doesn't use this field for delete tracking.

## Schema and data type handling

The following considerations apply to schema and data types when you sync data from Workfront:

### Custom form data

`Portfolio`, `Program`, `Project`, `Task`, `Issue`, `Document`, `Timesheet`, `Expense`, and `User` sync each custom form field as its own column. The column name is `custom_field_` followed by the field's API name, such as `custom_field_project_budget`, and the field list shows the field's display label. Workato adds a short suffix to the column name when the API name contains characters other than lowercase letters, numbers, and underscores, or is too long.

Custom field columns use the following data types:

- **Number fields**: Decimal columns with 18 decimal places.
- **Currency fields**: Decimal columns with 6 decimal places.
- **Date fields**: Timestamp columns in UTC.
- **Checkbox and multi-select fields**: String columns. Multiple selected values sync as a JSON array.
- **Other fields**: String columns.

Your schema drift setting controls custom fields that are added after the pipeline starts. **Auto-sync new fields** adds them as columns, and **Block new fields** excludes them.

**Block new fields** excludes only new custom field columns on these objects. A new custom field on a portfolio, program, or project still appears as rows in `Portfolio Metadata`, `Program Metadata`, and `Project Metadata`.

`Portfolio Metadata`, `Program Metadata`, and `Project Metadata` contain the same custom form values as rows. Each table has the following columns:

| Column | Description |
| --- | --- |
| `parent_id` | The ID of the portfolio, program, or project. Part of the primary key. |
| `field_name` | The custom form field key, such as `DE:Business Unit`. Part of the primary key. |
| `field_value` | The field value as a string. Workato serializes nested values as JSON strings. |

### Timestamps

Workfront returns timestamps in your Workfront account's time zone. Workato converts timestamp fields, such as `lastUpdateDate` and `entryDate`, to UTC and syncs them as timestamp columns with a time zone. Incremental syncs also compare `lastUpdateDate` and `entryDate` in UTC. The **Account timezone** connection setting applies only to recipes that use the connection, so it doesn't affect pipeline timestamps or incremental syncs.

### Nested fields

`hourTypes` on `Timesheet Profile` syncs as a JSON-formatted string. Use your destination's JSON functions to query it.

## Sensitive data handling

Workfront objects can contain PII and financial data. The following objects commonly contain sensitive fields:

| Object | Sensitive fields |
| --- | --- |
| `User` | `name`, `emailAddr`, `lastLoginDate` |
| `Hour` | `ownerID` |
| `Rate` | `rateValue` |
| `Journal Entries` | `oldTextVal`, `newTextVal` |
| `Portfolio Metadata`, `Program Metadata`, `Project Metadata` | `field_value` |
| Objects with custom forms | `custom_field_*` columns |

`Journal Entries` stores the previous and new values of each tracked field, so it can contain the same data as the tracked fields. Custom form fields can contain any data your organization collects, including personal data.

Use the **Hash** option in field-level data protection during pipeline configuration to protect PII before it reaches your destination. Refer to the [Configure the pipeline](#configure-the-pipeline) steps for more information.

## Limitations

The following limitations apply when you use Workfront as a data pipeline source:

### Assignment supports full sync only

`Assignment` reads every assignment in your Workfront instance on each sync, because the Workfront API doesn't support filtering assignments by modification date. Sync time grows with your total number of assignments. Use a longer sync interval for pipelines that include `Assignment` on instances with many tasks and issues.

### Documents sync metadata only

`Document` syncs file metadata, such as the document name, owner, and the object it's attached to. File content doesn't sync.

### Custom field API name changes create new columns

A custom field keeps its column when an admin changes its display label in Workfront. Changing the field's API name creates a new column, which your schema drift setting adds or blocks, and the previous column stops receiving values. `Portfolio Metadata`, `Program Metadata`, and `Project Metadata` add rows with the new API name and mark rows with the previous name as deleted on the next sync. Update destination queries that reference the previous column or name.

### Minimum sync frequency

The minimum supported sync interval is 15 minutes.
