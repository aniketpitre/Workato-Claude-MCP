---
url: https://docs.workato.com/en/connectors/message-template-by-workato/create-message-action.md
description: >-
  Use the Create message action to generate a static document from a saved
  Message template, with values passed to the template variables.
---

# Message template by Workato - Create message action

The **Create message** action defines the values to pass to a template's tags and generates a static `Document` string from the `Template body`.

> **REQUIRES AT LEAST ONE TEMPLATE**
> 
> Your workspace must have at least one template saved to use the **Create message** action. Refer to [Create a new message template](/en/connectors/message-template-by-workato#create-a-new-template) to learn how to create a message template.

### Input

| Input | Description |
| --- | --- |
| Document template | Select the template you plan to use. |
| Template input | Provide datapills or fixed values for your template variables to use within this recipe. |

### Output

| Output | Description |
| --- | --- |
| Document | A static string generated from the `Document template`, with values from the `Template input` field in place of the variables. |
