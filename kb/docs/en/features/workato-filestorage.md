---
url: https://docs.workato.com/en/features/workato-filestorage.md
description: >-
  Workato FileStorage lets you create, store, append to, and retrieve files
  within Workato recipes, and organize them into directories.
---

# Workato FileStorage

Workato FileStorage helps you store and make use of files within Workato. With Workato FileStorage, you can now do the following file operations with ease, all within Workato:

- Create and store data created in the recipes as files
- Get contents of a stored file and use the content in Workato recipes
- Append more content to an existing file
- Create directories to classify and store groups of files

You can use Workato FileStorage to effectively store files that must be processed in Workato recipes, and delete the files after the job completes successfully.

> **FEATURE AVAILABILITY**
> 
> Workato FileStorage is available on specific pricing plans. Refer to your pricing plan and contract to learn more.

* * *

## Usage inspiration

Using Workato FileStorage, you can perform the following tasks:

- Receive any file from any connector, and store it in Workato FileStorage.
- Receive data as a bulk CSV stream from Salesforce actions, and store it as a CSV file in Workato FileStorage.
- Get lead data as JSON in smaller chunks from Hubspot, convert to CSV format, and append it to an existing file in Workato FileStorage, before pushing it (in bulk) to a downstream app.
- Persist and fetch static files that are frequently required in the recipes: product information, price information, zipcode data, standard codes, and so on.
- Perform transformations on CSV data existing within Workato FileStorage by pairing it with the SQL transformation utility connector.

* * *

> **HOW TO GET ACCESS TO WORKATO FILESTORAGE**
> 
> You can access Workato FileStorage by using the Workato FileStorage connector or FileStorage UI, both of which are currently available in limited access. Reach out to your Customer Success representative to enable these features.

* * *

## Setup

Workato FileStorage supports both workspace-level and tenant-level access. There are two ways to access FileStorage system:

