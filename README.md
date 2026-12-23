# SmartProperty Atlas for Claude

SmartProperty Atlas connects Claude to your SmartProperty account so you can work on HOA and condominium reserve studies in plain language: the property's component inventory, funding plans, reserve balances, projects and maintenance, simulations of how the reserve fund holds up, and board-ready reports.

## What it includes

- **The SmartProperty Atlas connector**: the remote MCP server at `https://hoa-mcp.smartproperty.ai/mcp`. You sign in with your SmartProperty account, and Atlas acts only on the workspaces and properties that account can open, with the permissions your SmartProperty role gives you. The plugin runs no local code and stores nothing on your computer.

## What it can do in your name

Most tools only read. The ones below change things, and Claude asks for your approval before each one runs.

**Create and change records in SmartProperty**
- Create, update and delete **reserve studies** (`create_sp_reserve_study`, `update_sp_reserve_study`, `delete_sp_reserve_study`). Deleting a reserve study removes that budget year's component list and funding plans.
- Create, update and delete **components** in a property's inventory (`create_sp_components`, `update_sp_components`, `delete_sp_component`).
- Create, update and delete **maintenance tasks** (`create_sp_maintenance_task`, `update_sp_maintenance_task`, `delete_sp_maintenance_task`).

**Publish reports into SmartProperty**
- Save an approved one-page Executive Summary PDF to a property's files, in Reports > Executive Summaries, where the property manager and anyone with access to that property's files can see it (`upload_sp_lrs_executive_summary`).
- Build the month's Executive Summary for every property you are assigned in the workspace, and save each one that passes its checks to that property's files (`upload_sp_portfolio_executive_summaries`).

**Change which workspace you are working in**
- Switch this connection to another workspace you are already a member of (`select_workspace`). It changes nothing about who has access to what, and it does not move the workspace open in the SmartProperty web app.

**Delete what Atlas remembers**
- Retire a note Atlas saved about a property in an earlier conversation (`forget`). The note is marked out of date rather than erased. Atlas's notes are kept by Atlas, never in your SmartProperty records.

**Edits that are not saved anywhere**
- Changes to a working copy of the reserve study (adding, excluding or reclassifying components, applying completed projects) and to report drafts last only for the conversation and write nothing to SmartProperty.

Atlas cannot send email or messages, make or take payments, post accounting entries, or change users, roles or permissions.

## What it sends to other services

- **SmartProperty**: every read and write goes to SmartProperty's API with your own sign-in.
- **Anthropic**: when you ask Atlas to draft a board report, sales presentation or report narrative, the figures for that report are sent to Anthropic's API to write the text. Nothing else is sent to any other service.

## Requirements

A SmartProperty account with access to at least one workspace. What you can see and change follows your SmartProperty role.

## Support

- Guide: https://www.smartproperty.com/atlas/claude
- Privacy policy: https://www.smartproperty.com/privacy
