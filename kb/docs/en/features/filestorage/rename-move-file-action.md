---
url: https://docs.workato.com/en/features/filestorage/rename-move-file-action.md
description: >-
  Use the Rename/move file action to rename a file or move it to a new
  destination directory in Workato FileStorage.
---

# Workato FileStorage - Rename/move file action

This action allows you to rename a file or move a file to a new destination in [Workato FileStorage](/en/features/workato-filestorage).

![Rename/move file in FileStorage action](/assets/filestorage-rename-move-file.BUfkQJtN.png) _Rename/move file in FileStorage action_

> **FILE AND DIRECTORY ACCESS**
> 
> Access control for FileStorage is transitioning from the environment level to the project level using bucket assets. Before the transition, all users can access all FileStorage files and directories in the workspace when they use the [FileStorage connector](/en/features/filestorage/filestorage-connector). Workato doesn't restrict access based on environment role unless the files are accessed from the [FileStorage UI](/en/features/filestorage/filestorage-console#rbac).
> 
> After the transition, project roles control access to buckets, and FileStorage steps require you to select a target bucket where you have the permissions necessary for the step. Refer to [Bucket selection](/en/features/workato-filestorage#bucket-selection) for more information.

## Input

| Field | Description |
| --- | --- |
| Bucket | Select the bucket that contains the file you plan to rename or move. This field only appears for workspaces with [transitioned FileStorage RBAC](/en/features/workato-filestorage#filestorage-bucket-assets). |
| Source file path | Choose or enter the full path of the source file you plan to move or rename (for example: `directory1/directory2/filename`). Note that the file must exist in the path, or the action returns an error. |
| Destination directory path | Choose or enter the directory path where you plan to move the file. To rename the file, provide the same directory path as in the source (for example: `directory1/directory2`). |
| Destination file name | Enter the destination file name. To move the file, you can provide either the same name or a different name for the destination file. |

## Output

| Field | Description |
| --- | --- |
| Source file path | The complete path of the original file. |
| Destination file path | The complete path of the newly renamed or moved file. |