- [Through the FileStorage connector](#connector-access)
- [Through the FileStorage UI](#ui-access)

### FileStorage connector

There are no separate setup requirements in the connector, and you can use it directly to perform file-related operations.

> **FILE AND DIRECTORY ACCESS**
> 
> Access control for FileStorage is transitioning from the environment level to the project level using bucket assets. Before the transition, all users can access all FileStorage files and directories in the workspace when they use the [FileStorage connector](/en/features/filestorage/filestorage-connector). Workato doesn't restrict access based on environment role unless the files are accessed from the [FileStorage UI](/en/features/filestorage/filestorage-console#rbac).
> 
> After the transition, project roles control access to buckets, and FileStorage steps require you to select a target bucket where you have the permissions necessary for the step. Refer to [Bucket selection](/en/features/workato-filestorage#bucket-selection) for more information.

![Workato FileStorage connector](/assets/connector-setup.4ATnghKN.png)_Workato FileStorage connector_

### FileStorage UI

The Workato FileStorage [UI](/en/features/filestorage/filestorage-console) restricts access based on environment role. Refer to [Role-based access control in the FileStorage UI](/en/features/filestorage/filestorage-console#rbac) for more information.

You can access Workato FileStorage through the Workato FileStorage connector in the recipe editor, or through the FileStorage UI in **Platform > File management**.

The FileStorage UI allows you to browse the FileStorage system and perform certain file-related operations. No separate setup is required.

* * *

## FileStorage bucket assets

FileStorage is transitioning from workspace-scoped storage to project-scoped bucket assets. Each bucket is a self-contained FileStorage space that belongs to a [project](/en/projects#assets-page) and appears in the **Assets** view, similar to recipes and connections. This enables you to organize and manage FileStorage resources together with the assets that rely on them. [Project roles](#access-control) control access to buckets.

Workato moves existing files and directories to a system-created default bucket inside a **FileStorage Bucket** project without recipe downtime and grants workspace collaborators their existing access. You can't rename, move, or delete the default bucket. You can apply tags to it.

> **DELETING A PROJECT WITH FILESTORAGE BUCKETS**
> 
> Deleting a project also deletes the buckets inside it, including the files and directories they contain.

### Access control

**Before the transition**: The [environment-level File Storage privilege](/en/user-accounts-and-teams/role-based-access/new-model/privileges-reference#tools) controls access to the FileStorage UI, and the FileStorage connector has no access restrictions. Refer to [Role-based access control in the FileStorage UI](/en/features/filestorage/filestorage-console#rbac) for the access levels and default role assignments.

**After the transition**: A [project-level](/en/user-accounts-and-teams/role-based-access/new-model/privileges-reference#project-assets) **FileStorage buckets** privilege controls CRUD operations performed inside buckets, including through the FileStorage connector, and a project-level **Manage buckets** privilege controls CRUD operations performed on buckets themselves. No environment-level FileStorage privileges apply.

Built-in [project roles](/en/user-accounts-and-teams/role-based-access/new-model/system-project-roles) also include the **FileStorage buckets** privilege:

- **Advanced builder** and **Project admin**: View, create, edit, and delete access
- **Builder** and **Project operator**: No access

### Bucket selection

After the transition, FileStorage recipe steps and MFT configurations that use a directory require you to select a target bucket. You can only select buckets you have the necessary permissions for.

Workato checks bucket permissions and directory validity when you configure a recipe, SFTP user configuration, or transfer orchestration path. Workato doesn't recheck your permissions at runtime. Configurations run against their last saved bucket and directory until you reopen and save them, even if the selection becomes inaccessible because it was moved, deleted, or you lost permissions. Opening an invalid configuration shows an error in the relevant fields and requires you to make a new selection.

#### Recipes

FileStorage steps require the following [FileStorage buckets](#access-control) access in the target bucket's project:

| Access | Actions and triggers |
| --- | --- |
| Create | [Create file](/en/features/filestorage/create-file-action), [Create directory](/en/features/filestorage/create-directory-action) |
| View | [New file trigger](/en/features/filestorage/new-file-trigger), [New CSV file trigger](/en/features/filestorage/new-csv-file-trigger), [New lines in CSV file trigger](/en/features/filestorage/new-csv-lines-in-file-trigger), [Get file contents](/en/features/filestorage/get-file-contents-action), [Search files](/en/features/filestorage/search-files-action), [Generate shareable file link](/en/features/filestorage/generate-shareable-link-action) |
| Edit | [Append to file](/en/features/filestorage/append-to-file-action), [Rename/move file](/en/features/filestorage/rename-move-file-action) |
| Delete | [Delete file](/en/features/filestorage/delete-file-action), [Delete directory](/en/features/filestorage/delete-directory-action) |

File and directory datapills provide access to paths inside the bucket. You must select the bucket from the drop-down menu. You can't supply it through a datapill.

Other connectors that use FileStorage also require you to select a bucket after the transition:

- [SQL transformations](/en/features/sql-transformations)
- [JSON transformation](/en/features/json-transformation-action)
- [Databricks: Upload file to volume](/en/connectors/databricks/upload-file-to-internal-stage)
- [Snowflake: Upload file to internal stage](/en/connectors/snowflake/upload-file-to-internal-stage)

#### MFT

The following MFT features require you to select a target bucket:

- **Transfer orchestration**: Select the bucket for the transfer to monitor or deliver to.
- **SFTP server**: Specify the bucket that stores a new SFTP account's files. External partners authenticate with their own credentials, not as collaborators with project roles. Your own permissions, not the partner's identity, limit which buckets and access levels you can configure for an external partner.

### Deployment

Buckets don't support packages or cross-environment deployment.

### API endpoints

The `file_storage` key disappears from the `config` object in the following endpoints after the transition:

- Create an environment role in the [Developer API](/en/workato-api/environment-roles#create-env-role) and [Embedded API](/en/oem/oem-api/environment-roles#create-env-role)
- Get an environment role in the [Developer API](/en/workato-api/environment-roles#get-env-role) and [Embedded API](/en/oem/oem-api/environment-roles#get-env-role)
- Update an environment role in the [Developer API](/en/workato-api/environment-roles#update-env-role) and [Embedded API](/en/oem/oem-api/environment-roles#update-env-role)

The `FileStorage` key disappears from the `privileges` object in the following endpoints after the transition:

- List custom roles in the [Developer API](/en/workato-api/roles#list-custom-roles) and [Embedded API](/en/oem/oem-api/roles#list-custom-roles)
- Update a custom role in the [Developer API](/en/workato-api/roles#update-custom-role)
- Copy a custom role in the [Developer API](/en/workato-api/roles#copy-a-custom-role) and [Embedded API](/en/oem/oem-api/roles#copy-a-custom-role)
- Get privileges in the [Developer API](/en/workato-api/team#get-privileges) and [Embedded API](/en/oem/oem-api/managed-users#get-list-of-customer-privileges)

### Activity tracking

Workato logs bucket creation, renaming, moving, and removal to the [activity audit log](/en/features/activity-audit-log-reference). Workato doesn't log file and directory-level actions, such as uploads and deletes.

Buckets also appear in the [dependency graph](/en/features/dependency-graph).

* * *

## FileStorage quotas

Workato FileStorage has the following quotas:

| Description | Quota |
| --- | --- |
| Maximum file size | 10 GB |
| Maximum storage capacity available to a workspace's environment for direct customers | 100 GB |
| Maximum storage capacity available to an environment for Embedded customers | 100 GB |

* * *

## Encryption

Workato FileStorage is built on an encrypted file storage system. In addition to this, each account's data is encrypted using an account specific key that rotates every month.

Additionally, Workato FileStorage is also included as part of Workato's [BYOK](/en/security/data-protection/encryption-key-management/#encryption-key-management) initiative.

* * *

## Data retention

Workato does not delete files available in FileStorage automatically and they are stored as long as the you wish to persist them in the system. If you want to delete this data you must do so manually using the FileStorage delete action.

* * *

## Storing sensitive data

Caution should be taken when storing sensitive data in Workato FileStorage, including personal data that would fall under privacy laws and regulations, financial data, and/or healthcare data. While Workato protects such data at rest and in transit through encryption, customers are responsible for assessing whether storage of such data is appropriate and allowable given their own policies and legal/regulatory requirements, as well as applying appropriate access controls.

* * *

## Things to know

- Streaming - A mechanism to transfer large files between two different entities by moving the files in smaller parts called chunks. This allows us to transfer large files without worrying about limitations in sending or receiving ends. All file adapters and bulk actions in Workato support streaming today and are capable of transferring large volumes of data. See [File Streaming](/en/features/file-streaming#file-streaming) for more information.
