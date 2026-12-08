---
url: 'https://docs.workato.com/en/features/lookup-tables/lookup-table-quotas.md'
description: >-
  Reference the Lookup table quotas page to review the platform quotas that
  apply to Lookup tables and the Lookup tables by Workato connector.
---

# Lookup table quotas

Lookup tables have the following quotas:

| Description | Quota | Notes |
| --- | --- | --- |
| Maximum number of lookup tables in a workspace | 100 | NA |
| Maximum number of columns in a lookup table | 10 | NA |
| Maximum number of rows in a lookup table | 100,000 | The Lookup tables connector **Get all entries** action retrieves only the first 10,000 entries.; Tables with more than 50,000 entries can't be downloaded as a CSV file. |
| Maximum row size | 128 KB | NA |
| Maximum number of rows in a lookup table in Recipe lifecycle management imports and exports | 10,000 | NA |
| Maximum file size for a lookup table imported through Recipe lifecycle management | 10 MB | This quota applies independently of the row count quota. A lookup table can exceed 10 MB with fewer than 10,000 rows when rows contain large values. Imports that exceed this quota are blocked before the diff screen appears. |
| Maximum batch size in lookup table connector actions | 10,000 | This quota applies to the following connector actions: **Add entries (batch)** action, **Get all entries (batch)** action |

---
