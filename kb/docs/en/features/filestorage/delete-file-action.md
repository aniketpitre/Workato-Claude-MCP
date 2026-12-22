---
url: https://docs.workato.com/en/features/filestorage/delete-file-action.md
description: >-
  Reference for the Workato FileStorage Delete file action, including the file
  path input field and the deleted file path output field.
---

# Workato FileStorage - Delete file action

This action deletes a file from [Workato FileStorage](/en/features/workato-filestorage).

![Delete file in FileStorage action](/assets/filestorage-delete-file.B6wwH6nm.png) _Delete file in FileStorage action_

> **FILE AND DIRECTORY ACCESS**
> 
> Access control for FileStorage is transitioning from the environment level to the project level using bucket assets. Before the transition, all users can access all FileStorage files and directories in the workspace when they use the [FileStorage connector](/en/features/filestorage/filestorage-connector). Workato doesn't restrict access based on environment role unless the files are accessed from the [FileStorage UI](/en/features/filestorage/filestorage-console#rbac).
> 
> After the transition, project roles control access to buckets, and FileStorage steps require you to select a target bucket where you have the permissions necessary for the step. Refer to [Bucket selection](/en/features/workato-filestorage#bucket-selection) for more information.

## Input

| Field | Description |
| --- | --- |
| Bucket | Select the bucket that contains the file you plan to delete. This field only appears for workspaces with [transitioned FileStorage RBAC](/en/features/workato-filestorage#filestorage-bucket-assets). |
| File path/select file | Choose a file or enter the full path (for example, `samplepath/filename.csv`) of the file you plan to delete. |

## Output

| Field | Description |
| --- | --- |
| File path | The complete path of the deleted file. |
