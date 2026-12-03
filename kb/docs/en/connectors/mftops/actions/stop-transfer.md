---
url: 'https://docs.workato.com/en/connectors/mftops/actions/stop-transfer.md'
description: >-
  Stop one or more active file transfers from a recipe, such as before a
  maintenance window or while investigating a failed run.
---

# MFTOps - Stop transfer action

The **Stop transfer** action stops active file transfers. Stopping a transfer stops queued runs and allows runs already in progress to finish.

## Input

| Input field | Description |
| --- | --- |
| Transfers to stop | Select **All transfers** to stop every active file transfer, or **Selected transfers** to stop only the transfers you list by ID. |
| Transfer IDs | Enter transfer IDs to stop. Separate IDs with commas. Required when **Transfers to stop** is set to **Selected transfers**. |

## Output

The output contains a list of stopped transfers with the following fields:

| Output field | Description |
| --- | --- |
| Transfer ID | The identifier of the file transfer. |
| Transfer name | The name of the file transfer. |
| Active? | Whether the transfer is active. |
| Error | The reason Workato couldn't stop the transfer, if applicable. |

---
