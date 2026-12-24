---
url: https://docs.workato.com/en/managed-file-transfer.md
description: >-
  Workato Managed File Transfer (MFT) provides secure, automated, scalable file
  transfers with encryption, scheduling, monitoring, and an SFTP server.
---

# Managed File Transfer

Workato Managed File Transfer (MFT) is a standards-based, enterprise-grade solution for secure, automated, and scalable file transfers. MFT includes [built-in encryption](#encryption), scheduling, monitoring, and an embedded SFTP server.

> **FEATURE AVAILABILITY**
> 
> Workato MFT is available to customers on specific pricing plans. Refer to your pricing plan and contract to learn more about MFT availability.

## Enable MFT in your workspace

Complete the following steps to enable MFT in your workspace:

1. Go to **Workspace admin > Settings**.
   
2. Click **Enable MFT**.
   
3. Click **Enable MFT** again to confirm the change.
   

## Transfer orchestration

File transfers automate file exchanges with built-in processing, scheduling, and error handling. Refer to the following documentation for more information:

[File transfers](/en/managed-file-transfer/transfer-flows): Define where to pick up and deliver files, filter files by name or virus scan status, and choose what happens when a file already exists at the destination.

[Source file handling](/en/managed-file-transfer/transfer-flows#add-a-source): Configure what happens to source files after a successful transfer, including archiving to a folder or deletion.

[Processing actions](/en/managed-file-transfer/transfer-flows#processing-actions): Configure processing steps such as file renaming, encryption and decryption with PGP, and compression and decompression.

[Schedule transfers](/en/managed-file-transfer/transfer-flows#schedule-transfers): Configure time-based schedules for file transfers using intervals or cron expressions.

[Error handling and retries](/en/managed-file-transfer/error-handling-and-retries): Retry a transfer run manually and configure automatic retry behavior, including maximum retry duration and transfer auto-stop behavior.

[Monitor transfer activity](/en/managed-file-transfer/alerts-and-monitoring#run-history-and-analytics): View run history and per-file status.

[Workato Logs](/en/managed-file-transfer/alerts-and-monitoring#workato-logs): View file transfer events across all file transfers.

[Triggers](/en/managed-file-transfer/alerts-and-monitoring#notifications): React to file transfer events, such as failed or successful transfer runs, using MFTOps recipe triggers.

[Actions](/en/connectors/mftops#actions): Start, stop, search, and rerun file transfers from a recipe using MFTOps recipe actions.

## File servers

File servers provide managed SFTP endpoints for secure file exchange with partners and systems. Refer to the following documentation for more information:

[Workato SFTP server](/en/managed-file-transfer/file-servers#sftp-server): Connect to encrypted file transfer endpoints at `sftp.workato.com`. You can create accounts, set folder permissions, and configure authentication with SSH keys or passwords.

[Monitor server activity](/en/managed-file-transfer/file-servers#server-logs): Track connection attempts, authentication events, file operations, and user activity.

## Encryption

MFT protects files at three layers:

- **In transit**: The [SFTP server](/en/managed-file-transfer/file-servers#sftp-server) uses SSH to encrypt data in transit between external partners and Workato. File transfers that use an external SFTP source or target connect over SSH with the [supported algorithms](/en/managed-file-transfer/transfer-flows#sftp-algorithms).
- **At rest**: Files stored in Workato FileStorage, including files uploaded to the SFTP server, are encrypted at rest. Each account's data is encrypted with an account-specific key that rotates every month. Refer to [FileStorage encryption](/en/features/workato-filestorage#encryption).
- **File content**: Add PGP encryption and decryption [processing actions](/en/managed-file-transfer/transfer-flows#processing-actions) to a transfer to encrypt the file content itself.
