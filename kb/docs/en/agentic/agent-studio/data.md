---
url: 'https://docs.workato.com/en/agentic/agent-studio/data.md'
description: >-
  Learn how Agent Studio genies use data tables, knowledge bases, and skills,
  and review data residency, security, and conversation retention
  considerations.
---

# Agent Studio data

Agent Studio genies use data to process your workflows. This requires storing essential recipe information in [Data tables](/en/data-tables) and uploading and maintaining data in [knowledge bases](/en/agentic/agent-studio/knowledge-bases/knowledge-bases) and [skills](/en/agentic/skills).

## Data residency

Data residency refers to which geographic region processes and stores the data associated with genie interactions. Data residency is a critical consideration for organizations subject to data localization requirements such as GDPR, country-specific data sovereignty rules, or financial services regulations governing cross-border data transfers.

> **DATA CENTER LOCATIONS**
> 
> Genies are available to all users in the US, EU, AU, SG, and JP data centers. Genie models are hosted in the US, EU, and APAC regions and respect data residency requirements where possible. Contact your Customer Success representative if you're interested in using genies or require additional information.

This means that selecting the appropriate Workato data center for your workspace is the primary mechanism for ensuring model inference happens in the correct region. If your organization is subject to EU data localization requirements, your workspace should be in the EU data center - which routes model inference to EU-hosted models.

## Data security

Development and staging environments exist to test genie behavior before deploying to production. Testing requires conversations, skill invocations, and Knowledge base queries. Don't use real production data, including customer records, employee personal information, financial data, or patient records. Workato recommends that you use synthetic data for testing.

The risks of using production data in lower environments include the following:

- **Data exposure**: Lower environments typically have less restrictive access controls than production. Developers, testers, and contractors who have legitimate access to the lower environment may not have legitimate access to the production data. Using production data in the lower environment exposes it to a broader audience than intended.
  
- **Regulatory violation**: Using real personal data in a lower environment without appropriate controls may violate the regulation's data handling requirements if your data is subject to GDPR, HIPAA, CCPA, or other privacy regulations. Particularly if the lower environment is hosted in a different region from the production environment.
  
- **Data quality contamination**: Test operations that create, update, or delete records using production data can contaminate production data quality even in an isolated environment if the environment boundaries aren't correctly enforced.
  
- **Use synthetic data in development and staging environments**: Synthetic data should be realistic enough to test the genie's behavior, including realistic names, plausible values, and representative data structures. Invest in a synthetic data generation process rather than copying production data for genies that require large volumes of realistic test data.
  

## Conversation data retention

Agent Studio genie conversation data has a fixed 90-day retention period. This retention period isn't configurable.

Workato purges conversation content 90 days after a conversation's last message, including prompts and responses. Operational metadata used for billing and auditing is retained.

Refer to [Data retention policies](/en/security/data-protection/data-retention/) for information on platform data retention for other data, such as job history.

### How retention works

Each conversation has a 90-day retention period starting from the last message sent.

- Sending a new message starts a new 90-day retention period.
- Opening or viewing a conversation doesn't reset the retention period.
- Each thread in a channel with multiple users, such as a Slack help desk channel, is a separate conversation with an individual retention period.
- Conversations already inactive for more than 90 days are purged immediately, not given a new 90-day period.

```mermaid
flowchart TB
    a("<strong><u>Conversation</u></strong> <br/> Message sent or received. <br/> Threads in channels with multiple <br/> users are separate conversations.")
    b("90-day retention period starts from the last message")
    c{{&nbsp;&nbsp;New message <br/> sent within <br/> 90 days?&nbsp;&nbsp;&nbsp;&nbsp;}}
    d(("Day 90 <br/> reached"))
    e("<strong><u>Content purged</u></strong> <br/> Messages, uploaded files, <br/> prompts and responses")
    f("<strong><u>Metadata retained</u></strong> <br/> Conversation ID, timestamps, status, <br/> token counts, credits, feedback, <code>user_id</code>")
    g("<strong><u>Deletion audit event</u></strong> <br/> Generated for each purge <br/> Doesn't contain conversation content")
    i("<strong><u>Optional: Retain records</u></strong> <br/> in your own system <br/> with Developer API or <br/> audit log streaming")

    a --> b
    b --> c
    c --<strong>Yes</strong><br/> Retention <br/> period resets--> b
    c --<strong>No</strong>--> d
    d --> e
    d --> f
    d --> g
    b -. Before the <br/> data purge .-> i

classDef default fill:#fff,stroke:#5159f6,stroke-width:4px,color:#000;
classDef WorkatoBlue fill:#5159f6,stroke:#5159f6,stroke-width:2px,color:#fff;
classDef WorkatoTeal fill:#67eadd,stroke:#67eadd,stroke-width:2px,color:#000;
classDef WorkatoPurple fill:#d5d0fe,stroke:#d5d0fe,stroke-width:2px,color:#000;
classDef WorkatoPink fill:#fff,stroke:#f66,stroke-width:4px,color:#000;

class a WorkatoPink
class c WorkatoBlue
class d WorkatoTeal
class i WorkatoPurple
class b,e,f,g default
```

