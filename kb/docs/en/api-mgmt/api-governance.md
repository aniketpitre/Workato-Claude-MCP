---
url: https://docs.workato.com/en/api-mgmt/api-governance.md
description: >-
  Govern API recipes and API proxies in Workato with access policies,
  administrator privileges, activity audit logs, monitoring, and lifecycle
  management.
---

# API governance

Effective governance ensures that your APIs are secure, compliant, and managed according to best practices. Governance controls apply to API recipes and to API proxies that front your existing internal or third-party APIs. This includes policy management, administrator access control, activity auditing, versioning, and lifecycle management. API access policies allow you to enforce rate limiting and quota management. These policies prevent overuse by a single client and ensure efficient and secure use of your APIs.

## Gateway controls

The API gateway applies the following controls to traffic for API recipes and proxied APIs:

| Control | Applies to | Description |
| --- | --- | --- |
| [Authentication](/en/api-mgmt/access-tokens) | All APIs | Require clients to authenticate with an auth token, OAuth 2.0, JWT, OpenID Connect, or OAuth 2.0 token introspection. You can also require [mTLS](/en/api-mgmt/mtls) client certificates. |
| [Client access](/en/api-mgmt/api-client-mgmt) | All APIs | Grant clients access to specific API collections through applications, and allow or block requests by IP address. |
| [Access policies](#api-access-policies) | All APIs | Enforce rate limits and request quotas for each client. |
| [Custom authorization](/en/api-mgmt/custom-authorization) | All APIs | Evaluate token claims, such as roles, on individual endpoints. Available to select customers. |
| [Monitoring](/en/api-mgmt/api-monitoring-analytics) | All APIs | Track requests, errors, and policy violations in the dashboard and logs. |
| [Traffic mirroring](/en/api-mgmt/traffic-mirroring) | All APIs | Send request and response payloads to a SIEM provider for anomaly detection. Available in private release. |
| [Schema validation](/en/api-mgmt/configure-recipe-endpoint#schema-validation) | API recipes | Reject requests that are missing required fields or have incorrect field types with a `400 Bad Request` error. |
| [Proxy transformation](/en/api-mgmt/api-proxy-transformation) | API proxies | Modify headers and request or response bodies to align clients with the target API. |
| [Edge Gateway](/en/api-mgmt/api-edge-gateway) | API proxies | Process API traffic in your own infrastructure while you manage configuration and policies from Workato. |

### Govern API proxies

[API proxy collections](/en/api-mgmt/api-collections/proxy-collection) bring existing APIs under the same gateway controls as API recipes without rebuilding them. You can proxy internal services or third-party APIs that you reach through an [HTTP connection](/en/developing-connectors/http-v2). Proxies also support transformation and deployment to Edge Gateway.

Proxy collections require client credentials unless you [allow unauthenticated requests](/en/api-mgmt/unauthenticated-collections) for a collection.

## API access policies

[API access policies](/en/api-mgmt/api-access-policies) enable control over the client's usage of APIs.

This helps prevent the overuse of an API by a single client, which could result in degraded performance for the community of API users. While an access policy is optional, if you do not create and associate an access policy with a client, then there are no API usage quotas on the client.

You can assign a policy to one or more clients. The [dashboard](/en/api-mgmt/dashboard) reports **Policy violations** by client and collection.

## Administrator access

Role-based privileges control who can administer the API platform. Separate privileges cover dashboards and logs, collections and endpoints, clients, policies, and API platform settings. Refer to [API platform administration](/en/api-mgmt/api-platform-administration#administrator-privileges) for more information.

## Activity audit logs

The [activity audit log](/en/features/activity-audit-log), available on specific pricing plans, records when users create, update, or delete API collections, endpoints, clients, access profiles, and policies. It also records when users activate or deactivate endpoints. Refer to the [activity audit log reference](/en/features/activity-audit-log-reference#api-collection-activities) for the list of API platform events.

## API discovery and access requests

Control who can discover your APIs and how they request access:

- The [API library](/en/api-mgmt/api-library) lists collections you share with users in your workspace. Users request access from the API publisher.
- The [API developer portal](/en/api-mgmt/api-developer-portal) lets external clients browse assigned collections, manage their credentials, and request access to new collections. Administrators [review access requests](/en/api-mgmt/configure-developer-portal#review-collection-access-requests) in the **Clients** tab.

## RecipeOps

[RecipeOps](/en/connectors/recipeops) connectors enable you to build recipes to monitor and manage active recipes.

- [Concurrency threshold exceeded](/en/connectors/recipeops/triggers/concurrency-exceeded).
  
  Monitors API requests across your workspace and triggers when requests exceed 80% of your concurrency quota. Additional trigger events are created for each 5% increment, up to the workspace quota. This trigger is limited to one event per threshold every five minutes to reduce noise. Subsequent requests for the same threshold within a five-minute window will not result in a job.
  
- [API policy quota violation trigger](/en/connectors/recipeops/triggers/api-policy-violation)
  
  This trigger monitors API usage for the workspace. A trigger event occurs each time an access profile exceeds a policy quota threshold. For policies with longer quota intervals, duplicate events occur if the same threshold is exceeded every 30 days.
  
- [API policy rate limit violation trigger](/en/connectors/recipeops/triggers/rate-limit-violation)
  
  Actively monitors API usage across all access profiles and generates events when an access profile exceeds its assigned rate limits. It creates trigger events every five minutes for each unique access profile that goes beyond these quotas. To reduce noise, it generates only one event per access profile within this interval, even if rate limits are exceeded multiple times. For example, even if an access profile exceeds its rate limit three times within the same five-minute interval, this trigger only registers one trigger event.
  
- [API request timeout trigger](/en/connectors/recipeops/triggers/api-request-timeout)
  
  Monitors the runtime of API requests for all endpoints in the workspace and triggers when a request exceeds its timeout limit.
  

## Lifecycle management

Manage API versions and promote APIs across environments:

- [Recipe version management](/en/recipes/version-management#version-management) allows for API development versioning.
  
  Every time a recipe is saved, a version of the recipe is created. Previous versions of a recipe can be restored at any time. Recipe versions can be viewed in the **Versions** tab and are denoted by their version number.
  
- [Recipe lifecycle management](/en/recipe-development-lifecycle) packages can include API collections and endpoints, so you can move APIs between workspaces.
  
- [API path prefixes](/en/api-mgmt/api-prefix) and [custom domains](/en/api-mgmt/custom-domain) separate development, testing, and production endpoints.
