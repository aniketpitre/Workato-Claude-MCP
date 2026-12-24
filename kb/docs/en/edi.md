---
url: https://docs.workato.com/en/edi.md
description: >-
  Compare Workato EDI, powered by Orderful, and EDI tools by Workato to choose
  an EDI solution for your recipes.
---

# Electronic Data Interchange (EDI)

Electronic Data Interchange (EDI) is a set of standards for exchanging business documents, such as purchase orders, invoices, and shipment notices, between trading partners. You can build EDI workflows in Workato in two ways:

- [Workato EDI add-on, powered by Orderful](#workato-edi): Send and receive EDI transactions in Workato through the Orderful network. Orderful provides trading partner management and full EDI observability. Choose this option if you have many trading partners or high EDI volumes, or if your partners require AS2 or a value-added network (VAN).
- Workato native capabilities: Generate and parse EDI documents with the [EDI tools by Workato connector](#edi-tools), transfer them with [Workato Managed File Transfer (MFT)](#mft), and use other Workato features for trading partner management, as described in [Compare EDI solutions](#compare). Choose this option if you have a few trading partners that exchange files over SFTP or FTP(s).

## Compare EDI solutions

The following table compares EDI capabilities with and without the Workato EDI add-on:

| Capability | Workato EDI add-on | Without the add-on |
| --- | --- | --- |
| Document parsing, generation, and validation | Orderful parses and generates EDI documents. The Workato EDI connector sends and receives them as JSON, so your recipes don't handle raw EDI by default. Orderful validates documents against the document standard and each trading partner's requirements. | EDI tools by Workato parses raw EDI into datapills, and generates raw EDI from JSON that you provide directly or build by mapping fields. It validates documents against the document standard. |
| Document standards | X12, excluding HIPAA transaction sets, and EDIFACT | X12, including HIPAA transaction sets, EDIFACT, and HL7 |
| Custom EDI/B2B files | Yes, as Orderful **Any File** transactions. Parse and generate custom files in Workato with utility connectors, such as [XML tools by Workato](/en/connectors/xml-tools-workato). | Yes, through [Workato Managed File Transfer (MFT)](/en/managed-file-transfer). Parse and generate custom files in Workato with utility connectors, such as [XML tools by Workato](/en/connectors/xml-tools-workato). |
| Communication channels | AS2, FTP, SFTP, and VAN | SFTP and FTP(s) through Workato MFT |
| Trading partner management | Yes. Includes the [Orderful Trading Partner Network](https://www.orderful.com/network). | Yes, with custom setup using Workato platform features, such as [Workflow apps](/en/workflow-apps) and [Data tables](/en/data-tables). Not available out of the box. |
| Monitoring and tracking | [Orderful transaction monitoring](https://docs.orderful.com/docs/transaction-status-monitoring), or retrieve transactions in recipes. | MFT [run history and analytics](/en/managed-file-transfer/alerts-and-monitoring#run-history-and-analytics) and [Workato Logs](/en/managed-file-transfer/alerts-and-monitoring#workato-logs). |
| AI-powered features | In Orderful, a [Rules Engine](https://docs.orderful.com/docs/use-the-rules-engine) with AI suggestions for fixing validation errors, and an [MCP server](https://docs.orderful.com/docs/orderful-mcp) for AI assistants. In Workato, [EDI Genie](/en/agentic/workato-genies/it/edi-genie) for querying EDI data, and [AIRO](/en/airo) for building recipes and mapping EDI data. | [AIRO](/en/airo) for building recipes and mapping EDI data. |
| Availability | Add-on for Workato. You don't need a separate Orderful contract. | EDI tools by Workato is available in all plans. Workato MFT is available on Business+ credit-based plans. |

## Workato EDI add-on, powered by Orderful

Workato built the Workato EDI connector on the Orderful API to connect your recipes to Orderful's cloud EDI platform. Orderful exchanges transactions with your trading partners and provides trading partner management, transaction tracking, and EDI process insights. Refer to the [Orderful documentation](https://docs.orderful.com) for more information.

Contact your Workato Customer Success Manager to add Workato EDI to your workspace. Refer to the following documentation for more information:

- [Workato EDI connector](/en/connectors/workato-edi): Supported data formats and connection methods.
- [Connection setup](/en/connectors/workato-edi#connection-setup): Connect Workato to Orderful with an Orderful API key.
- [New transactions in polling bucket trigger](/en/connectors/workato-edi/new-transactions-bucket-trigger): Retrieve new transactions from an Orderful polling bucket.
- [Create record](/en/connectors/workato-edi/create-record): Create transactions and acknowledgments in Orderful.
- [Search records](/en/connectors/workato-edi/search-records): Search transactions and relationships in Orderful.
- [Send transaction file](/en/connectors/workato-edi/send-transaction-file): Send custom files to trading partners.
- [EDI Genie](/en/agentic/workato-genies/it/edi-genie): Query Orderful transaction data, trading partner health, and audit reports with a packaged genie.

## EDI tools by Workato

EDI tools by Workato is a utility connector that generates and parses EDI documents in recipes. It doesn't require a connection and is available in all plans.

EDI tools by Workato doesn't send or receive files. Use it with [Workato MFT](#mft) to exchange EDI files with trading partners. Refer to the following documentation for more information:

- [EDI tools by Workato](/en/features/edi/edi-by-workato): Supported standards and quotas.
- [Generate EDI action](/en/features/edi/generate-edi-action): Create an EDI document from recipe data.
- [Parse EDI action](/en/features/edi/parse-edi-action): Convert an EDI document into datapills.

## Workato MFT

Workato Managed File Transfer (MFT) exchanges files with trading partners over SFTP and FTP(s). Refer to the following documentation for more information:

- [Managed File Transfer](/en/managed-file-transfer): Enable MFT in your workspace.
- [File transfers](/en/managed-file-transfer/transfer-flows): Define where to pick up and deliver files.
- [File servers](/en/managed-file-transfer/file-servers): Set up SFTP and FTP(s) endpoints for trading partners.
- [Alerts and monitoring](/en/managed-file-transfer/alerts-and-monitoring): Monitor transfer runs and file status.
- [MFTOps](/en/connectors/mftops): Start, stop, search, and rerun file transfers from a recipe.

## Related connectors

- [TRADACOMS EDI](/en/connectors/tradacoms-edi): Parse and generate TRADACOMS documents for UK retail EDI.
- FHIR: Create, delete, and monitor healthcare records, and run operations, using the Fast Healthcare Interoperability Resources (FHIR) standard.
- [HL7](/en/connectors/hl7): Send and receive HL7 messages over the Minimal Lower Layer Protocol (MLLP) through an on-prem agent.
- [HL7 HTTP](/en/connectors/hl7-http): Send, receive, and parse HL7 v2 messages over HTTP.
- [Positional file tool](/en/connectors/positional-file-tool): Parse flat files into JSON and build flat files from JSON.
