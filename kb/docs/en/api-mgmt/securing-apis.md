---
url: https://docs.workato.com/en/api-mgmt/securing-apis.md
description: >-
  Learn how Workato API management secures your APIs with clients, applications,
  authentication methods, and mutual TLS enforcement.
---

# API security

APIs are critical interfaces to your business systems, managing data flow and enabling essential functionalities. Securing APIs is crucial to prevent unauthorized access and potential data breaches that compromise sensitive information.

Workato's API management capabilities provide robust tools to secure your API ecosystem.

## Supported security standards

The API platform supports the following security standards:

| Standard | Applies to | Description |
| --- | --- | --- |
| [OAuth 2.0](/en/api-mgmt/oauth2) | API requests | Clients use the client credentials grant to obtain access tokens that expire after one hour. |
| [OAuth 2.0 token introspection](/en/api-mgmt/oauth2-token-introspection) | API requests | Workato validates access tokens issued by your authorization server ([RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662)). |
| [OpenID Connect](/en/api-mgmt/oidc) | API requests | Workato validates JWTs issued by your OpenID Connect identity provider and picks up signing key rotations from its discovery URL. |
| [JSON Web Token (JWT)](/en/api-mgmt/jwt-token) | API requests | Clients sign tokens with their own RSA private key and register the public key with Workato. HMAC signing is deprecated. |
| [Auth token](/en/api-mgmt/auth-token) | API requests | Clients send a static token in a request header. |
| [Basic authentication](/en/api-mgmt/auth-token#basic-authentication) | API requests | Clients send `api-token` as the username and the auth token as the password ([RFC 7617](https://datatracker.ietf.org/doc/html/rfc7617)). |
| [Mutual TLS (mTLS)](/en/api-mgmt/mtls) | API requests | Clients present a certificate that Workato validates against your [Truststore](/en/api-mgmt/truststore), in addition to an access token. Requires an active custom domain. |
| [HTTPS/TLS](/en/api-mgmt/custom-domain) | Transport | Workato serves API endpoints over HTTPS. Custom domains use a Let's Encrypt or self-managed certificate. |
| [SAML](/en/workato-identity/saml-sso) | Developer portal sign-in | Portal users sign in through your identity provider with SAML SSO in [Workato Identity](/en/workato-identity). |

## API clients and applications

Workato enables you to [create API clients](/en/api-mgmt/api-client-mgmt#create-new-client), which are logical groupings of users, such as members from the same organization. These clients gain access to API collections through [applications](/en/api-mgmt/api-client-mgmt#api-keys). Applications enable you to control who can interact with your APIs and which API collections clients can access. You can assign an authentication method and policy restrictions at the client level, and create applications with granular controls like allowed IP addresses.

> **LEGACY ACCESS PROFILES**
> 
> Access profiles are the legacy method for API access management, replaced by applications. Refer to [Access profiles](/en/api-mgmt/api-client-mgmt#access-profile) for the deprecation timeline.

You can also configure an API proxy collection on a custom domain to accept unauthenticated requests, which removes the access profile requirement for that collection. Refer to [Unauthenticated API collections](/en/api-mgmt/unauthenticated-collections) for more information.

## Authentication methods

Workato supports several [authentication methods](/en/api-mgmt/access-tokens) to safeguard your API interactions. Refer to [Supported security standards](#supported-security-standards) for the full list.

You can configure each authentication method at the client level, applying it to all applications created for that client. This ensures that API clients are authenticated and authorized according to your security policies.

Using Workato's API management tools, you can ensure your APIs are secure and compliant with industry standards.

### Enforce mutual TLS (mTLS)

Workato adds an extra layer of protection with mutual TLS (mTLS). mTLS requires clients to present a valid certificate during the SSL handshake when enabled.

Workato validates both the access token and the client certificate. This ensures that only authenticated clients with trusted certificates can access your APIs.

Use mTLS to enforce certificate-based trust with your configured authentication method. Refer to the [Mutual TLS authentication](/en/api-mgmt/mtls) guide for more information.

## Custom authorization

Custom authorization enforces additional claims on individual endpoints after a request is authenticated. Use it for role-based access control, locale restrictions, or custom business logic. Custom authorization is available to select customers. Refer to [Custom authorization](/en/api-mgmt/custom-authorization) for more information.
