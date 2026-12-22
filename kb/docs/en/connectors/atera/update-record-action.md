---
url: https://docs.workato.com/en/connectors/atera/update-record-action.md
description: >-
  Update an existing Atera contact, customer, or ticket with only the fields you
  provide.
---

# Atera - Update record action

The **Update record** action updates an existing contact, customer, or ticket in Atera. Only the fields you provide are updated.

## Input

Input fields dynamically generate based on the object type you select. The following fields are common to all objects. Refer to the [Atera API](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API) documentation for more information about input fields.

| Input field | Description |
| --- | --- |
| Object type | Select the type of record you plan to update, such as `Contact`, `Customer`, or `Ticket`. |
| Record | Select the record you plan to update from the list, or use the record ID. |

## Output

| Output field | Description |
| --- | --- |
| ActionID | The ID of the updated record. |
