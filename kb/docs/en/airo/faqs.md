---
url: 'https://docs.workato.com/en/airo/faqs.md'
description: >-
  Answers to common questions about Workato AIRO, including enablement, AIRO
  Connect (MCP), security, data retention, and support.
---

# AIRO FAQs

Get answers to frequently asked questions (FAQs) about AIRO, including getting started, blueprints, AIRO Connect, and security.

## Getting started

### Why doesn't AIRO appear in my workspace?

View answer

Check the following if AIRO doesn't appear in your workspace:

- Confirm that a workspace admin has [enabled AIRO](/en/airo#enable) in **Workspace admin > Settings > Workato AI** for the workspace you're using. AIRO is turned on separately for each workspace, so it may be available in one workspace but not another.
- Confirm that AIRO is included in your Workato plan. Contact your Customer Success Manager if you're unsure.

### Can I turn on AIRO in Development but not in Production?

View answer

No. AIRO is turned on or off for the entire workspace. You can't enable it in Development without also enabling it in Production.

### Can I turn on AIRO for only some of my workspaces?

View answer

Yes. A workspace admin can turn AIRO on or off for each workspace individually. If you use Automation HQ, AIRO becomes available at the Automation HQ level, and you then turn it on or off for each child workspace.

## What AIRO can do

### Which AI models does AIRO use? Can I choose a model or bring my own LLM?

View answer

AIRO uses several AI models and selects the model for each task to balance speed, cost, and accuracy. You can't choose the model or bring your own LLM for AIRO.

### Does AIRO support languages other than English?

View answer

You can chat with AIRO in other languages, and it replies in the language you use. The AIRO interface isn't localized yet, so the buttons and menus AIRO mentions may appear in English and may not match your localized Workato interface.

## Blueprints

### Where are files I upload to AIRO blueprints stored?

View answer

Files you upload to a blueprint, such as a requirements document, are stored indefinitely in file storage that belongs only to your workspace. They don't appear in a folder you can browse in Workato.

## AIRO Connect (MCP)

### When should I use AIRO Connect instead of AIRO in the Workato UI?

View answer

Quality and performance are the same in both, so choose based on where you prefer to work. Use AIRO in the Workato UI to work visually, or use [AIRO Connect](/en/airo/mcp) from an MCP-compatible AI client such as Claude Code or Cursor. You can use both. For example, some teams have business users work in the Workato UI while developers use AIRO Connect.

### Which AI client should I use with AIRO Connect?

View answer

Use a coding-focused client such as Claude Code, Cursor, or Codex CLI to build recipes and other complex solutions. These clients are well suited to long, multi-step tasks.

Claude Desktop and ChatGPT also work. Whichever client you use, choose a model that is strong at reasoning and tool use, because the model coordinates calls to AIRO Connect.

Refer to [Set up AIRO Connect](/en/airo/mcp/connect) for supported clients and setup steps.

### How do I switch the workspace or environment my MCP client connects to?

View answer

If your AIRO connection uses OAuth 2.0 authentication, your connection is scoped to the workspace and environment active in your browser when you sign in.

Complete the following steps to switch the workspace or environment AIRO is scoped to:

1. Disconnect AIRO Connect in your MCP client.
   
2. In your browser, switch to the Workato workspace and environment you plan to use.
   
3. Reconnect and sign in again with OAuth 2.0.
   

Some clients, including Claude Code, Claude Desktop, and Cursor, cache the sign-in by server URL. If reconnecting takes you back to the old workspace without prompting you to sign in, clear the saved sign-in for AIRO Connect in your client before trying again.

If your AIRO connection uses API token authentication, each token is scoped to one environment. Create a separate API client and token for each environment you plan to connect to.

Refer to [Set up AIRO Connect](/en/airo/mcp/connect) for setup details.

## Security, data, and access

### Does Workato use my data to train AIRO's models?

View answer

No. Workato doesn't use your data to train or improve AI models. Workato uses only usage information to improve the AIRO experience. This includes intent, drop-offs, conversation length, and sentiment scores and categorizations that AIRO creates automatically. Refer to the [AI feature addendum](https://www.workato.com/legal/ai-feature-addendum) for the full terms.

### Can AIRO see my connection credentials?

View answer

AIRO can't see credentials stored in your connections. It chooses from connections that already exist in your workspace and asks you to confirm before using one. Don't paste credentials into a chat with AIRO. Anything you type becomes part of the conversation and may be retained in chat history.

### How long does AIRO keep my chat history?

View answer

AIRO retains your chat history until you delete it. Refer to [Manage chats with AIRO](/en/airo/chat/manage) to rename or delete a chat.

### Can I control which users can use AIRO?

View answer

AIRO access is controlled per workspace:

- When a workspace admin turns on AIRO for a workspace, everyone with access to that workspace can use it. An admin can turn AIRO off for any workspace.
- In the Workato UI, AIRO acts with your permissions. It can't view or change anything you couldn't view or change yourself.
- AIRO Connect supports OAuth 2.0 connections and API token connections. An OAuth 2.0 connection acts as the authenticated user. An API token connection acts as the workspace owner, and the **AIRO MCP Server** permission on the API client role gives it access to all AIRO Connect tools and projects in that environment.

Refer to [Choose an authentication method](/en/airo/mcp#choose-an-authentication-method) for the access boundary of each method.

## Support

### How do I report a problem with an AIRO response?

View answer

Ask AIRO to open a support ticket for you in the Workato UI, or contact Workato Support directly. Include your workspace, the [conversation ID](/en/airo/chat/manage#copy-a-conversation-id), what you asked AIRO, roughly when you asked it, and what went wrong.

---
