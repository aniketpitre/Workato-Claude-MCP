---
url: 'https://docs.workato.com/en/connectors/zendesk/deleted-user-trigger.md'
description: The Deleted user trigger picks up user deletions in Zendesk in real time.
---

# Zendesk - Deleted user trigger

The **Deleted user** trigger picks up user deletions in Zendesk in real time. Backup polling is disabled on this trigger, so if delivery is interrupted, there's no fallback poll to pick up deletions it missed.

> **AUTOMATIC WEBHOOK CREATION IN ZENDESK**
> 
> This trigger automatically creates a webhook in Zendesk. You can find it in your Zendesk account under **Admin > Apps and integrations > Webhooks**.

## Input

There are no input fields for this trigger.

## Output

The output of this trigger contains the full set of fields for the deleted user, plus a field identifying the deletion event.

| Output field | Description |
| --- | --- |
| ID | The unique Zendesk ID of the user. |
| Role | The role of the user. Permitted values are `End-user`, `Agent`, or `Administrator`. |
| External ID | A unique identifier from another system. |
| Organization ID | The unique Zendesk ID of the user's organization. |
| Default group ID | The unique Zendesk ID of the user's default group. |
| Created at | The time the user was created. |
| Updated at | The time the user was last updated before it was deleted. |
| Deleted at | The time the user was deleted. |
| Event ID | The unique ID of this deletion event. |

---
