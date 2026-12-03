---
url: 'https://docs.workato.com/en/connectors/zendesk/deleted-ticket-trigger.md'
description: The Deleted ticket trigger picks up ticket deletions in Zendesk in real time.
---

# Zendesk - Deleted ticket trigger

The **Deleted ticket** trigger picks up ticket deletions in Zendesk in real time. Backup polling is disabled on this trigger, so if delivery is interrupted, there's no fallback poll to pick up deletions it missed.

> **AUTOMATIC WEBHOOK CREATION IN ZENDESK**
> 
> This trigger automatically creates a webhook in Zendesk. You can find it in your Zendesk account under **Admin > Apps and integrations > Webhooks**.

## Input

There are no input fields for this trigger.

## Output

The output of this trigger contains the full set of fields for the deleted ticket, plus fields describing the deletion event.

| Output field | Description |
| --- | --- |
| ID | The unique Zendesk ID of the ticket. |
| Subject | The subject of the ticket. |
| Description | The description of the ticket. |
| Status | The status of the ticket. For a ticket picked up by this trigger, the value is `deleted`. |
| Priority | The priority of the ticket. Permitted values are `urgent`, `high`, `normal`, or `low`. |
| Type | The type of ticket. Permitted values are `problem`, `incident`, `question`, or `task`. |
| External ID | A unique identifier from another system. |
| Is public | Is `True` if the ticket's comments are visible to the requester, otherwise `False`. |
| Requester ID | The unique Zendesk ID of the user who requested the ticket. |
| Submitter ID | The unique Zendesk ID of the user who submitted the ticket. |
| Assignee ID | The unique Zendesk ID of the `Agent` assigned to the ticket. |
| Actor ID | The unique Zendesk ID of the user who deleted the ticket. |
| Organization ID | The unique Zendesk ID of the organization of the requester. |
| Group ID | The unique Zendesk ID of the group assigned to the ticket. |
| Brand ID | The unique Zendesk ID of the brand associated with the ticket. |
| Form ID | The unique Zendesk ID of the ticket form associated with this request. |
| Via: Channel | Information about how the ticket was created. Some possible values are _"web"_, _"mobile"_, _"web\_service"_ etc. |
| Tags | The tags applied to this ticket. |
| Created at | The time the ticket was created. |
| Updated at | The time the ticket was last updated before it was deleted. |
| Deleted at | The time the ticket was deleted. |
| Event ID | The unique ID of this deletion event. |

---
