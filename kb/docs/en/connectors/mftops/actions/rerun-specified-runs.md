---
url: 'https://docs.workato.com/en/connectors/mftops/actions/rerun-specified-runs.md'
description: >-
  Rerun one or more file transfer runs by their run IDs, such as after fixing
  the issue that caused them to fail.
---

# MFTOps - Rerun specified runs action (batch)

The **Rerun specified runs (batch)** action reruns file transfer runs you specify. This creates a new run instead of replacing the original.

Action reruns don't count toward the transfer's [consecutive run error threshold](/en/managed-file-transfer/error-handling-and-retries#transfer-auto-stop).

## Input

| Input field | Description |
| --- | --- |
| Transfer | Select a file transfer. You can select from the 100 most recently updated transfers. |
| Runs source list | Map a list of run IDs to rerun. For example, use the output of the [Search run history of specified transfer](/en/connectors/mftops/actions/search-run-history) action. |
| Run ID | Enter the ID of a run to rerun. |

## Output

The output contains a list of runs with the following fields:

| Output field | Description |
| --- | --- |
| Run ID | The identifier of the run. |
| Status | The status of the run. |
| New run ID | The identifier of the newly created run. |
| Original run ID | The identifier of the first run in the chain of attempts. |
| New run status | The status of the newly created run. |
| Rejection reason | The reason the rerun was rejected, if applicable. |

---
