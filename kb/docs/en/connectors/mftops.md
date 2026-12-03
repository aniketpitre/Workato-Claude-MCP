---
url: 'https://docs.workato.com/en/connectors/mftops.md'
description: >-
  Use MFTOps to build recipes that react to file transfer events and start,
  stop, search, and rerun transfers.
---

# MFTOps

**MFTOps** enables you to build recipes that react to [file transfer](/en/managed-file-transfer/transfer-flows) events and start, stop, search, and rerun transfers.

> **FEATURE AVAILABILITY**
> 
> Workato MFT is available to customers on specific pricing plans and is off by default. Refer to your pricing plan and contract to learn more about MFT availability, or refer to [Enable MFT in your workspace](/en/managed-file-transfer#enable-mft-in-your-workspace) to set up MFT in a workspace where it's available.

## Connection setup

No connection set up is required to use **MFTOps**.

## Triggers

MFTOps supports the following recipe triggers:

- [No file detected in transfer](/en/connectors/mftops/triggers/no-file-detected)
- [Transfer run failed](/en/connectors/mftops/triggers/failed-transfer-run)
- [Transfer run succeeded](/en/connectors/mftops/triggers/successful-transfer-run)
- [Transfer stopped](/en/connectors/mftops/triggers/transfer-stopped)

## Actions

MFTOps supports the following recipe actions:

- [Start transfer](/en/connectors/mftops/actions/start-transfer)
- [Stop transfer](/en/connectors/mftops/actions/stop-transfer)
- [Search transfers (batch)](/en/connectors/mftops/actions/search-transfers)
- [Search run history of specified transfer (batch)](/en/connectors/mftops/actions/search-run-history)
- [Rerun specified runs (batch)](/en/connectors/mftops/actions/rerun-specified-runs)

## Example use cases

You can use MFTOps to build out solutions for the following use cases:

- Notify your operations team when a transfer run fails, so they can investigate before it affects downstream processes.
- Trigger a downstream recipe, such as a reconciliation or validation step, automatically when a transfer run succeeds.
- Catch a stalled or missing partner feed by reacting to polls that find no files, before a missed delivery becomes a bigger problem.
- Alert your team when a transfer automatically stops after repeated failures, so they can investigate before manually reactivating it.
- Build a centralized view of transfer health, such as a dashboard or report, instead of checking each transfer's run history individually.
- Rerun a batch of failed transfer runs automatically from an incident-response recipe.

---
