---
url: https://docs.workato.com/en/connectors/atera/create-record-action.md
description: Create an alert, contact, customer, or ticket in Atera from a Workato recipe.
---

# Atera - Create record action

The **Create record** action creates an alert, contact, customer, or ticket in Atera.

## Input

Input fields dynamically generate based on the object you select. The following field is common to all objects. Refer to the [Atera API documentation](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API) for a complete list of input fields.

| Input field | Description |
| --- | --- |
| Object type | Select the type of record you plan to create. Options include `Alert`, `Contact`, `Customer`, or `Ticket`. |

## Output

| Output field | Description |
| --- | --- |
| ActionID | The ID of the record that was created. |
