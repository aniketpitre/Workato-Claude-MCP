---
url: >-
  https://docs.workato.com/en/features/lookup-tables/delete-multiple-entries-action.md
description: >-
  Use the Delete multiple entries batch action in the Lookup tables by Workato
  connector to delete multiple entries from a Lookup table.
---

# Lookup tables - Delete multiple entries action (Batch)

The **Delete multiple entries** action deletes multiple entries from a Lookup table.

## Input

| Field | Description |
| --- | --- |
| Lookup table | Select the Lookup table where you plan to delete multiple entries. |
| Delete options | Select whether to delete entries by their IDs or by a search condition. |
| List of entry IDs source list | Provide a list datapill that contains the `Entry ID`s of entries you plan to delete. |
| Entry ID | Specify the datapills within your list that contain the `Entry ID`s of entries you plan to delete. |
| Delete entries | This field includes a sub-field for each column in your Lookup table. Provide the criteria to delete entries by for each column. |

## Output

| Output | Description |
| --- | --- |
| Count | The number of entries deleted from the Lookup table. |
