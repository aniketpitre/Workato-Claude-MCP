---
url: 'https://docs.workato.com/en/connectors/mftops/actions/start-transfer.md'
description: >-
  Start one or more inactive file transfers from a recipe, such as after a
  maintenance window or an incident is resolved.
---

# MFTOps - Start transfer action

The **Start transfer** action starts inactive file transfers. Starting a transfer doesn't immediately trigger a poll event. Refer to [Schedule transfers](/en/managed-file-transfer/transfer-flows#schedule-transfers) to configure polling intervals.

## Input

| Input field | Description |
| --- | --- |
| Transfers to start | Select **All transfers** to start every inactive file transfer, or **Selected transfers** to start only the transfers you list by ID. |
| Transfer IDs | Enter transfer IDs to start. Separate IDs with commas. Required when **Transfers to start** is set to **Selected transfers**. |

## Output

The output contains a list of started transfers with the following fields:

| Output field | Description |
| --- | --- |
| Transfer ID | The identifier of the file transfer. |
| Transfer name | The name of the file transfer. |
| Active? | Whether the transfer is active. |
| Error | The reason the transfer couldn't start, if applicable. |

---
