---
url: https://docs.workato.com/en/security/data-protection/private-connectivity.md
description: >-
  Learn about Workato private connectivity options, including AWS PrivateLink,
  Azure Private Link, the on-prem agent, and private deployments.
---

# Private connectivity

Workato offers the following private connectivity options for an enhanced level of security and data protection:

- [AWS PrivateLink](#aws-privatelink)
- [Azure Private Link](#azure-private-link)
- [On-prem agent](#opa)
- [Private deployments](#private-deployments)

## AWS PrivateLink

[AWS PrivateLink](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-privatelink) uses private endpoints to connect an AWS Virtual Private Cloud (VPC) to the Workato multi-tenant cloud without traversing the public internet. This connection provides secure access to OPA-capable connectors and Workato's API platform.

Refer to the [AWS PrivateLink](/en/security/data-protection/private-link-aws) page for more information about AWS PrivateLink, including setup instructions.

## Azure Private Link

[Azure Private Link](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) uses private endpoints to connect an Azure Virtual Network (VNet) to the Workato multi-tenant cloud without traversing the public internet. This connection provides secure access to OPA-capable connectors and Workato's API platform.

Refer to the [Azure Private Link](/en/security/data-protection/private-link-azure) page for more information about Azure Private Link, including setup instructions.

## On-prem agent

The Workato on-prem agent (OPA) supports secure data transfer to Workato without requiring inbound firewall openings and allows Workato to access applications that are only available from the user's private network. OPA establishes an outbound connection from a user’s network to Workato’s cloud gateways, allowing for TLS-encrypted data transfer over the public internet.

Refer to the [Accessing on-prem](/en/on-prem) section for more information about OPA, including setup instructions.

## Private deployments

Workato offers Virtual Private Workato (VPW) and Private Workato as private deployments for customers with strict compliance, data residency, or security requirements.

Virtual Private Workato (VPW) is a dedicated Workato instance that Workato hosts and manages in its own AWS Virtual Private Cloud (VPC), separate from Workato’s commercial cloud environment. VPW connects to customer external networks through VPC peering and transit gateway.

Private Workato is a Workato instance that runs in your own AWS private cloud. Workato fully manages it.

Refer to the [VPW](/en/cloud-hosting-editions/hosting-editions) and [Private Workato](/en/cloud-hosting-editions/private-workato) pages for more information about each private deployment.

### Compare deployment options

Workato offers the following deployment options:

| Deployment option | Where it runs |
| --- | --- |
| Regional [Workato cloud](/en/datacenter/datacenter-overview) | Workato's multi-tenant cloud, in the [data center region](/en/datacenter/datacenter-overview#data-center-locations) you choose |
| [Virtual Private Workato (VPW)](/en/cloud-hosting-editions/hosting-editions) | A dedicated environment that Workato hosts in its own AWS Virtual Private Cloud (VPC), separate from other customers |
| [Private Workato](/en/cloud-hosting-editions/private-workato) | Your own AWS private cloud |

Workato can combine multiple deployment options to best meet your organization's needs. For example, you can run general workloads in a regional Workato cloud and regulated workloads in a private deployment. You can also start in a regional Workato cloud and move to VPW or Private Workato later.
