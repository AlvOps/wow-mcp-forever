# Security Policy

## Supported versions

Only the latest commit on `main` is supported. There are no maintained
release branches.

## Reporting a vulnerability

Please do not open a public issue for security problems. Instead, use
GitHub's private vulnerability reporting for this repository
(**Security → Report a vulnerability**), or contact the maintainer through
GitHub if that is not available to you.

Include what you found, how to reproduce it, and what an attacker could do
with it. You should get a reply within a few days.

## Scope notes

- In HTTP mode, set `MCP_AUTH_SECRET`; without it `/mcp` is unauthenticated
  and the server logs a warning saying so.
- The server mints an AWS WAF token with a headless Chromium and caches it in
  `~/.wowhead-token`. Treat that file like a cookie: it is not a credential
  for your accounts, but it should not be shared.
- The server only reads public Wowhead data. It needs no API keys and holds
  no user data.
