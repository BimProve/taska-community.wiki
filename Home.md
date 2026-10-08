# Taska for integrators and developers

Taska is a BIM Collaboration Infrastructure that runs inside Autodesk Revit, Autodesk Navisworks and the standalone Taska desktop app.
This wiki is for people who **connect other software to Taska**: scripts, Dynamo or pyRevit tools, internal services
and AI assistants.

> Looking for how to work with Taska in Revit? See the **[User Manual](https://bim-prove.notion.site/User-Manual-3e27ad7d1f0780b19479f805a72974f3)**.

## What you can build

- **Scripts and services** that read and change Taska data through the **local Public API** — an HTTP API served by
  the Taska host running on the user's machine. Create issues from clash reports, export overdue issues to Excel,
  capture Revit viewpoints, exchange BCF archives.
- **AI assistants** (Claude Desktop, Claude Code, Codex and other MCP clients) that work with Taska through the
  **Taska MCP server**.

Both work on behalf of the user who is signed in to Taska, with that user's rights. No backend credentials are ever
handed out.

## Where to start

| I want to… | Read |
|---|---|
| Understand how the pieces fit together | [Overview](1.1-Overview) |
| Install Taska and the API prerequisites | [Installation](1.2-Installation) |
| Make my first API call in five minutes | [Quick Start](1.3-Quick-Start) |
| Find a running host and authenticate | [Hosts and Discovery](2.1-Hosts-and-Discovery), [Integration Keys and Scopes](2.2-Integration-Keys-and-Scopes) |
| Work with issues, comments, attachments… | [Public API](4.1-API-Basics) |
| See complete, runnable examples | [API Cookbook](4.15-API-Cookbook) |
| Connect an AI assistant | [MCP Overview](5.1-MCP-Overview), [MCP Installation](5.2-MCP-Installation) |
| Solve a problem | [Troubleshooting](6.2-Troubleshooting), [Logs and Support](6.3-Logs-and-Support) |

## Contents

1. **Getting Started** — [Overview](1.1-Overview) · [Installation](1.2-Installation) · [Quick Start](1.3-Quick-Start)
2. **Concepts** — [Hosts and Discovery](2.1-Hosts-and-Discovery) · [Integration Keys and Scopes](2.2-Integration-Keys-and-Scopes) · [Backends](2.3-Backends)
3. **Team and Permissions** — [Members and Roles](3.1-Members-and-Roles) · [Permissions Reference](3.2-Permissions-Reference)
4. **Public API** — [Basics](4.1-API-Basics) · [Conventions](4.2-API-Conventions) · [Deletions and Confirmations](4.3-API-Deletions-and-Confirmations) ·
   [Projects](4.4-API-Projects) · [Issues](4.5-API-Issues) · [Recycle Bin](4.6-API-Recycle Bin) · [Comments](4.7-API-Comments) ·
   [Attachments](4.8-API-Attachments) · [Views](4.9-API-Views) · [BCF](4.10-API-BCF) · [Users and Profile](4.11-API-Users-and-Profile) ·
   [Members and Roles](4.12-API-Members-and-Roles) · [Activity and Inbox](4.13-API-Activity-and-Inbox) ·
   [Dashboard](4.14-API-Dashboard) · [Cookbook](4.15-API-Cookbook)
5. **AI Assistants (MCP)** — [Overview](5.1-MCP-Overview) · [Installation](5.2-MCP-Installation) · [Tools](5.3-MCP-Tools) ·
   [Prompts and Resources](5.4-MCP-Prompts-and-Resources) · [Safety](5.5-MCP-Safety) · [Limits and Tips](5.6-MCP-Limits-and-Tips)
6. **Help** — [FAQ](6.1-FAQ) · [Troubleshooting](6.2-Troubleshooting) · [Logs and Support](6.3-Logs-and-Support) ·
   [Release Notes](6.4-Release-Notes)

