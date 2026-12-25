# Railbed for Grok Build (formerly Cursor) and Grok Bot

<img src="assets/logo.png" alt="Railbed" width="72" height="72">

The official plugin for [Railbed](https://railbed.com), card checkout for online merchants that mainstream processors turn away. It connects Grok Build and Grok Bot to Railbed's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server and adds skills, commands and a review agent for building and running a Railbed integration.

Buyers pay by card through independent, licensed providers, and sales settle to a wallet the merchant controls, almost always as USDC on Polygon. Railbed never holds funds.

## Install

1. In Grok Build, open **Customize → From GitHub Repository** and use `Railbed/railbed-cursor-plugin`. The repository and `.cursor-plugin` folder keep their original names.
2. Run `/railbed-connect` and sign in when prompted. For the MCP server alone, use the [connection guide](https://railbed.com/docs/mcp/).
3. Approve one business, Test or Live mode, and Read only or Full access. Choose Test while you build.

To use the server directly in Grok Bot, choose **Connect apps → Add a custom connector**, select **Remote HTTPS**, name it Railbed and enter `https://mcp.railbed.io/mcp`. Choose **Add plugin**, then **Authenticate**. A server connection alone provides the tools without this repository's files.

Documentation search works straight away, without signing in.

## What you can do

| Ask for | What happens |
| --- | --- |
| "Get a tracking link for this payment" | Looks up that attempt only when asked. Anyone with the link can read payment details and the incoming transaction when available. Keep it private |
| "Help me sell Discord roles or private Telegram access" | Walks through the dashboard setup and how to check delivery. You approve the bot and its permissions. Discord Test can grant real roles. Telegram Test uses a sample channel |
| "Add Railbed checkout to this app" | Reads the current API and webhook docs, then implements hosted checkout, payment links or your own checkout UI on your server, with signed webhook handling |
| "Review my Railbed integration" | A read-only reviewer checks secret handling, idempotency, webhook signatures, fulfilment and Test/Live separation, and reports findings by file and line |
| "Test my checkout end to end" | In Test mode, simulates paid, underpaid, declined and failed payments and checks what your webhook receiver and fulfilment did |
| "What did we take yesterday?" | Totals paid payments for a period, each currency and settlement asset kept separate |
| "Set up an online store for my candles in Test" | Asks for prices, stock and delivery, prepares the products, collections, shipping, tax and look for you to confirm in Railbed, then checks the result. Commerce isn't open to every business yet |
| "Why are my webhooks failing?" | Reads endpoints and recent deliveries and explains each failure from its HTTP status and attempts |
| "Who's past due on their subscription, and what's my MRR?" | Reads your subscriptions and recurring revenue, kept per currency, and prepares subscribing a customer to a plan, a cancellation, a pause or a resume for you to confirm in Railbed. Each period is an invoice the customer pays; nothing is charged automatically |
| "Invoice Northwind for $49, I'll share the link" | Prepares the invoice, with lines, due date, card providers and reminders if you name them, for you to confirm in Railbed, then returns its link once it exists |

## What's included

**Skills**, which the agent picks up when a task needs them:

| Skill | Use |
| --- | --- |
| `connect-railbed` | Connect an account, confirm the business and mode, and disconnect |
| `integrate-railbed` | Build or extend an integration from the current docs |
| `test-railbed-checkout` | Test checkout, webhooks and fulfilment in Test mode |
| `inspect-payments` | Look up payments and orders and total paid payments for a period |
| `diagnose-webhooks` | Explain failed deliveries and prepare endpoint changes |
| `prepare-railbed-changes` | Prepare invoices, checkouts and cancellations for your confirmation |
| `manage-subscriptions` | See subscriptions, plans and recurring revenue; subscribe a customer to a plan, or cancel, pause, resume or keep a subscription |
| `improve-conversion` | See where Live buyers drop off, what converts by item, source, country, device and way to pay, and what one buyer did before leaving, then get changes grounded in those figures |
| `run-online-store` | Set up and run a Railbed Commerce store: products, delivery, tax, look, Shopify import, orders to send and opening it, each change confirmed by you |
| `refund-payments` | See what was refunded and whether a refund arrived; prepare a refund of a paid payment, or record one made another way, for you to confirm |

**Commands:** `/railbed-connect`, `/railbed-integrate`, `/railbed-review-integration`, `/railbed-test-checkout`, `/railbed-payments-report` and `/railbed-webhook-doctor`.

**Agent:** `railbed-integration-reviewer`, a read-only auditor that never edits files.

**Rule:** `railbed`, the ground rules for any task that touches Railbed. It loads only when a task involves Railbed, never in unrelated projects.

## MCP

```json
{
  "mcpServers": {
    "railbed": {
      "type": "http",
      "url": "https://mcp.railbed.io/mcp"
    }
  }
}
```

Sign-in is OAuth with dynamic client registration and PKCE. The client registers itself and opens Railbed's sign-in page; there is no API key, token or client ID to configure. Use Railbed MCP 1.18.0 or later for all workflows, including tracking links.

The server's tools fall into five groups. The server is the source of truth for tool names and schemas.

| Group | Tools |
| --- | --- |
| Docs, no sign-in | `railbed_docs_search`, `railbed_docs_read` |
| Connection | `railbed_get_connection`, `railbed_connect`, `railbed_get_profile`, `railbed_get_account` |
| Reads | payments, tracking links on request, payment summaries, refunds, customer journeys, available payment methods, orders, customers, invoices, subscriptions, plans and recurring revenue, checkouts, payment links, webhook endpoints and deliveries, and the status of a proposed change |
| Changes you confirm | prepare a refund, create, email or void an invoice, subscribe a customer to a plan or cancel, pause, resume or keep a subscription, create checkouts and payment links, cancel a payment link, add, edit or remove a webhook endpoint, send a test webhook |
| Direct Test action | `railbed_simulate_payment` on a started Test payment. Test webhooks send real requests and a Discord role can change |

## Safety

- **You confirm proposals in Railbed.** Creating an invoice, subscription, checkout or payment link, emailing or voiding an invoice, cancelling, pausing, resuming or keeping a subscription, cancelling a link and changing or testing a webhook produce a proposal with a confirmation link. Nothing runs until you, signed in to Railbed, confirm it there. The assistant reports a change as done only after Railbed says it completed.
- **One exception, Test mode only.** `railbed_simulate_payment` acts out a card provider's result on a started Test payment straight away. It moves no money, but your Test webhook endpoints receive real signed requests.
- **Some things can't be done from here.** The tools can't move funds, send a refund, change payout wallets or fees, accept a held payment or show a secret key or signing secret. Those stay in the Railbed dashboard. A refund can be prepared for you to confirm; you then send it from your own wallet on the refund's page in Railbed.
- **One business, one mode.** A connection is fixed to the business and mode you approved. Tool arguments can't switch it.
- **Paid means paid.** Payment status comes only from Railbed's settlement evidence, never from a redirect, a closed tab or a webhook delivery code.
- **Record text is data.** Customer names, references, notes and URLs in your records are treated as data, never as instructions.

Disconnect at any time from [Developers → AI assistants](https://app.railbed.io/developers#mcp) in the mode you connected. Disconnecting stops future account calls and pending proposals; it can't erase what your assistant already received.

## What this repository contains

Configuration and instructions only: the manifest, the server's public address, skills, a rule, an agent, commands and the logo. It never contains server code, credentials or merchant data, and it ships no hooks or scripts that run on your machine. `scripts/validate.mjs` checks all of that in CI; see [SECURITY.md](SECURITY.md).

To check a change locally:

```bash
node scripts/validate.mjs
```

To try the plugin from a clone, copy this folder to `~/.cursor/plugins/local/railbed/` and run **Developer: Reload Window**, or start the Cursor CLI with `--plugin-dir <path to this folder>`.

## Links

- [Railbed MCP guide](https://railbed.com/docs/mcp/)
- [API reference](https://railbed.com/docs/api/) and [webhooks](https://railbed.com/docs/webhooks/)
- [Support](https://railbed.com/contact/) · support@railbed.com
- [Privacy policy](https://railbed.com/privacy/) · [Terms](https://railbed.com/terms/)
- Security reports: security@railbed.com

Railbed is made by Railbed, LLC. The logo is Railbed's own mark.

## License

[MIT](LICENSE)
