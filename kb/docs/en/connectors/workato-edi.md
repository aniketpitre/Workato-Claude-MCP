---
url: https://docs.workato.com/en/connectors/workato-edi.md
description: >-
  The Workato EDI connector, powered by Orderful, enables you to automate EDI
  workflows, exchanging purchase orders, invoices, and shipment notices.
---

# Workato EDI connector

The Workato EDI connector, powered by Orderful, enables seamless and automated Electronic Data Interchange (EDI) between businesses and their trading partners using Orderful’s modern cloud EDI platform. Use this connector to exchange critical business documents, such as purchase orders, invoices, and shipment notices in standardized EDI formats within Workato’s low-code automation environment.

Workato built the Workato EDI connector on the Orderful API to receive and create EDI transactions. Orderful provides trading partner management and transaction monitoring.

## API version

The Workato EDI connector uses the [Orderful API v3](https://docs.orderful.com/v3.0/reference/overview).

## Supported data formats

The Workato EDI connector supports the following formats:

- **X12**. HIPAA transaction sets aren't supported.
- **EDIFACT**
- **Any File** (custom EDI). Send and receive files in formats other than standard EDI, such as custom JSON, XML, CSV, PDF, and JPEG. Use the [Send transaction file](/en/connectors/workato-edi/send-transaction-file) and [Download transaction file](/en/connectors/workato-edi/download-transaction-file) actions. Refer to the Orderful [EDI vs Any File](https://docs.orderful.com/docs/standard-edi-vs-any-file) documentation for more information.

> **JSON REPRESENTATION**
> 
> Workato represents EDIFACT and X12 transactions as JSON. Transaction data uses JSON structure rather than raw EDI segments in recipes.

Use [EDI tools by Workato](/en/features/edi/edi-by-workato) to generate or parse HL7 documents or HIPAA X12 transactions. Refer to [Compare EDI solutions](/en/edi#compare) for more information.

## Connection methods

Orderful exchanges transactions with your trading partners using the following connection methods:

- AS2
- FTP and SFTP
- VAN

## How to connect to the Workato EDI connector

Complete the following steps to establish a connection to Workato EDI in Workato:

1. Click **Create > Connection** or press C twice.
   
2. Search for and select **Workato EDI** as your connection on the **New connection** page.
   
3. Enter a name for your connection in the **Connection name** field.
   
   ![Create connection](/assets/connection-setup.D2MVKvhA.png)_Create your connection_
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Use the **Data center** drop-down menu to select the data center for your Workato EDI account. Defaults to **US**.
   
6. Enter your Orderful **API key**.
   
   You can retrieve your API key from Orderful in **Settings > API Credentials**.
   
7. Click **Connect**.
