---
url: 'https://docs.workato.com/en/mcp/prebuilt-mcps/sendgrid-mcp-server.md'
description: >-
  Use the SendGrid MCP server to connect your LLM to SendGrid with governed
  email sending, contact synchronization, and consent management.
---

# SendGrid MCP server

The SendGrid MCP server lets LLMs work with SendGrid for governed transactional email, contact synchronization, and consent and suppression management through natural conversation. It provides tools to send an email using text, HTML, or an allowlisted template, synchronize and organize contacts, manage suppression state, investigate delivery activity, and report performance without requiring direct interaction with the SendGrid interface.

## Uses

Use the SendGrid MCP server to perform the following actions:

- Send an email using text or HTML content you supply, with optional attachments.
- Send an email using an allowlisted dynamic template.
- Synchronize contacts into SendGrid marketing contacts and track the resulting job.
- Add or remove existing contacts on an allowlisted static list.
- Suppress an email address globally after an explicit unsubscribe or do-not-contact request.
- Diagnose why an address is suppressed or blocked from receiving email.
- Discover allowlisted templates, contact lists, unsubscribe groups, and writable contact fields.
- Search email logs or retrieve message detail for a delivery investigation.
- Retrieve aggregate email performance statistics for a bounded date range.
- Remove a suppression after a human verifies and approves renewed consent.

### Example prompts

Use the following example prompts to invoke SendGrid MCP server tools:

- `Send jordan@example.com our order-confirmation template with these details.`
- `Send riley@example.com an email letting them know their ticket was resolved.`
- `Synchronize these contacts into our newsletter audience.`
- `Add jordan@example.com to our VIP contacts list.`
- `Remove riley@example.com from our product-updates list.`
- `Suppress jordan@example.com from all future emails.`
- `Check whether riley@example.com is suppressed or bouncing.`
- `List the allowlisted email templates I can send from.`
- `Search email logs for messages sent to jordan@example.com last week.`
- `Show me email delivery statistics for the past 30 days.`

## SendGrid MCP server tools

The SendGrid MCP server provides the following tools:

