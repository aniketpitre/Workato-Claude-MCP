---
url: https://docs.workato.com/en/connectors/atera/search-records-action.md
description: >-
  Search Atera for agents, alerts, contacts, contracts, customers, knowledge
  base articles, tickets, or ticket comments.
---

# Atera - Search records action

The **Search records** action retrieves a list of agents, alerts, contacts, contracts, customers, knowledge base articles, tickets, or ticket comments. It fetches records page by page until it reaches the maximum you set.

## Input

Input fields dynamically generate based on the object type you select. The following fields are common to all objects. Refer to the [Atera API](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API) documentation for more information about input fields.

| Input field | Description |
| --- | --- |
| Object type | Select the type of record you plan to search. |
| Maximum records | Optional. Enter the maximum number of records to return, from `1` to `1000`. Defaults to `100`. |
| Start from page | Optional. Enter the page to start from, in pages of `50` records. Defaults to `1`. |

## Output

Output fields dynamically generate based on the object you select. Refer to the [Atera API documentation](https://support.atera.com/hc/en-us/articles/219083397-Using-the-Atera-API) for a complete list of output fields.
