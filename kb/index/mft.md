# MFT

15 pages. Paths are relative to the repository root.


## MFT

- **MFTOps** - `kb/docs/en/connectors/mftops.md` - Use MFTOps to build recipes that react to file transfer events and start, stop, search, and rerun transfers.
- **Managed File Transfer** - `kb/docs/en/managed-file-transfer.md` - Workato Managed File Transfer (MFT) provides secure, automated, scalable file transfers with encryption, scheduling, monitoring, and SFTP and FTP(s) servers.
- **Managed File Transfer - File servers** - `kb/docs/en/managed-file-transfer/file-servers.md` - Set up Workato MFT file servers as managed SFTP and FTPS endpoints so external partners and systems can securely upload and download files.
- **Managed File Transfer - Transfer orchestration** - `kb/docs/en/managed-file-transfer/transfer-flows.md` - Configure file transfers to automate file movement between systems, including detection, validation, transformation, and delivery.

## MFTOps

- **MFTOps - Rerun specified runs action (batch)** - `kb/docs/en/connectors/mftops/actions/rerun-specified-runs.md` - Rerun one or more file transfer runs by their run IDs, such as after fixing the issue that caused them to fail.
- **MFTOps - Search run history of specified transfer action (batch)** - `kb/docs/en/connectors/mftops/actions/search-run-history.md` - Search the run history of a specified file transfer, filtered by run status and creation time, such as to audit failures or find runs to rerun.
- **MFTOps - Search transfers action (batch)** - `kb/docs/en/connectors/mftops/actions/search-transfers.md` - Search file transfers by status, source connection, and target connection, such as to find transfer IDs for a dashboard or downstream action.
- **MFTOps - Start transfer action** - `kb/docs/en/connectors/mftops/actions/start-transfer.md` - Start one or more inactive file transfers from a recipe, such as after a maintenance window or an incident is resolved.
- **MFTOps - Stop transfer action** - `kb/docs/en/connectors/mftops/actions/stop-transfer.md` - Stop one or more active file transfers from a recipe, such as before a maintenance window or while investigating a failed run.
- **MFTOps - Transfer run failed trigger (real-time)** - `kb/docs/en/connectors/mftops/triggers/failed-transfer-run.md` - Monitor a transfer run for failures in real-time.
- **MFTOps - No file detected in transfer trigger (real-time)** - `kb/docs/en/connectors/mftops/triggers/no-file-detected.md` - Monitor a file transfer in real-time for poll events that find no files.
- **MFTOps - Transfer run succeeded trigger (real-time)** - `kb/docs/en/connectors/mftops/triggers/successful-transfer-run.md` - Monitor a transfer run in real-time for successful transfers.
- **MFTOps - Transfer stopped trigger (real-time)** - `kb/docs/en/connectors/mftops/triggers/transfer-stopped.md` - Monitor a transfer in real-time for stops caused by reaching the consecutive run error threshold.

## Transfer orchestration

- **Managed File Transfer - Alerts and monitoring** - `kb/docs/en/managed-file-transfer/alerts-and-monitoring.md` - Monitor Managed File Transfer with run history, logs, performance analytics, and configurable notifications for visibility into transfers.
- **Managed File Transfer - Error handling and retries** - `kb/docs/en/managed-file-transfer/error-handling-and-retries.md` - Configure automatic retry and error handling for file transfers to recover from transient failures and ensure reliable delivery.
