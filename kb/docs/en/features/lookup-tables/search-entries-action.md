---
url: 'https://docs.workato.com/en/features/lookup-tables/search-entries-action.md'
description: >-
  Use the Search entries batch action in the Lookup tables by Workato connector
  to search for Lookup table entries by their column values and return a list of
  all entries that match the search criteria.
---

# Lookup tables - Search entries action (Batch)

The **Search entries** action searches for Lookup table entries by their column values and returns a list of all entries that match the search criteria.

Use the **Search entries** action when you expect a Lookup table to return multiple entries or need to check whether specific values exist in a Lookup table.

## Input

| Field | Description |
| --- | --- |
| Lookup table | Select the Lookup table where you plan to search for entries. |
| Search by | This field includes a sub-field for each column in your Lookup table. Provide the criteria to search by in each column. |

> **SEARCH BY MULTIPLE CRITERIA**
> 
> To search a column by multiple criteria in a single operation, switch the **Search by** field to [formula mode](/en/formulas/formula-mode) and input an array of strings in JSON format. The operation will return a list of the entries that match one of the strings.

## Output

| Output | Description |
| --- | --- |
| Entry ID | The ID of the found entry. |
| Entry | This object contains a string for each column of the Lookup table specifying the contents of the found entry. |
| List size | The number of entries found. |

---
