---
url: 'https://docs.workato.com/en/airo.md'
description: >-
  AIRO is Workato's AI automation engineer that transforms intent into
  production-ready business solutions.
---

# AIRO

[Video](https://www.youtube.com/embed/7RhKRzI6A-I)

## What is AIRO?

AIRO is Workato's AI automation engineer that transforms intent into production-ready business solutions.

Describe the outcome you want, and AIRO designs the solution. It builds the automations, AI agents, Enterprise Skills, APIs, and MCP servers it needs, then helps you deploy, operate, monitor, and improve them. You don't need to be a Workato expert, navigate multiple product pages, or manually stitch together workflows to get started.

Behind every conversation is a team of specialized AI agents. They share context and coordinate their work, understanding your Workato environment from the assets you're building to the jobs running in production.

Your conversation and context follow you wherever you work, so you can start an idea on one page and refine it, inspect a production issue, or modify a recipe from another, all in the same conversation.

## What can AIRO do?

AIRO answers questions about your workspace, such as what a recipe does or why a job failed. It builds solutions either from a plan it drafts based on your requirements or directly from a specific request. It also references playbooks you upload that contain your organization’s policies, standards, and guidelines.

### Answer questions about your workspace

AIRO knows your workspace. It understands the assets in it, the collaborators working in it, which jobs are running, and how assets are performing. Ask what a recipe does, which assets depend on a connection, why a job failed, how many collaborators were active last month, or how usage is trending against your billing period.

Refer to [Acumen](/en/airo/acumen) for what AIRO monitors in production, and [What AIRO knows](/en/airo/knowledge-bases) for the sources behind the answers.

### Build with a plan, or build directly

How AIRO builds depends on the level of detail you provide:

- **Start from requirements**: Give AIRO a product or business requirements document, or a high-level concept, and it produces a [blueprint](/en/airo/blueprints) listing the assets the solution needs. Review the blueprint, change it, then have AIRO build the assets you approve.
- **Start from a specific request**: Describe a single asset, and AIRO builds it directly without a blueprint.
  - [Recipes](/en/airo/build/recipes)
  - [Genies](/en/airo/build/genies)
  - [Custom connectors](/en/airo/build/custom-connectors)
  - [MCP servers](/en/airo/build/mcp-servers)
  - [Data tables](/en/airo/build/data-tables) (AIRO Connect only)

Refer to [Build with AIRO](/en/airo/build) to see which assets you can and can't build directly.

### Answer from your own documentation

Upload [playbooks](/en/airo/knowledge/manage) with your organization's policies, standards, and guidelines, and AIRO references them when it answers questions.

## Where you can use AIRO

Use AIRO throughout Workato, starting from the [homepage](/en/airo/homepage) or the [chat panel](/en/airo/chat) on any page. You can also use [AIRO Connect](/en/airo/mcp) to build and manage workspace assets from an MCP-compatible client such as Claude Code, Claude Desktop, Cursor, ChatGPT, or Codex CLI.

## Enable AIRO in your workspace

Complete the following steps to enable AIRO in your workspace:

1. Go to **Workspace admin > Settings > Workato AI**.
   
2. Click **Enable AIRO**.
   
3. Click **Enable AIRO** again to confirm the changes.
   
   ![AIRO enabled in workspace settings](/assets/airo-enabled.LbOIZbhs.png)_AIRO enabled — click **Disable AIRO** to turn it off_
   

## Quotas

Each workspace has its own AIRO token budget per model, computed over a rolling 60-second window. When a workspace exceeds its budget, subsequent requests are throttled and users may see up to a 30-second delay in AIRO responses until the budget refreshes.

---
