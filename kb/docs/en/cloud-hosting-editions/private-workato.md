---
url: https://docs.workato.com/en/cloud-hosting-editions/private-workato.md
description: >-
  Private Workato runs the full Workato platform in your own AWS private cloud,
  for organizations with strict hosting requirements for their systems and data.
---

# Private Workato

Private Workato hosts the full Workato platform in your own AWS private cloud. Workato fully manages Private Workato through a secure, externalized control plane. Private Workato is recommended for organizations with strict hosting requirements for systems and data, such as financial services, government, energy, and healthcare organizations.

## Compare deployment options

Workato offers the following deployment options:

| Deployment option | Where it runs |
| --- | --- |
| Regional [Workato cloud](/en/datacenter/datacenter-overview) | Workato's multi-tenant cloud, in the [data center region](/en/datacenter/datacenter-overview#data-center-locations) you choose |
| [Virtual Private Workato (VPW)](/en/cloud-hosting-editions/hosting-editions) | A dedicated environment that Workato hosts in its own AWS Virtual Private Cloud (VPC), separate from other customers |
| [Private Workato](/en/cloud-hosting-editions/private-workato) | Your own AWS private cloud |

Workato can combine multiple deployment options to best meet your organization's needs. For example, you can run general workloads in a regional Workato cloud and regulated workloads in a private deployment. You can also start in a regional Workato cloud and move to VPW or Private Workato later.

[AWS PrivateLink](/en/security/data-protection/private-connectivity#aws-privatelink), [Azure Private Link](/en/security/data-protection/private-connectivity#azure-private-link), and [on-prem agents](/en/on-prem) can connect systems in your network to any deployment option. Refer to [Private connectivity](/en/security/data-protection/private-connectivity) for more information.

## What Private Workato includes

Private Workato runs the same Workato platform as the other deployment options and supports the same features, such as [recipes](/en/recipes), [API management](/en/api-management), [MCP servers](/en/mcp), and [AI agents](/en/agentic/agent-studio).

## Security and compliance

Private Workato supports existing Workato security controls such as the following:

- Encryption in transit and at rest, with the option to [bring your own encryption key](/en/security/data-protection/encryption-key-management/enterprise-key-management)
- [SAML single sign-on](/en/user-accounts-and-teams/single-sign-on) and [role-based access control](/en/user-accounts-and-teams/role-based-access/)
- Support for external [secrets managers](/en/security/data-protection/secrets-management/secrets-management)
- [Audit log streaming](/en/features/activity-audit-log-streaming) to your security information and event management (SIEM) tools

Private Workato uses the same components as Workato's multi-cloud infrastructure, which meet the following compliance frameworks: PCI-DSS v4.0.1 − Level 1, ISO 27001, ISO 27701, ISO 42001, SOC 1 Type II, SOC 2 Type II, SOC 3, GDPR, CCPA, HIPAA, GxP, IRAP, and NIST 800-171A r2. Refer to [Security compliance](/en/security/security-compliance) for details about each framework. Responsibility for certifying your private cloud environment is shared.

## Get started

Contact your Workato Customer Success Manager for more information or to deploy a Private Workato instance. Private Workato customers receive private documentation with configuration guidance specific to their instance.
