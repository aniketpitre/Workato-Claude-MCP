---
url: 'https://docs.workato.com/en/workato-api/workspace-web-search.md'
description: >-
  Workspace web search API endpoints to get, enable, and disable web search for
  Agent Studio genies.
---

# Developer API - Workspace web search

Use these endpoints to check and change the [workspace web search](/en/agentic/agent-studio/web-search) setting, which controls whether genies in your workspace can search the web. Each genie also has its own `web_search_enabled` setting, which you can set with the [Create a genie](/en/workato-api/agent-studio#create-a-genie) and [Update a genie](/en/workato-api/agent-studio#update-a-genie) endpoints.

Your API client role must include the **Get workspace web search setting** and **Update workspace web search setting** privileges, under **Workspace details > Workspace web search**. A genie searches the web only when web search is enabled for both the workspace and the genie. Both endpoints return `403` if the web search feature isn't available in your workspace.

> **ADMIN ACKNOWLEDGMENT REQUIRED**
> 
> A workspace admin must enable web search once in **Workspace admin > Settings > Agent Studio**, which acknowledges the data residency notice. A request to enable web search returns `422` if the notice hasn't been acknowledged. Refer to [Enable web search for your workspace](/en/agentic/agent-studio/web-search#enable-for-workspace) for the admin steps.

## Rate limits

Workspace web search resources have the following rate limits:

| Type | Resource | Quota |
| --- | --- | --- |
| All | All [Workspace web search](/en/workato-api/workspace-web-search.html) endpoints | 10 requests per second |

## Quick reference

| Type | Resource | Description |
| --- | --- | --- |
| GET | [/api/agentic/workspace\_web\_search](#get-the-workspace-web-search-setting) | Returns the workspace web search setting. |
| PUT | [/api/agentic/workspace\_web\_search](#update-the-workspace-web-search-setting) | Enables or disables web search for the workspace. |

## Get the workspace web search setting

Returns whether web search is enabled for the workspace and whether an admin has acknowledged the data residency notice.

<api-code no-copy-method>

```
GET https://YOUR_DATA_CENTER/api/agentic/workspace_web_search
```

</api-code>

### Sample request

<api-code>

```shell
curl -X GET https://YOUR_DATA_CENTER/api/agentic/workspace_web_search \
     -H 'Authorization: Bearer <api_token>'
```

</api-code>

### Sample response

```json
{
  "data": {
    "enabled": true,
    "residency_acknowledged": true
  }
}
```

## Update the workspace web search setting

Enables or disables web search for the workspace. Disabling web search for the workspace also disables it for every genie. Each genie keeps its own setting, which applies again when you re-enable web search for the workspace.

<api-code no-copy-method>

```
PUT https://YOUR_DATA_CENTER/api/agentic/workspace_web_search
```

</api-code>

### Payload

| Name | Type | Description |
| --- | --- | --- |
| enabled | **boolean** _required_ | Set to `true` to enable web search for the workspace or `false` to disable it. |

### Sample request

<api-code>

```shell
curl -X PUT https://YOUR_DATA_CENTER/api/agentic/workspace_web_search \
     -H 'Authorization: Bearer <api_token>' \
     -H 'Content-Type: application/json' \
     -d '{ "enabled": true }'
```

</api-code>

### Sample response

```json
{
  "data": {
    "enabled": true,
    "residency_acknowledged": true
  }
}
```

A request with `enabled: true` returns `422` when `residency_acknowledged` is `false`. A request without `enabled`, or with a value that isn't a boolean, returns `400`.

---
