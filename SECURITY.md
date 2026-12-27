# Security

## Reporting a vulnerability

Please don't open a public issue for a security problem. Email security@railbed.com, or follow the policy at https://railbed.com/security/. We reply from the same address.

## What this repository holds

Configuration and instructions only: the plugin manifest, the public address of Railbed's hosted MCP server, skills, a rule, a review agent, slash commands, a README and the logo.

It never holds server code, API keys, webhook signing secrets, OAuth client secrets or other credentials, internal hostnames, or merchant and buyer data. The plugin ships no hooks and no executable code that runs on your machine; `scripts/validate.mjs` runs only in CI and when you run it yourself.

For an authorized code integration, the optional npm CLI can write project credentials, create a webhook endpoint and simulate a Test payment. See the README for its version and destination.

## How access works

Sign-in and permissions live on Railbed's server, not in this plugin:

- Grok Build signs in with OAuth (authorization code with PKCE, dynamic client registration). No token or key is stored in these files.
- The signed-in person approves one business, Test or Live mode, and Read only or Full access in Railbed. Tool arguments can't change that choice.
- MCP changes require a signed-in person to confirm the proposal in Railbed. The exception is a Test simulation with Full access, which can send real signed webhook requests and grant Discord roles.
- The tools can't move funds, send a refund, change payout wallets, accept held payments or reveal secrets. An Owner can confirm a wallet refund proposal and send the funds separately. An external refund records money already returned elsewhere.

Disconnect at any time from https://app.railbed.io/developers#mcp.

## Controls

- CI runs `node scripts/validate.mjs` (manifest and component checks, HTTPS-only allowlisted MCP host, no inline credentials, a secret scan) and gitleaks over the full history on every push and pull request.
- Adding a new MCP host to the allowlist needs a security review.
