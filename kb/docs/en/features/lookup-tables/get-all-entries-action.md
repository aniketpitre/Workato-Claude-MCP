---
url: 'https://docs.workato.com/en/features/lookup-tables/get-all-entries-action.md'
description: >-
  Use the Get all entries batch action in the Lookup tables by Workato connector
  to return all entries from a Lookup table.
---

# Lookup tables - Get all entries action (Batch)

The **Get all entries** action returns all entries from a Lookup table.

> **LIMITATIONS**
> 
> The **Get all entries** action returns up to a maximum of 10,000 entries.

## Input

| Field | Description |
| --- | --- |
| Lookup table | Select the Lookup table you plan to return all entries from. |

## Output

| Output | Description |
| --- | --- |
| Entry ID | The ID of the entry returned from the Lookup table. |
| Entry | This object contains a string for each column of the Lookup table specifying the contents of the returned entry. |
| List size | The number of entries returned from the Lookup table. |

---
