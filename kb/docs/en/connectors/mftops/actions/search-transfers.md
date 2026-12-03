---
url: 'https://docs.workato.com/en/connectors/mftops/actions/search-transfers.md'
description: >-
  Search file transfers by status, source connection, and target connection,
  such as to find transfer IDs for a dashboard or downstream action.
---

# MFTOps - Search transfers action (batch)

The **Search transfers (batch)** action searches file transfers by status, source connection, and target connection.

## Input

| Input field | Description |
| --- | --- |
| Status | Optional. Select a status to only include transfers with that status. |
| Source connection | Optional. Select an SFTP connection to only return transfers that use it as a source. |
| Target connection | Optional. Select an SFTP connection to only return transfers that use it as a target. |

## Output

The output contains a list of transfers with the following fields:

| Output field | Description |
| --- | --- |
| Transfer ID | The identifier of the file transfer. |
| Transfer name | The name of the file transfer. |
| Description | The transfer's description. |
| Active? | Whether the transfer is active. |
| Automatic stop | Details about the transfer's most recent [auto-stop](/en/managed-file-transfer/error-handling-and-retries#transfer-auto-stop) event, if applicable. Contains the following fields: **Reason**: Why Workato stopped the transfer., **Stopped at**: The datetime Workato stopped the transfer. |
| Sources | A list of the transfer's source endpoints. Contains the following fields: **Source ID**: The identifier of the source endpoint.; **Source name**: The name of the source endpoint.; **Source path**: The directory path the source polls for files.; **Source type**: The type of the source endpoint, such as `sftp`.; **Connection ID**: The identifier of the connection used by the source endpoint. |
| Targets | A list of the transfer's target endpoints. Contains the following fields: **Target ID**: The identifier of the target endpoint.; **Target name**: The name of the target endpoint.; **Target path**: The directory path for file delivery.; **Target type**: The type of the target endpoint, such as `workato_files`.; **Connection ID**: The identifier of the connection used by the target endpoint. |
| Created at | The datetime the transfer was created. |
| Updated at | The datetime the transfer was last updated. |

> **OUTPUT SIZE LIMIT**
> 
> This action returns up to 100 of the most recently updated transfers that match the filters. Additional matches are omitted from the output list.

---
