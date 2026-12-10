---
url: >-
  https://docs.workato.com/en/data-orchestration/data-pipeline-recipe/configure-bigcommerce.md
description: >-
  Configure BigCommerce as a data pipeline source to extract and sync catalog,
  order, customer, pricing, and store records to your destination.
---

# Configure BigCommerce as a data pipeline source

Set up BigCommerce as a data pipeline source to extract catalog, order, customer, pricing, and store records into your destination.

Use this guide to create a BigCommerce API account, set up a connection, configure your pipeline, add objects, review sync behavior, and understand known limitations.

## Features supported

The following features are supported when you use BigCommerce as a pipeline source:

- **Cloud connectivity**: Connect to your BigCommerce store over HTTPS through `https://api.bigcommerce.com`. On-prem agents aren't required.
- **Full sync and incremental sync**: Supports full sync for every object and incremental sync on `date_modified` for six objects. Refer to [Sync modes](#sync-modes) for more information.
- **Object-level selection**: Select BigCommerce objects to sync as separate tables in your destination. Refer to [Supported objects](#supported-objects) for the full list.
- **Delete tracking**: Detect records deleted in BigCommerce and mark them as deleted in your destination when an object runs in full sync mode. Refer to [Delete tracking](#delete-tracking) for more information.
- **Schema drift detection and handling**: Detect and apply schema changes automatically with **Auto-sync new fields**, or keep the schema fixed with **Block new fields**.
- **Field-level data protection**: Hash or replicate sensitive fields as is before the data reaches your destination.
- **Configurable sync frequency**: Schedule syncs on a time-based interval or with a cron expression. The minimum supported interval is 15 minutes.

## Prerequisites

Connecting BigCommerce as a data pipeline source requires:

- A BigCommerce store and access to its control panel
- The store hash and access token from a store-level API account with read-only scopes. Refer to [Create a BigCommerce API account](#create-a-bigcommerce-api-account) for setup steps.
- A BigCommerce Performance plan to sync `Price Lists` and `Price List Records`. The API account scopes alone don't grant access to these objects, and syncing them on a plan without price lists fails with a permissions error.

## Create a BigCommerce API account

Create a store-level API account in your BigCommerce control panel before you create the connection in Workato. Go to **Settings > API > Store-level API accounts** in the control panel and create an API account with the read-only scopes listed in [Required scopes](#required-scopes). Copy the access token after you save the API account.

Refer to [BigCommerce's API accounts documentation](https://docs.bigcommerce.com/developer/docs/overview/api-fundamentals/api-accounts) for steps to create and manage store-level API accounts.

### Required scopes

Set each of the following scopes to **read-only** to sync the supported BigCommerce objects:

| BigCommerce scope | Workato objects |
| --- | --- |
| **Information & Settings** | `Store Information`. Required for every connection, because Workato reads it to verify the connection before each operation. |
| **Products** | `Products`, `Variants`, `Categories`, `Brands`, `Price Lists`, `Price List Records` |
| **Orders** | `Orders`, `Order Line Items`, `Order Shipping Addresses`, `Order Coupons`, `Order Shipments`, `Order Taxes`, `Order Refunds`, `Order Statuses` |
| **Order Transactions** | `Order Transactions` |
| **Customers** | `Customers`, `Customer Addresses`, `Customer Groups`, `Subscribers` |
| **Marketing** | `Coupons` |
| **Channel Settings** | `Channels` |

> **ORDER TRANSACTIONS REQUIRES ITS OWN SCOPE**
> 
> The **Orders** scope doesn't grant access to `Order Transactions`. Syncing `Order Transactions` with a token that lacks the **Order Transactions** scope fails with a permissions error instead of returning an empty table.

## Connect to BigCommerce

Complete the following steps to connect to BigCommerce:

Connect to BigCommerce

1. Select **Create > Connection** or press C twice.
   
2. Search for `BigCommerce` and select it as your app.
   
3. Enter a name in the **Connection name** field.
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Enter your store hash in the **Store hash** field. The store hash is the unique identifier in your store control panel URL, such as `abc123` in `https://store-abc123.mybigcommerce.com`. Enter the hash only, not the full URL.
   
6. Paste the access token from your BigCommerce API account into the **Access token** field.
   
7. Select **Connect** to verify and save the connection. Workato displays a success message when the connection is established.
   

## Configure the pipeline

Complete the following steps to configure BigCommerce as your data pipeline source:

1. Select **Create > Data pipeline** or press C+I.
   
2. Enter a name for the data pipeline in the **Data pipeline name** field.
   
   ![Data pipeline setup](/assets/set-up-pipeline.Cxx6hIk2.png)_Data pipeline setup_
   
3. Use the **Location** drop-down menu to select the project where you plan to store the data pipeline.
   
4. Click **Start building**.
   
5. Click the **Extract new/updated records from source app** trigger. This trigger defines how the pipeline retrieves data from BigCommerce.
   
   ![Configure the Extract new/updated records from source app trigger](/assets/choose-source-app.B2OOUpgY.png)_Configure the Extract new/updated records from source app trigger_
   
6. Use the **Your Connected Source Apps** drop-down menu to select **BigCommerce**.
   
7. Choose the BigCommerce connection you plan to use for this pipeline. Alternatively, click **\+ New connection** to create a new connection.
   
8. Click **Add object** to open the **Add new objects** panel.
   
9. Search or browse the list of available BigCommerce objects, select the objects you plan to sync, and click **Add**.
   
10. Optional. Click the settings icon next to an object to configure how the object syncs. Use the **Sync mode** drop-down menu to select a sync mode. `Products`, `Orders`, `Customers`, `Subscribers`, `Price Lists`, and `Price List Records` support full sync and incremental sync. Every other object supports full sync only. Refer to [Sync modes](#sync-modes) for more information.
    
11. Review and customize the schema for each selected object. The pipeline automatically fetches an object's schema when you select it. This ensures the destination matches the source.
    
    Expand an object to view associated fields. Keep all fields selected to extract all available data, or deselect specific fields to exclude them from data extraction and schema replication.
    
12. Optional. Configure field-level data protection by expanding an object and choosing how to handle each field:
    
    - **Replicate as is**: Data values at the source replicate identically to the destination.
    - **Hash**: Hash sensitive data values in the field before syncing to your destination.
    
    Workato recommends hashing personally identifiable information (PII) and other sensitive fields. Refer to [Sensitive data handling](#sensitive-data-handling) for a list of fields that commonly contain PII.
    
13. Click **Add object** again to add more objects. Repeat this step to include additional BigCommerce objects in your pipeline.
    
14. Use the **Choose how to handle schema changes** drop-down menu to select a schema drift handling option:
    
    - **Auto-sync new fields**: Automatically detects and syncs new fields added in the source.
    - **Block new fields**: Keeps the schema fixed after the pipeline starts. You must add new fields manually. This option may cause the destination to fall out of sync if the source schema updates.
    
    Refer to [Schema replication and schema drift management](/en/data-orchestration/data-pipeline-recipe/concepts#schema-drift) for more information.
    
15. Optional. Enter a value in the **Concurrency limit** field to cap the number of concurrent operations. Leave the field blank to use the default limit set by Workato. BigCommerce pipelines run at no more than `5` concurrent operations, even if the field hint shows a higher limit.
    
16. Choose either a standard time-based schedule or define a custom cron expression in the **Frequency** field. This determines how often the pipeline syncs data from BigCommerce to the destination.
    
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
       
    
    > **START DATE SCOPE**
    > 
    > The **When first started, this pipeline should pick up records from** field applies only to `Products`, `Orders`, `Customers`, `Subscribers`, `Price Lists`, and `Price List Records`, which filter on `date_modified`. Every other object syncs all available records.
    

## Supported objects

BigCommerce data pipelines sync data from the BigCommerce REST API. Each object syncs as a separate table in your destination. The **Delete tracking** column describes incremental sync for objects that support it. Refer to [Delete tracking](#delete-tracking) for how these objects track deletes in full sync. The following tables list the supported objects, grouped by category:

### Catalog

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Products` | Full sync, incremental | No |
| `Variants` | Full sync | Yes (destination-inferred) |
| `Categories` | Full sync | Yes (destination-inferred) |
| `Brands` | Full sync | Yes (destination-inferred) |

### Orders

`Order Line Items`, `Order Shipping Addresses`, `Order Coupons`, `Order Shipments`, `Order Taxes`, and `Order Transactions` read the child records of every order in your store on each sync. Refer to [Order child objects read every order](#order-child-objects-read-every-order) for more information.

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Orders` | Full sync, incremental | No |
| `Order Line Items` | Full sync | Yes (destination-inferred) |
| `Order Shipping Addresses` | Full sync | Yes (destination-inferred) |
| `Order Coupons` | Full sync | Yes (destination-inferred) |
| `Order Shipments` | Full sync | Yes (destination-inferred) |
| `Order Taxes` | Full sync | Yes (destination-inferred) |
| `Order Transactions` | Full sync | Yes (destination-inferred) |
| `Order Refunds` | Full sync | Yes (destination-inferred) |
| `Order Statuses` | Full sync | Yes (destination-inferred) |

### Customers

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Customers` | Full sync, incremental | No |
| `Customer Addresses` | Full sync | Yes (destination-inferred) |
| `Customer Groups` | Full sync | Yes (destination-inferred) |
| `Subscribers` | Full sync, incremental | No |

### Pricing and promotions

`Price Lists` and `Price List Records` require a BigCommerce Performance plan. Refer to [Prerequisites](#prerequisites) for more information.

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Price Lists` | Full sync, incremental | No |
| `Price List Records` | Full sync, incremental | No |
| `Coupons` | Full sync | Yes (destination-inferred) |

### Store

`Store Information` contains a single record that describes your store, such as its name, default currency, and time zone.

| Object | Sync mode | Delete tracking |
| --- | --- | --- |
| `Channels` | Full sync | Yes (destination-inferred) |
| `Store Information` | Full sync | No |

## Sync modes

BigCommerce data pipelines support full sync and incremental sync. The sync mode is configured per object when you add it to your pipeline.

### Full sync

A full sync reads all available records from BigCommerce for the selected object and merges them into the destination table by primary key. For `Products`, `Orders`, `Customers`, `Subscribers`, `Price Lists`, and `Price List Records`, a full sync reads only records modified on or after the pipeline start date, if you set one. Every other object supports full sync only and reads all of its records on every run.

### Incremental sync

An incremental sync extracts only records that changed since the last successful run. `Products`, `Orders`, `Customers`, `Subscribers`, `Price Lists`, and `Price List Records` filter on the `date_modified` field, which captures both new and updated records.

Refer to the [Supported objects](#supported-objects) tables to see the sync mode for each object.

### Delete tracking

Delete tracking depends on the object's sync mode:

- **Full-sync objects**: Marked **Yes (destination-inferred)**. Workato compares each run's complete record set against the previous run and marks records that no longer appear in BigCommerce as deleted in your destination.
- **Incremental-capable objects in incremental sync**: Marked **No** in the [Supported objects](#supported-objects) tables. An incremental run reads only changed records, and Workato doesn't read a delete signal from BigCommerce, so deleted records remain in your destination.
- **Incremental-capable objects in full sync**: Workato marks records that the full sync doesn't read as deleted in your destination. The full sync reads records modified between the pipeline start date and the time the run starts. Records modified before the start date never sync.

`Orders` includes BigCommerce's `is_deleted` field as a regular column. Workato doesn't use it for delete tracking.

> **RECORDS THAT CHANGE DURING A SYNC**
> 
> BigCommerce doesn't guarantee a consistent snapshot while a sync reads a list, so a record created or updated during a sync can miss that run. A full sync can also mark a missed record as deleted in your destination. [Re-sync the object](/en/data-orchestration/sync-types#object-re-sync) to recover these records.

## Schema and data type handling

The following considerations apply to schema and data types when you sync data from BigCommerce:

### Data types

BigCommerce serves objects from two API versions, which format some values differently:

- **V3 timestamps**: `Products`, `Customers`, `Subscribers`, `Price Lists`, `Price List Records`, `Channels`, and `Order Transactions` timestamps sync as timestamp columns with a time zone.
- **V2 timestamps**: Date fields on `Orders`, `Coupons`, `Customer Groups`, and `Order Shipments`, such as `date_created` and `date_modified` on `Orders`, sync as strings in RFC 2822 format in UTC, such as `Tue, 20 Nov 2012 00:00:00 +0000`. Convert these strings in your destination before you sort or filter on them.
- **Monetary amounts**: Amounts such as `total_inc_tax` on `Orders` and `price` on `Products` sync as decimal columns, even where BigCommerce returns them as strings.

Nested objects and arrays, such as `billing_address` on `Orders` and `custom_fields` on `Products`, sync as JSON columns.

Workato syncs JSON fields to the destination's native JSON type, such as `VARIANT` in Snowflake. Workato serializes JSON fields as strings if the destination doesn't support a native JSON type.

### Parent ID columns

Workato adds the parent record ID to child objects so you can join them in your destination:

- `Order Line Items`, `Order Shipping Addresses`, `Order Coupons`, `Order Shipments`, `Order Taxes`, and `Order Transactions` include `order_id`, which is part of each object's primary key with `id`.
- `Price List Records` includes `price_list_id`. Its primary key is `price_list_id`, `variant_id`, and `currency`, because a variant can have one price record per currency in each price list.

## Sensitive data handling

BigCommerce objects can contain PII and payment data. The following objects commonly contain sensitive fields:

| Object | Sensitive fields |
| --- | --- |
| `Customers` | `first_name`, `last_name`, `email`, `phone`, `company`, `registration_ip_address`, `notes` |
| `Customer Addresses` | `first_name`, `last_name`, `company`, `address1`, `address2`, `city`, `postal_code`, `phone` |
| `Subscribers` | `email`, `first_name`, `last_name` |
| `Orders` | `billing_address`, `ip_address`, `ip_address_v6`, `customer_message`, `staff_notes` |
| `Order Shipping Addresses` | `first_name`, `last_name`, `company`, `street_1`, `street_2`, `city`, `zip`, `phone`, `email` |
| `Order Shipments` | `billing_address`, `shipping_address` |
| `Order Transactions` | `credit_card`, `payment_instrument_token`, `provider_instrument_token` |
| `Store Information` | `first_name`, `last_name`, `address`, `phone`, `admin_email`, `order_email` |

Use the **Hash** option in field-level data protection during pipeline configuration to protect PII before it reaches your destination. Refer to the [Configure the pipeline](#configure-the-pipeline) steps for more information.

## Limitations

The following limitations apply when you use BigCommerce as a data pipeline source:

### Order child objects read every order

`Order Line Items`, `Order Shipping Addresses`, `Order Coupons`, `Order Shipments`, `Order Taxes`, and `Order Transactions` support full sync only. Each sync makes at least one API request per order for each of these objects you select, so sync time and API usage grow with your total order count. Select only the order child objects you need, and use a longer sync interval for stores with a large order history.

### Some product inventory changes don't update the modification date

BigCommerce doesn't update a product's `date_modified` value for stock changes made through the Inventory API, including stock edits made from the **Products** list in the control panel. An incremental sync on `Products` misses these updates to `inventory_level`. Sync `Variants`, which always runs a full sync and includes `inventory_level`, or [re-sync](/en/data-orchestration/sync-types#object-re-sync) `Products` to capture current inventory levels.

### Metafields aren't supported

BigCommerce metafields don't sync for any object. Product custom fields sync in the `custom_fields` column on `Products`.

### Minimum sync frequency

The minimum supported sync interval is 15 minutes.
