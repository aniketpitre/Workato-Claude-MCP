---
url: https://docs.workato.com/en/cloud-hosting-editions/hosting-editions.md
description: >-
  Virtual Private Workato (VPW) is a dedicated, isolated AWS environment
  offering the highest level of security and data protection for regulated
  industries.
---

# Virtual Private Workato

Virtual Private Workato (VPW) offers our highest level of security and data protection. This enables you to ensure compliance with strict standards and regulations in highly regulated industries like financial services, insurance, and healthcare. VPW provides a secure, isolated, and dedicated environment separate from Workato’s commercial cloud environment. VPW is hosted in its own AWS Virtual Private Cloud (VPC) and connected through VPC peering and transit gateway to customer external networks. It provides all the security, flexibility, performance, and scalability of Workato in a dedicated Amazon VPC.

VPW secures your data and workload in an isolated environment. This provides dynamic elasticity to scale your processing to peak loads and boost platform performance. Additionally, because you can connect VPW to your own cloud, VPW provides seamless network connectivity between processes orchestrated on VPW and other apps and systems in your own private cloud or private data center.

### Compare deployment options

Workato offers the following deployment options:

| Deployment option | Where it runs |
| --- | --- |
| Regional [Workato cloud](/en/datacenter/datacenter-overview) | Workato's multi-tenant cloud, in the [data center region](/en/datacenter/datacenter-overview#data-center-locations) you choose |
| [Virtual Private Workato (VPW)](/en/cloud-hosting-editions/hosting-editions) | A dedicated environment that Workato hosts in its own AWS Virtual Private Cloud (VPC), separate from other customers |
| [Private Workato](/en/cloud-hosting-editions/private-workato) | Your own AWS private cloud |

Workato can combine multiple deployment options to best meet your organization's needs. For example, you can run general workloads in a regional Workato cloud and regulated workloads in a private deployment. You can also start in a regional Workato cloud and move to VPW or Private Workato later.

[AWS PrivateLink](/en/security/data-protection/private-connectivity#aws-privatelink), [Azure Private Link](/en/security/data-protection/private-connectivity#azure-private-link), and [on-prem agents](/en/on-prem) can connect systems in your network to any deployment option. Refer to [Private connectivity](/en/security/data-protection/private-connectivity) for more information.

### VPW key features

VPW provides the following key features:

- **Dedicated environment**: Each organization gets a dedicated Workato environment hosted in its own AWS Virtual Private Cloud (VPC), ensuring complete isolation from other customers.
  
- **Fully managed**: VPW is managed and operated by Workato, similar to our commercial cloud model. Workato applies all platform patches and version upgrades. VPW offers automatic scaling and enhanced performance, with no DevOps overhead for customers.
  
- **Scalable and performant**: With dynamic elastic scalability and an isolated environment, VPW offers peak performance as it does not share any resources with any other customer.
  
- **AI security**: Use Workato’s advanced AI features like [Copilot](/en/ai-features/copilot) and [MCP](/en/mcp) with enhanced AI security.
  
- **Comprehensive security**: VPW offers [SAML-based single sign-on](/en/user-accounts-and-teams/single-sign-on), [just-in-time provisioning](/en/user-accounts-and-teams/just-in-time-provisioning), [SCIM](/en/scim), [external secrets managers](/en/security/data-protection/secrets-management/secrets-management), [hourly key generation](/en/security/data-protection/encryption-key-management/#hourly-key-rotation), [role based access control](/en/user-accounts-and-teams/role-based-access/), [IP address allowlists](/en/security/ip-allowlists), and more.
  
- **Encryption**: All data is encrypted in-transit and at rest.
  
- **Enterprise key management**: VPW provides complete data protection and control by enabling you to [bring your own encryption key](/en/security/data-protection/encryption-key-management/enterprise-key-management) to encrypt all customer data.
  
- **Network connectivity**: VPW supports network connectivity to [on-premises systems](/en/on-prem) and secure, seamless connectivity to customer-managed clouds or private data centers.
  
- **Isolated deployments**: VPW supports private runtimes, VPC and VNet connectivity, private endpoints, IP allowlists, and dedicated on-prem agent (OPA) clusters.
  
- **Compliance frameworks**: PCI-DSS v4.0.1 − Level 1, ISO 27001, ISO 27701, ISO 42001, SOC 1 Type II, SOC 2 Type II, SOC 3, GDPR, CCPA, HIPAA, GxP, IRAP, and NIST 800-171A r2 compliance confirm Workato’s high security standards. Refer to the [Workato Public Trust Center](https://trust.workato.com/) documentation for a complete list of compliance certifications, attestations, and security certifications.
