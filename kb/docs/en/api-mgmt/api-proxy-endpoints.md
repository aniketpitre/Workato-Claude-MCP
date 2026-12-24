---
url: https://docs.workato.com/en/api-mgmt/api-proxy-endpoints.md
description: >-
  Create API proxy endpoints in the Workato API platform to securely forward
  requests to external APIs with managed security, transformation, and access.
---

# API proxy endpoints

Workato’s API Platform enables you to create API proxy endpoints, which securely forward requests to external APIs. Proxy-based endpoints provide controlled access to external APIs, enabling you to manage security, transformation, and access within the Workato platform.

Proxy-based endpoints are grouped into [API collections](/en/api-mgmt/api-collections), which organize related endpoints to streamline access for users and applications.

You can access and manage proxy-based endpoints within an API collection by going to **Platform > API platform > API collections** and selecting an API collection that contains proxy-based endpoints.

![Endpoints in an API collection](/assets/api-collection-proxy.DMHwBK2r.png)_Endpoints in an API collection_

Refer to the [Configure a new API proxy endpoint](/en/api-mgmt/configure-proxy-endpoint) guide for detailed steps on configuring a new proxy-based API endpoint.

## API proxy transformation

Proxy transformation enables you to modify API requests and responses to align with the requirements of both clients and target APIs. Transformations handle mismatched schemas, adjust headers, and manipulate request or response bodies.

Refer to the [API proxy transformation](/en/api-mgmt/api-proxy-transformation) guide for detailed steps on configuring transformations.

## Govern API proxy endpoints

Proxy-based endpoints support the API platform governance controls, including authentication, access policies, monitoring, and activity auditing. Refer to [Govern API proxies](/en/api-mgmt/api-governance#govern-api-proxies) for more information.
