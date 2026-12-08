# Security policy

## Reporting a vulnerability

Please **do not open a public GitHub issue** for security problems. Email **hi@linksushi.com** with what the issue is, how to reproduce it, and what an attacker could do with it.

## Scope

This repository holds the plugin's skills, command and MCP configuration. The MCP server it connects to is `https://linksushi.com/api/mcp`, which uses OAuth 2.1 through Clerk: it never sees or stores your password, and an access token only reaches the pages in workspaces you belong to.
