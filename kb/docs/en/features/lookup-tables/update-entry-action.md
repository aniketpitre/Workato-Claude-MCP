---
url: 'https://docs.workato.com/en/features/lookup-tables/update-entry-action.md'
description: >-
  Use the Update entry action in the Lookup tables by Workato connector to
  update the contents of an existing entry.
---

# Lookup tables - Update entry action

The **Update entry** action updates the contents of an existing entry.

## Input

| Field | Description |
| --- | --- |
| Lookup table | Select the Lookup table where you plan to update an entry. |
| Entry ID | Specify the ID of the entry you plan to update. |
| Ignore if not found | Select whether to stop the job with an error if an entry with the given ID is not found. |
| Entry fields | This field includes a sub-field for each column in your Lookup table. Provide the contents of your entry for each column. |

## Output

| Output | Description |
| --- | --- |
| Entry ID | The ID of the updated entry. |
| Entry | This object contains a string for each column of the Lookup table specifying the contents of the updated entry. |

---
