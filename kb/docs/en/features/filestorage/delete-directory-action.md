---
url: https://docs.workato.com/en/features/filestorage/delete-directory-action.md
description: >-
  Reference for the Workato FileStorage Delete directory action, including the
  directory path input field and output fields.
---

# Workato FileStorage - Delete directory action

This action deletes a directory in [Workato FileStorage](/en/features/workato-filestorage).

![Delete directory in FileStorage action](/assets/filestorage-delete-directory.DV_YLtSc.png) _Delete directory in FileStorage action_

> **FILE AND DIRECTORY ACCESS**
> 
> Access control for FileStorage is transitioning from the environment level to the project level using bucket assets. Before the transition, all users can access all FileStorage files and directories in the workspace when they use the [FileStorage connector](/en/features/filestorage/filestorage-connector). Workato doesn't restrict access based on environment role unless the files are accessed from the [FileStorage UI](/en/features/filestorage/filestorage-console#rbac).
> 
> After the transition, project roles control access to buckets, and FileStorage steps require you to select a target bucket where you have the permissions necessary for the step. Refer to [Bucket selection](/en/features/workato-filestorage#bucket-selection) for more information.

## Input

| Field | Description |
| --- | --- |
| Bucket | Select the bucket that contains the directory you plan to delete. This field only appears for workspaces with [transitioned FileStorage RBAC](/en/features/workato-filestorage#filestorage-bucket-assets). |
| Directory path/Select file | Choose a directory or enter the full path (for example, `samplepath/dirname`) of the directory you plan to delete. |

## Output

| Field | Description |
| --- | --- |
| Directory path | Complete path of the deleted directory. |
