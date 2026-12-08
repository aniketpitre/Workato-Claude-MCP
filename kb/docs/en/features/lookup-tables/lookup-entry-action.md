---
url: 'https://docs.workato.com/en/features/lookup-tables/lookup-entry-action.md'
description: >-
  Use the Lookup entry action in the Lookup tables by Workato connector to
  search for a Lookup table entry by its column values and return the first
  entry that matches the search criteria.
---

# Lookup tables - Lookup entry action

The **Lookup entry** action searches for a Lookup table entry by its column values and returns the first entry that matches the search criteria.

If Workato doesn't find an entry, the recipe returns an `Unable to find an entry matching search parameters` error.

Use the **Lookup entry** action when you expect only one entry to match the search criteria. To retrieve a list of matching entries or check whether specific values exist in a Lookup table, use the **[Search entries](/en/features/lookup-tables/search-entries-action)** action instead.

## Input

| Field | Description |
| --- | --- |
| Lookup table | Select the Lookup table where you plan to look up an entry. |
| Search by | This field includes a sub-field for each column in your Lookup table. Provide the criteria to search by in each column. |

> **SEARCH BY MULTIPLE CRITERIA**
> 
> To search a column by multiple criteria in a single operation, switch the **Search by** field to [formula mode](/en/formulas/formula-mode) and input an array of strings in JSON format. The operation will return the first entry that matches one of the strings.

## Output

| Output | Description |
| --- | --- |
| Entry ID | The ID of the found entry. |
| Entry | This object contains a string for each column of the Lookup table specifying the contents of the found entry. |

---
