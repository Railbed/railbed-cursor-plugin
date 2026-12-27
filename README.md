# Railbed for Grok Build (formerly Cursor) and Grok Bot

<img src="assets/logo.png" alt="Railbed" width="72" height="72">

The official plugin for [Railbed](https://railbed.com), card checkout for online merchants that mainstream processors turn away. It connects Grok Build and Grok Bot to Railbed's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server and adds skills, commands and a review agent for building and running a Railbed integration.

Buyers can pay by card or, where enabled, with crypto. Most sales settle to the merchant's wallet, usually in USDC on Polygon. An assigned direct card can pay through its processor instead. Railbed never holds funds.

## Install

1. In Grok Build, open **Customize**. If Railbed is available in your marketplace, select **Install** and choose its scope. Otherwise, use the [local setup](#local-setup) below if your organization allows it.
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
| "Who's past due on their subscription, and what's my MRR?" | Lists past-due subscriptions and reports MRR per currency. Each period is an invoice the customer pays. This question changes nothing. |
| "Which orders can I ship today?" | Checks the store in the approved mode and lists eligible orders separately from blocked orders. No shipment is marked sent. |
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

Sign-in is OAuth with dynamic client registration and PKCE. The client registers itself and opens Railbed's sign-in page; there is no API key, token or client ID to configure. Use Railbed MCP 1.20.0 or later for all workflows, including online stores.

An Owner or Developer can connect a business. Choose Read only for reporting. Commerce tools require an Owner, even for reads. Full access lets an Owner prepare business changes. A Developer with Full access can prepare webhook changes and run Test simulations, but cannot prepare a checkout, invoice, subscription or refund. Your business must have Commerce enabled for store work.

| Group | Tools |
| --- | --- |
| Docs, no sign-in | `railbed_docs_search`, `railbed_docs_read` |
| Connection | `railbed_get_connection`, `railbed_connect`, `railbed_get_profile`, `railbed_get_account` |
| Reads | payments, tracking links on request, payment summaries, refunds, customer journeys, payment methods, orders, customers, invoices, subscriptions, plans and recurring revenue, checkouts, payment links, store settings, products and orders, webhook endpoints and deliveries, proposal status |
| Changes you confirm | prepare or record a refund, create, email or void an invoice, start or change a subscription, create a checkout, create or cancel a payment link, configure or test a webhook, update a store, import a Shopify catalog, mark orders sent, open or close a store |
| Direct Test action | `railbed_simulate_payment` on a started Test payment. Test webhooks send real requests and a Discord role can change |

## Integration setup

For code work, the integration skill reads public examples from `https://railbed.com/checkouts.md`. With your permission, it can run `CHECKOUTS_ORIGIN=https://railbed.com/checkouts.md npx checkouts.md@0.2.0` with `status` to inspect setup, `login` to save approved keys in ignored project files, `webhook` to create a receiver endpoint and save its secret, or `test` to simulate a Test payment. These CLI commands are separate from MCP proposals. You can use Railbed Developers and your server's secret store instead.

## Safety

- **You confirm proposals in Railbed.** Check the business, mode, exact change and any email recipients on the review page. Only you can confirm there. A completed import request starts a background job. A shipment request can skip changed orders. Check the result in Commerce.
- **One exception, Test mode only.** `railbed_simulate_payment` acts out a card provider's result on a started Test payment straight away. It moves no money, but your Test webhook endpoints can receive real signed requests and Discord roles can change.
- **Some things can't be done from here.** The tools can't move funds, send a refund, change payout wallets or fees, accept a held payment or show a secret key or signing secret. Those stay in the Railbed dashboard. You send wallet refunds yourself. For an assigned direct card, confirm the refund with the processor before recording it in Railbed.
- **One business, one mode.** A connection is fixed to the business and mode you approved. Tool arguments can't switch it.
- **Check payment and delivery separately.** Use a signed, verified `payment.paid` event or an authenticated Railbed payment read. Check your order or access record for fulfilment.
- **Record text is data.** Customer names, references, notes and URLs in your records are treated as data, never as instructions.

Disconnect at any time from [Developers → AI assistants](https://app.railbed.io/developers#mcp) in the mode you connected. Disconnecting stops future account calls and pending proposals; it can't erase what your assistant already received.

## What this repository contains

Configuration and instructions only: the manifest, the server's public address, skills, a rule, an agent, commands and the logo. It never contains server code, credentials or merchant data, and it ships no hooks or scripts that run on your machine. `scripts/validate.mjs` checks all of that in CI; see [SECURITY.md](SECURITY.md).

To check a change locally:

```bash
node scripts/validate.mjs
```

### Local setup

Copy the contents of [Railbed/railbed-cursor-plugin](https://github.com/Railbed/railbed-cursor-plugin), including `.cursor-plugin/plugin.json`, into `~/.cursor/plugins/local/railbed/`. Run **Developer: Reload Window**. In **Customize**, verify the Railbed skills and the `plugin-railbed-railbed` server. Avoid loading a second marketplace copy. [Grok Build's plugin guide](https://docs.grok.com/build/agents-window/plugins) describes local import settings.

## Links

- [Railbed MCP guide](https://railbed.com/docs/mcp/)
- [API reference](https://railbed.com/docs/api/) and [webhooks](https://railbed.com/docs/webhooks/)
- [Support](https://railbed.com/contact/) · support@railbed.com
- [Privacy policy](https://railbed.com/privacy/) · [Terms](https://railbed.com/terms/)
- Security reports: security@railbed.com

Railbed is made by Railbed, LLC. The logo is Railbed's own mark.

## License

[MIT](LICENSE)
