---
url: https://docs.workato.com/en/connectors/atera/delete-record-action.md
description: >-
  Delete an alert, contact, customer, or ticket in Atera. Deleted tickets move
  to the Deleted status.
---

# Atera - Delete record action

The **Delete record** action deletes an alert, contact, customer, or ticket. Atera keeps deleted tickets and moves them to the **Deleted** status.

## Input

| Input field | Description |
| --- | --- |
| Object type | Select the type of record you plan to delete. Options include `Alert`, `Contact`, `Customer`, or `Ticket`. |
| Record | Select the record you plan to delete from the list, or use the record ID. |

## Output

| Output field | Description |
| --- | --- |
| Success | A boolean response indicating if the record was deleted. |