| Tool | Description |
| --- | --- |
| [send\_email](#send-email-tool) | Sends an email using text or HTML content you supply, with optional attachments. |
| [send\_template\_email](#send-template-email-tool) | Sends an email using a dynamic template. |
| [upsert\_contacts](#upsert-contacts-tool) | Adds or updates marketing contacts. |
| [get\_contact\_job\_status](#get-contact-job-status-tool) | Retrieves the status of a contact upsert or list-membership job. |
| [suppress\_email](#suppress-email-tool) | Adds an email address to the global suppression list. |
| [get\_contact\_by\_email](#get-contact-by-email-tool) | Retrieves marketing contacts by email address. |
| [get\_suppression\_status](#get-suppression-status-tool) | Retrieves global unsubscribe, group unsubscribe, bounce, block, invalid-address, and spam-report state for an email. |
| [list\_connection\_resources](#list-connection-resources-tool) | Lists templates, contact lists, unsubscribe groups, or contact fields. |
| [search\_email\_logs](#search-email-logs-tool) | Searches email logs or retrieves detail for a message. |
| [manage\_contact\_list\_membership](#manage-contact-list-membership-tool) | Adds or removes existing contacts on a list. |
| [get\_email\_stats](#get-email-stats-tool) | Retrieves aggregate email statistics for a bounded date range. |
| [suppress\_email\_for\_group](#suppress-email-for-group-tool) | Adds an email address to an unsubscribe group. |
| [remove\_suppression](#remove-suppression-tool) | Removes a global or group unsubscribe after renewed consent. |

## Install the SendGrid MCP server

Complete the following steps to install a prebuilt MCP server to your project:

1. Sign in to your Workato account.
   
2. Go to **AI Hub > Enterprise MCP > Custom servers**.
   
3. Click **\+ Create MCP server**.
   
4. Go to the **Start with pre-built MCP Servers using your connected apps** section and select the prebuilt MCP server you plan to use.
   
5. Click **Use this server**.
   
6. Provide a name for your MCP server in the **Server name** field.
   
7. Use the **Location** drop-down menu to select the project for the MCP server.
   
8. Go to the **Connections** section and connect to your app account.
   
9. Select the connection type you plan to use for the MCP server template.
   
   - **User's connection**: MCP server tools perform actions based on the identity and permissions of the user who connects to the application. Users authenticate with their own credentials to execute the skill.
   - **Your connection**: This option uses the connection established by the recipe builder and follows the same principles as normal app connections.
   
   ![Select your connection type](/assets/connection-type.Cor-6PJN.png)_Select your connection type_
   
   > **VERIFIED USER ACCESS AUTHENTICATION REQUIREMENTS**
   > 
   > Only app connections that use OAuth 2.0 authorization code grant are available for user's connection. Refer to [Verified user access](/en/mcp/verified-user-access) for more information.
   
10. Complete the app-specific connection setup steps in the following section.
    

## SendGrid connection setup

View SendGrid connection setup steps

The SendGrid connector uses API key authentication.

### API version

SendGrid's connector uses the Web API v3 for integration with Workato. Refer to the SendGrid [API documentation](https://sendgrid.com/docs/API_Reference/index.html) for more information.

### Prerequisites

Ensure that your API key has the correct permissions before you connect to SendGrid in Workato:

1. Go to **Settings > API Keys** in your SendGrid account.
   
2. Click **Create API Key**.
   
3. Select **Restricted Access** under **API Key Permissions** and set **Mail Send** to **Full Access**.
   
   > **VERIFY ACCESS**
   > 
   > If a 403 error occurs after you assign permissions, switch the API key to **Full Access** to test whether missing permissions cause the issue. Revert to **Restricted access** with only the required scopes after verification to maintain security best practices.
   
4. Assign any additional required scopes based on your application's needs.
   
5. Use this API key in your [Workato connection setup](#connection-setup).
   

### Connect to SendGrid with an API key

Complete the following steps to set up a SendGrid connection in Workato:

1. Enter a unique **Connection name** to identify your SendGrid account in Workato.
   
   ![SendGrid connection setup](/assets/sendgrid-connection-setup.DMwgZLjL.png)_Name your connection_
   
2. Enter your **API Key**. Refer to the [Prerequisites](#prerequisites) section to create an API key.
   
3. Click **Connect** to complete the setup.
   

### SendGrid role requirements

Each tool's availability depends on which SendGrid API key scopes the connected account has. A request without the required scope returns a permission-denied outcome rather than a partial result. Refer to the SendGrid [API Keys](https://www.twilio.com/docs/sendgrid/ui/account-and-settings/api-keys) documentation for the complete list of restricted-access scopes.

### Recipe function configuration

Edit the **server\_config** recipe to configure the SendGrid MCP server's behavior:

| Key | Description |
| --- | --- |
| `allowed_senders` | Enter a comma-separated list of addresses [send\_email](#send-email-tool) and [send\_template\_email](#send-template-email-tool) can send from. Use `*` as a wildcard character, for example: `noreply@example.com,*@example.org`. Leave blank to allow any sender. |
| `allowed_recipients` | Enter a comma-separated list of addresses a send can target for `to`, `cc`, and `bcc`. Use `*` as a wildcard character, for example: `noreply@example.com,*@example.org`. Leave blank to allow any recipient. |
| `allowed_templates` | Enter a comma-separated list of the dynamic template IDs [send\_template\_email](#send-template-email-tool) can use. Leave blank to allow any template. |
| `allowed_lists` | Enter a comma-separated list of the contact list IDs [upsert\_contacts](#upsert-contacts-tool) and [manage\_contact\_list\_membership](#manage-contact-list-membership-tool) can use. Leave blank to allow any list. |
| `allowed_unsubscribe_groups` | Enter a comma-separated list of the unsubscribe group IDs a send or [suppress\_email\_for\_group](#suppress-email-for-group-tool) can use. Leave blank to allow any group. |
| `allowed_attachment_types` | Enter a comma-separated list of the MIME types to allow as attachments in the [send\_email](#send-email-tool) and [send\_template\_email](#send-template-email-tool) tools, such as `application/pdf,image/png`. Leave blank to allow any type. |
| `allowed_contact_fields` | Enter a comma-separated list of the custom contact field IDs [upsert\_contacts](#upsert-contacts-tool) can set. Leave blank to allow any field. |
| `template_group_map` | Enter `template_id=group_id` pairs, comma-separated, to bind a dynamic template to its unsubscribe group, for example `d-abc=34351,d-def=34352`. Leave blank for no binding. |
| `reporting_timezone` | Enter the IANA time zone [get\_email\_stats](#get-email-stats-tool) uses to calculate the default end date when you don't supply one. Leave blank for `UTC`. |
| `max_recipients_per_request` | Enter the largest combined `to`, `cc`, and `bcc` recipient count a single send allows. Leave blank for no limit. |
| `max_categories` | Enter the largest number of categories a single send allows. Leave blank for SendGrid's limit of `10`. |
| `max_category_length` | Enter the longest category length in characters. Leave blank for SendGrid's limit of `255`. |
| `max_custom_args_bytes` | Enter the largest combined size of custom argument keys and values, in bytes. Leave blank for SendGrid's limit of `10000`. |
| `max_message_bytes` | Enter the largest combined size of text, HTML, and attachment content, in bytes. Leave blank for SendGrid's limit of `30000000`. |
| `max_contacts_per_upsert` | Enter the largest number of contacts [upsert\_contacts](#upsert-contacts-tool) accepts in one request. Leave blank for `1000`. |
| `max_contacts_per_membership_change` | Enter the largest number of contacts [manage\_contact\_list\_membership](#manage-contact-list-membership-tool) accepts in one request. Leave blank for `100`. |
| `max_log_results` | Enter the largest number of results [search\_email\_logs](#search-email-logs-tool) can return in one request. Leave blank for SendGrid's limit of `1000`. |
| `max_log_search_days` | Enter the longest search window [search\_email\_logs](#search-email-logs-tool) allows between its start and end time, in days. Leave blank for SendGrid's limit of `30`. |
| `group_suppression_enabled` | Configure whether [suppress\_email\_for\_group](#suppress-email-for-group-tool) can run. Defaults to `true`. |
| `enabled` | Configure the availability of each tool, for example: `enabled.send_email`. All tools are turned on by default. |

View recipe function configuration steps

Complete the following steps to configure the SendGrid MCP server:

1. Sign in to your Workato account and go to **Projects**.
   
2. Go to the project that contains your MCP server.
   
3. Open the **server\_config** recipe.
   
4. Edit the value in the step for the setting you plan to change. For example, change `group_suppression_enabled` to `false` or lower `max_message_bytes`.
   
5. Save and start the recipe for the new value to take effect.
   

## How to use SendGrid MCP server tools

Refer to the following sections for detailed information on available tools:

### send\_email tool

The **send\_email** tool sends an email using text or HTML content you supply, with optional attachments, categories, and custom tracking arguments. You can optionally test a send through SendGrid's sandbox validation without delivering it. Your LLM uses this tool for a message with exactly one primary recipient, a sender on the [sender allowlist](#recipe-function-configuration), and text or HTML content instead of a template. A successful result means the server accepted the message for processing. It doesn't confirm delivery.

**Try asking**:

- `Send jordan@example.com a note confirming their appointment, with this text.`
- `Email riley@example.com this HTML content with the subject "Your receipt" and attach this invoice PDF.`
- `Email jordan@example.com this content, CC'ing my manager.`
- `Send a test version of this email through the sandbox before sending it for real.`

### send\_template\_email tool

The **send\_template\_email** tool sends an email using an [allowlisted](#recipe-function-configuration) dynamic template, with optional attachments. Your LLM uses this tool to send a template by its ID, supplying only the values its placeholders need. Your LLM must target the same unsubscribe group a template is bound to in [Recipe function configuration](#recipe-function-configuration), if one is configured.

**Try asking**:

- `Send jordan@example.com our welcome-email template with their first name filled in.`
- `Use the order-confirmation template to email riley@example.com these order details.`
- `Send this template to these recipients with their account details.`

### upsert\_contacts tool

The **upsert\_contacts** tool creates new marketing contacts or updates them if they already exist, in batches capped by [max\_contacts\_per\_upsert](#recipe-function-configuration). Your LLM uses this tool when a contact needs to exist with certain values regardless of whether it already exists in SendGrid, such as when syncing from an external system. It can also add the contacts to an [allowlisted](#recipe-function-configuration) list and set [allowlisted](#recipe-function-configuration) custom fields. The upsert batch submits as one asynchronous job.

**Try asking**:

- `Synchronize these contacts into our newsletter audience.`
- `Add or update these customer records in SendGrid with their current email and name.`
- `Upsert these contacts and add them all to our launch list in one step.`

### get\_contact\_job\_status tool

The **get\_contact\_job\_status** tool retrieves the status of a contact upsert or list-membership job. Your LLM uses this tool after [upsert\_contacts](#upsert-contacts-tool) or [manage\_contact\_list\_membership](#manage-contact-list-membership-tool) returns a queued job.

**Try asking**:

- `Check the status of that contact sync job.`
- `Has the list-membership update for these contacts finished yet?`
- `Is that contact upsert job done, and did everything succeed?`

### suppress\_email tool

The **suppress\_email** tool adds an email address to the global suppression list and records the consent source, event time, and reason. Your LLM uses this tool only for an explicit global unsubscribe or do-not-contact request. [suppress\_email\_for\_group](#suppress-email-for-group-tool) handles category-specific opt-outs.

**Try asking**:

- `Suppress jordan@example.com from all future emails, because they asked to unsubscribe.`
- `Add riley@example.com to our global do-not-contact list, because they emailed support requesting it.`
- `Globally suppress this address based on the opt-out request in this ticket.`

### get\_contact\_by\_email tool

The **get\_contact\_by\_email** tool retrieves marketing contacts by one or more email addresses. Your LLM uses this tool to confirm whether specific contacts already exist or to retrieve their current details. It returns a normalized match or a not-found result for each address instead of a fuzzy search.

**Try asking**:

- `Look up the contact record for jordan@example.com.`
- `Check whether riley@example.com and jordan@example.com are already in our contacts.`
- `Retrieve the current profile for this contact by their email.`

### get\_suppression\_status tool

The **get\_suppression\_status** tool retrieves global unsubscribe, group unsubscribe, bounce, block, invalid-address, and spam-report state for an email. Your LLM uses this tool to check whether or why an address may not receive email, optionally narrowing to specific checks. This tool doesn't remove a suppression or guarantee future delivery.

**Try asking**:

- `Check whether jordan@example.com is suppressed or bouncing.`
- `Why might riley@example.com not be receiving our emails?`
- `Show me the suppression and deliverability status for this address.`

### list\_connection\_resources tool

The **list\_connection\_resources** tool lists [allowlisted](#recipe-function-configuration) templates, contact lists, unsubscribe groups, or contact fields. Your LLM uses this tool to retrieve an ID for a later action. This tool is read-only.

**Try asking**:

- `List the allowlisted email templates I can send from.`
- `What contact lists are allowlisted for this connection?`
- `Show me the writable contact fields and unsubscribe groups available to me.`

### search\_email\_logs tool

The **search\_email\_logs** tool searches email logs for a message by ID or by time range and recipient address, subject, category, delivery status, or failure reason. Your LLM uses this tool to investigate message-level delivery within the provider's 30-day retention window.

**Try asking**:

- `Search email logs for messages sent to jordan@example.com last week.`
- `Find the bounced emails to riley@example.com in the past few days.`
- `Get the full event history for this specific message ID.`

### manage\_contact\_list\_membership tool

The **manage\_contact\_list\_membership** tool adds or removes existing contacts from an [allowlisted](#recipe-function-configuration) list by their contact ID or email, in batches capped by [max\_contacts\_per\_membership\_change](#recipe-function-configuration). Your LLM uses this tool for explicit membership changes involving known contacts. This tool doesn't create contacts or lists. Check the resulting job with [get\_contact\_job\_status](#get-contact-job-status-tool) to confirm the change completed.

**Try asking**:

- `Add jordan@example.com to our VIP contacts list.`
- `Remove riley@example.com from our product-updates list.`
- `Add these existing contacts to our newsletter list.`

### get\_email\_stats tool

The **get\_email\_stats** tool retrieves aggregate email statistics for a bounded date range. Your LLM uses this tool for account-level trends such as delivery, bounces, opens, clicks, spam reports, and unsubscribes, bucketed by day, week, or month. It can narrow to specific metrics or include derived rates such as bounce and open rate. This tool isn't for answering what happened to one recipient.

**Try asking**:

- `Show me email delivery statistics for the past 30 days.`
- `What's our bounce rate and open rate for last month?`
- `Compare our weekly email performance over the past quarter.`

### suppress\_email\_for\_group tool

The **suppress\_email\_for\_group** tool adds an email address to an [allowlisted](#recipe-function-configuration) unsubscribe group. Your LLM uses this tool only for an explicit category-specific opt-out. [suppress\_email](#suppress-email-tool) handles global do-not-contact requests. This tool is enabled by default. Refer to the [Recipe function configuration](#recipe-function-configuration) section to disable this tool.

**Try asking**:

- `Unsubscribe jordan@example.com from our promotional emails group only.`
- `Opt riley@example.com out of the product-update category, not all emails.`
- `Apply a category-specific suppression for this unsubscribe group.`

### remove\_suppression tool

The **remove\_suppression** tool removes a global or group unsubscribe after renewed consent. Your LLM uses this tool only with authoritative evidence that the person renewed consent for the requested scope. It requires your explicit approval before completing the removal. This tool doesn't clear bounce, block, invalid-address, or spam-report records.

**Try asking**:

- `Remove the global suppression on jordan@example.com, because they resubscribed on our website.`
- `Restore riley@example.com's eligibility for our promotional emails group based on their renewed opt-in.`
- `They asked to be added back to our list after unsubscribing. Here's the evidence.`

## Getting started

View and manage your MCP server tools in the **Details** tab **Tools** section. Tool management provides the following capabilities:

- [Start tools](/en/mcp/manage-tools#start-tools)
- [Remove tools](/en/mcp/manage-tools#remove-tools)
- [Edit tools](/en/mcp/manage-tools#edit-tools)
- [Add tools](/en/mcp/manage-tools#add-tools)
- [Edit your LLM-facing MCP server description](/en/mcp/prebuilt-mcps#edit-llm-facing-mcp-server-description)

> **TOOLS MUST BE STARTED**
> 
> Your LLM can only access active tools in your MCP server connector.

---
