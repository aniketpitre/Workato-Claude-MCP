---
url: https://docs.workato.com/en/features/filestorage/get-file-contents-action.md
description: >-
  Reference for the Workato FileStorage Get file contents action, including the
  file path input field and contents, size, and timestamp outputs.
---

# Workato FileStorage - Get file contents action

This action returns the contents of a file stored in [Workato FileStorage](/en/features/workato-filestorage). Like the [Create file](/en/features/filestorage/create-file-action) and [Append file](/en/features/filestorage/append-to-file-action) actions, you can pair this action with streaming or non-streaming upload and bulk actions.

![Get contents of file in FileStorage action](/assets/filestorage-get-file-contents.cDoKDLZQ.png) _Get contents of file in FileStorage action_

> **FILE AND DIRECTORY ACCESS**
> 
> Access control for FileStorage is transitioning from the environment level to the project level using bucket assets. Before the transition, all users can access all FileStorage files and directories in the workspace when they use the [FileStorage connector](/en/features/filestorage/filestorage-connector). Workato doesn't restrict access based on environment role unless the files are accessed from the [FileStorage UI](/en/features/filestorage/filestorage-console#rbac).
> 
> After the transition, project roles control access to buckets, and FileStorage steps require you to select a target bucket where you have the permissions necessary for the step. Refer to [Bucket selection](/en/features/workato-filestorage#bucket-selection) for more information.

## Input

| Field | Description |
| --- | --- |
| Bucket | Select the bucket that contains the file to fetch. This field only appears for workspaces with [transitioned FileStorage RBAC](/en/features/workato-filestorage#filestorage-bucket-assets). |
| Enter file path/Select file | Choose a file or enter the full path of the file whose contents you plan to fetch (for example: `samplepath/filename.csv`). If the file does not exist at the provided path, Workato returns an error. |

## Output

| Field | Description |
| --- | --- |
| File name | The name of the stored file. |
| File path | Complete path of the stored file. |
| File contents | Reference to the contents of the file that can be passed to downstream actions for processing and storing. |
| File size (bytes) | The size of the file in bytes. |
| File creation time | The timestamp when the file was created. |
| Last modified time | The timestamp when the file was last modified. |
