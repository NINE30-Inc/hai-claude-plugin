# Security

## Reporting a vulnerability

Please report security issues privately by email to **support@nine30.com** with "Security" in the subject line. Do not open a public GitHub issue for a vulnerability.

Include what you found, how to reproduce it, and what it affects. We acknowledge reports within two business days and keep you informed until the issue is resolved. Please give us reasonable time to fix an issue before disclosing it publicly.

## Scope

- This plugin: its manifests (`.claude-plugin/`, `.cursor-plugin/`), `.mcp.json` and skills.
- The Hai MCP server it connects to, `https://hai.nine30.com/api/mcp`, and its OAuth sign-in.

## What the plugin does

The plugin contains configuration and Markdown only: no scripts, hooks or local programs. Every tool call goes to `https://hai.nine30.com/api/mcp`, authenticated with the OAuth grant you approve in Hai. You choose the grant's permissions and can revoke it at any time on Hai's Connect page. Live trading in your own brokerage account is never started or changed through the plugin.

Privacy policy: https://hai.nine30.com/privacy · Terms: https://hai.nine30.com/terms
