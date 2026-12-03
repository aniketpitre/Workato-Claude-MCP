---
url: 'https://docs.workato.com/en/connectors/mftops/actions/search-run-history.md'
description: >-
  Search the run history of a specified file transfer, filtered by run status
  and creation time, such as to audit failures or find runs to rerun.
---

# MFTOps - Search run history of specified transfer action (batch)

The **Search run history of specified transfer (batch)** action lists runs in a date range for a file transfer you specify.

## Input

| Input field | Description |
| --- | --- |
| Transfer | Select the transfer to retrieve run history for. You can select from the 100 most recently updated transfers. |
| Run status | Optional. Select a status to only include runs with that status. |
| Runs created since | Optional. Enter a date and time to only include runs created on or after this date and time. |
| Runs created till | Optional. Enter a date and time to only include runs created on or before this date and time. |

## Output

The output contains a list of runs with the following fields:

| Output field | Description |
| --- | --- |
| Run ID | The identifier of the run. |
| Original run ID | The identifier of the first run in the sequence of attempts. This field remains empty for the original run. |
| Transfer ID | The identifier of the file transfer. |
| Transfer name | The name of the file transfer. |
| Transfer version ID | The identifier of the transfer's version when the run started. |
| Status | The status of the run. |
| Retryable? | Whether you can retry the run. |
| Created at | The datetime when the run was created. |
| Started at | The datetime when the run started. |
| Completed at | The datetime when the run succeeded, if applicable. |
| Failed at | The datetime when the run failed, if applicable. |
| Duration (ms) | The number of milliseconds the run took to complete. |
| File | Details about the file being transferred. Contains the following fields: **Original file name**: The name of the source file.; **Original file path**: The full path of the source file.; **Original size (bytes)**: The size of the source file, in bytes. |
| Source | Details about the source endpoint. Contains the following fields: **Source ID**: The identifier of the source endpoint.; **Source name**: The name of the source endpoint.; **Source path**: The directory path the source polls for files.; **Source type**: The type of the source endpoint, such as `sftp`.; **Connection ID**: The identifier of the connection used by the source endpoint. |
| Target | Details about the target endpoint. Contains the following fields: **Target ID**: The identifier of the target endpoint.; **Target name**: The name of the target endpoint.; **Target path**: The directory path for file delivery.; **Target type**: The type of the target endpoint, such as `workato_files`.; **Connection ID**: The identifier of the connection used by the target endpoint. |
| Error | Details about the run failure, if applicable. Contains the following fields: **Error stage**: The stage the failure occurred in, such as `source_download`.; **Error type**: The category of the error, such as `target_access_denied`.; **Error message**: A human-readable description of the error. |

> **OUTPUT SIZE LIMIT**
> 
> This action returns up to 1,000 of the most recent runs that match the filters. Additional matches are omitted from the output list.

---