### What Workato purges and retains

Workato purges conversation content from customer-facing stores and retains the operational metadata used for billing and auditing. For example:

- **Purged data**: Messages, uploaded files, and other content you or your end users submit or receive during the conversation.
- **Retained data**: Conversation ID, timestamps, conversation length, status, error codes, token counts, credits, user feedback, and `user_id`.

Purged content can't be recovered. Refer to [Keep records beyond 90 days](#keeping-records) to export data you need to retain before the conversation retention period expires.

### Purged conversations

A purged conversation appears differently depending on where you access it:

**Conversations list**

A purged conversation displays **Content removed** instead of the topic in the genie's **Conversations** tab. A tooltip explains the automatic 90-day removal:

- The **Participants** column shows a dash because that metadata becomes unrecoverable, in addition to the conversation content.
- The **Source** column keeps the app icon but drops the channel name because the app type is stored separately from the unrecoverable metadata.
- **Started at**, **Last message at**, and **Conversation ID** remain populated.

![The Conversations tab showing purged conversations labeled Content removed, with a tooltip explaining the 90-day removal.](/assets/conversations-tab-content-removed.C5B0TLXV.png)_A purged conversation shows Content removed on the Conversations tab_

**Conversation details**

Opening a purged conversation shows a **Conversation content removed** message. Retained metadata, such as the conversation ID and timestamps, remains visible in the sidebar. Fields derived from the purged content, including participants, the conversation's channel, and reply mode, are blank. The message thread can't be recovered.

![A purged conversation's detail page showing a Conversation content removed message, with the conversation ID and timestamps visible in the sidebar and participants blank.](/assets/conversation-detail-purged.f8qSxHG0.png)_A purged conversation on the Conversation details page_

**Slack and Microsoft Teams**

The genie can continue responding in the same thread, but notes that earlier messages have passed the 90-day retention period and are no longer available as context. Workato can't delete source messages in Slack or Microsoft Teams, so those messages remain visible to users in the channel.

The following example shows a thread before and after purge:

![A Slack thread in the HR Helpdesk channel where the genie answers using the full conversation history](/assets/slack-thread.BR3wSHWA.png)_Before purge: the genie answers with the full thread history_

![A Slack thread where the genie posts a notice that earlier messages passed the 90-day retention window and were removed](/assets/slack-thread-purged.DCce8GCH.png)_After purge: the genie notes that the earlier messages were removed_

The Developer API returns a purged conversation's retained metadata with `content_purged` as the `retention_status`. No content is returned.

### Deletion audit event

Each purge generates an audit event that records information about the deletion, including the conversation ID, workspace, timestamps, and retention policy applied. The event doesn't contain conversation content.

You can send these events to an external destination through [audit log streaming](/en/features/activity-audit-log-streaming) to maintain a record that the retention policy was applied.

### Retain records for longer than 90 days

You can retrieve and store conversation records in your own system before they're purged if your organization needs to retain conversation records for longer than 90 days.

Ask your Business Technology team to configure either of the following to collect conversation data:

- **Use the Agent Studio Developer API** to query [conversation data programmatically](/en/workato-api/agent-studio#conversations).
- **Use audit log streaming** to send conversation data to an external destination, such as Amazon S3, Splunk, or Datadog. [Set up audit log streaming](/en/features/activity-audit-log-streaming#setting-up-audit-log-streaming) and enable **Genie conversation events** to include conversation messages and responses.

Audit log streaming captures events only after you enable it. Configure streaming before you need to retain records.

**Genie conversation events** are separate from the deletion audit event described in [Deletion audit event](#deletion-audit-event).

#### Common uses

Retained conversation records provide an audit trail for contractual or regulatory compliance, evidence to review a support case or dispute, and a growing dataset for performance tuning and usage analysis.

- **Meet contractual or regulatory retention requirements**: Use audit log streaming, because it captures every conversation continuously after it's enabled.
- **Investigate a specific support issue or dispute**: Use the Developer API to pull the record for one conversation on demand.
- **Analyze usage patterns and trends across conversations**: Use audit log streaming and export the data to your own warehouse for bulk analysis.
- **Build evaluation or regression-test datasets**: Use the Developer API or audit log streaming, depending on whether you need a defined sample or an ongoing feed.
- **Review real interactions to improve genie performance**: Use the Developer API to spot-check recent conversations.

---
