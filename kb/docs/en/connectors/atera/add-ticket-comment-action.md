---
url: https://docs.workato.com/en/connectors/atera/add-ticket-comment-action.md
description: >-
  Add a technician reply, internal note, or end user comment to an existing
  Atera ticket.
---

# Atera - Add ticket comment action

The **Add ticket comment** action adds a technician reply, a technician internal note, or an end user comment to an existing ticket.

## Input

Input fields dynamically generate based on the comment type you select. The following fields are common to all objects. Refer to the [Atera API](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API) documentation for more information about input fields.

| Input field | Description |
| --- | --- |
| Comment type | Select the type of comment you plan to add. Options include `Technician comment`, `Technician internal note`, or `End user comment`. |
| Ticket | Select the ticket you plan to add a comment to, or use the ticket ID. |
| Comment text | Enter the text of the comment you plan to add. |
| Comment timestamp (UTC) | Optional. Enter the date and time of the comment in UTC. |

## Output

| Output field | Description |
| --- | --- |
| ActionID | The identifier Atera returns for the comment. |
