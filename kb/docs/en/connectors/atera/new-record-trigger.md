---
url: https://docs.workato.com/en/connectors/atera/new-record-trigger.md
description: >-
  Start a recipe when a new ticket or alert is created in Atera. The trigger
  picks up records created after the start date you set.
---

# Atera - New record trigger

The **New record** trigger monitors Atera for new tickets or alerts. This is a polling trigger. It checks for records created after the start date you set, newest first, and processes each record once.

## Input

| Input field | Description |
| --- | --- |
| Object type | Select the type of record you plan to monitor, such as `Ticket` or `Alert`. |
| When first started, this recipe should pick up events from | Optional. The date and time to start picking up records from when you first start the recipe. Leave empty to get records created one hour ago. |
| Customer | Optional. Available for tickets only. Select the customer to trigger tickets from. Leave empty to trigger for all customers. |

## Output

Output fields dynamically generate based on the object you select. Refer to the [Atera API documentation](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API) for a complete list of output fields.
