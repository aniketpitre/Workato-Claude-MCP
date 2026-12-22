---
url: https://docs.workato.com/en/connectors/atera/get-record-action.md
description: >-
  Retrieve an Atera agent, alert, contact, customer, or ticket by ID, including
  ticket work hours or billable duration.
---

# Atera - Get record action

The **Get record** action retrieves a single agent, alert, contact, customer, or ticket by its ID in Atera. The action can also retrieve the work hours or the billable duration of a ticket.

## Input

| Input field | Description |
| --- | --- |
| Object type | Select the type of record you plan to retrieve. Options include `Agent`, `Alert`, `Contact`, `Customer`, `Ticket`, `Ticket work hours`, or `Ticket billable duration`. |
| Record | Select the record from the list, or use the record ID. |

## Output

Output fields dynamically generate based on the object you select. Refer to the [Atera API documentation](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API) for a complete list of output fields.
