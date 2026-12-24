---
url: https://docs.workato.com/en/api-mgmt/api-platform-administration.md
description: >-
  Administer the Workato API platform. Manage collections, clients, policies,
  settings, the developer portal, and administrator privileges.
---

# API platform administration

API platform administrators configure, secure, and govern APIs from **Platform > API platform** in the Workato workspace. This area provides the administrative interface for both API recipes and API proxies. API consumers use the [API developer portal](/en/api-mgmt/api-developer-portal) instead.

## Administrative tasks

The API platform organizes administrative tasks into the following tabs:

| Tab | Administrative tasks |
| --- | --- |
| **Dashboard** | [Monitor](/en/api-mgmt/dashboard) requests, errors, and policy violations. |
| **API collections** | Create and publish [API collections](/en/api-mgmt/api-collections) and [endpoints](/en/api-mgmt/api-endpoints), [configure collection settings](/en/api-mgmt/api-collections/configure-settings), and share collections to the [API library](/en/api-mgmt/api-library). |
| **Policies** | [Create access policies](/en/api-mgmt/api-access-policies) that enforce rate limits and request quotas. |
| **Clients** | [Create clients and applications](/en/api-mgmt/api-client-mgmt), assign authentication methods and policies, and [review collection access requests](/en/api-mgmt/configure-developer-portal#review-collection-access-requests). |
| **Logs** | [Review and export](/en/api-mgmt/api-logs) individual API requests. |
| **Library** | Browse collections shared in the [API library](/en/api-mgmt/api-library). |
| **Settings** | Configure workspace-level API platform settings. Refer to [API platform settings](#api-platform-settings). |

## API platform settings

API platform settings apply to the workspace or environment rather than to a single collection. Go to **Platform > API platform > Settings** to configure the following:

| Setting | Description |
| --- | --- |
| [API path prefix](/en/api-mgmt/api-prefix) | Set a unique base path for the workspace's endpoints. |
| [Custom domain](/en/api-mgmt/custom-domain) | Serve API endpoints from your own domain. |
| [Truststore](/en/api-mgmt/truststore) | Manage certificate bundles that validate client certificates for mTLS. |
| Public access | Enable the **Allow public access to OpenAPI specification** toggle to make OpenAPI specifications visible to users who aren't signed in to Workato. Only signed-in users can view them when you disable the toggle. |
| [API concurrency](/en/api-mgmt/api-concurrency) | Define how the workspace queues or rejects requests when it reaches the concurrency quota. |
| [Traffic mirroring](/en/api-mgmt/traffic-mirroring) | Send API request and response payloads to a SIEM provider. |
| [Edge Gateway](/en/api-mgmt/api-edge-gateway#manage-edge-gateway) | Register and manage gateways that process API traffic in your infrastructure. |
| [Developer portal](/en/api-mgmt/configure-developer-portal) | Configure portal branding, authentication, [custom domain](/en/api-mgmt/custom-domain-portal), [JIT user settings](/en/api-mgmt/developer-portal-jit), and [dynamic client registration](/en/api-mgmt/api-dynamic-client). |

## Administrator privileges

Environment roles control which API platform features each user can administer. The API platform has the following privileges:

| Privilege | Controls |
| --- | --- |
| Dashboard & logs | Access to API dashboards and logs. |
| Collections & endpoints | Permission to view, create, edit, and delete API collections and endpoints. |
| Client & access profiles | Permission to view, create, edit, and delete clients and their credentials. |
| Policies | Permission to view, create, edit, and delete API access policies. |
| Settings | Access to API platform settings. |

Refer to the [privileges reference](/en/user-accounts-and-teams/role-based-access/new-model/privileges-reference#api-platform) and [system environment roles](/en/user-accounts-and-teams/role-based-access/new-model/system-environment-roles) for more information.

## Governance and audit logs

Refer to [API governance](/en/api-mgmt/api-governance) for the controls that apply to API recipes and API proxies, including access policies and activity auditing.
