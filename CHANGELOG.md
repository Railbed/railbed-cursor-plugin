# Changelog

## 1.11.1 — 2026-12-27

- Clarify which tasks require an Owner, when to use a tracking link and how to reconcile payments, refunds and missing settlement figures.
- Check store imports and shipments after confirmation. Keep requests for a list or a diagnosis read-only.
- Use the pinned setup CLI with the reference guides and connection endpoint at `https://railbed.com/checkouts.md`.
- Shorten skill descriptions and add review checks for retries, invoice payments and Commerce orders.

## 1.11.0 — 2026-12-25

- New skill, `run-online-store`: set up and run a Railbed Commerce store with the merchant. Read the store, its products and orders, then prepare products, delivery, tax, discounts, pages, the look, a Shopify import, tracking numbers and opening for the person to confirm in Railbed. Commerce isn't open to every business yet.
- Needs server 1.20.0 for the store tools. Everything else works as before.

## 1.10.1 — 2026-12-18

- Trace one purchase in the connected project before recommending a Railbed integration. Cite the existing files and plan Test coverage without reading private data.

## 1.10.0 — 2026-12-18

- Compare checkout conversion by segment, inspect event timelines and suggest a measured website or app experiment.

## 1.9.2 — 2026-12-18

- Use provider-specific checkout sessions for dedicated buttons. Match current offers by ID and preserve restrictions across attempts.
- Check late payments, refund recovery and webhook retry timing. Distinguish REST simulation outcomes from the four supported by MCP.

## 1.9.1 — 2026-12-17

- Separate a paid payment, webhook acceptance and actual fulfilment. Check the exact attempt before advising a retry.
- Save verified events and their work together. Prevent duplicate grants and investigate delayed deliveries using timestamps.

## 1.9.0 — 2026-12-14

- Request read-only tracking links for individual payments on demand with Railbed MCP 1.18.0. Keep payout details private.
- Guide paid Discord and Telegram setup, check membership separately and explain what Test actually changes.
- Use the Grok Build name and distinguish Grok Bot’s direct MCP connection from a plugin install.
- Set checkout appearance and the widget opening screen. Include public customer pictures when integrating the API.
- Follow the current provider instructions, distinguish payment links from invoices and defer wallet setup until Live.

## 1.8.0 — 2026-12-10

- New skill, `refund-payments`: read a business's refunds (`railbed_list_refunds`, `railbed_get_refund`; a payment's `amount_refunded` and `refunded`) and prepare a refund of a paid payment with `railbed_create_refund` for the person to confirm in Railbed. The skill says what a Railbed refund is: money the business sends from its own wallet, with Railbed asking the buyer where to send it and checking it arrived, or a refund made another way recorded and never verified. Sending, a new address, asking again and cancelling stay on the refund's page.
- The skills, README and SECURITY.md no longer say the tools can't refund: they can prepare a refund, never send one. The integration skill teaches `POST /v1/refunds`, `refunds:write`, `amount_refunded` and the `refund.*` webhooks, and lists every create that honors `Idempotency-Key`.
- The fee setting is named as Railbed shows it now: Settings → Customize Fee Structure (the reviewer's check is "Fee structure").
- The integration skill names Cash App's button by its current id, `cashappusdc` (Railbed's own Cash App replaced `cashapp` on 2026-12-10).
- Needs server 1.17.0 for the refund tools; everything else works as before.

## 1.7.2 — 2026-12-08

- Who pays the fees, corrected: Railbed's own checkout keeps showing the merchant's price, `amount`, even when the buyer pays a share of the fees; the card provider asks for `amount_total` at the payment step. The integration skill now says to show `amount` before sending the buyer to Railbed (never raise the shown price), and the reviewer flags an app that shows `amount_total` there. 1.7.1 said to show `amount_total`; checking and fulfilling on `amount`, and adding no surcharge, are unchanged.

## 1.7.1 — 2026-12-08

- Who pays the fees: the integration skill teaches `processing_fee_share` on a checkout session and `amount_total` (`amount` plus `processing_fee`) on the session, the payment and each webhook's payment. Show the buyer `amount_total`; keep checking and fulfilling on `amount`, the price. The reviewer flags an app that shows the price as the total when a fee applies, compares `amount_total` with the order, or adds its own surcharge.
- Server 1.16.0 returns `processing_fee` and `amount_total` on `railbed_get_payment`; no new tools.

## 1.7.0 — 2026-12-05

- New skill, `improve-conversion`: read the business's customer journeys to see where Live buyers drop off (Viewed, Started, Went to a provider, Paid), where unpaid buyers stopped, and what converts by item, source, country, device and way to pay, open one buyer's visits and steps, and suggest changes grounded in those figures. It only reads.
- Needs server 1.15.0 for `railbed_list_customer_journeys` and `railbed_get_customer_journey`; everything else works as before.

## 1.6.1 — 2026-12-02

- A buyer the business already named isn't asked for their email again: the integration skill, the `railbed-integrate` command and the reviewer teach sending the signed-in user's email from the server's own record (`customer_email`, with `customer.name` when the checkout asks for a name) when the server creates a checkout session. Railbed's page then opens on the ways to pay, showing "Paying as …", on the hosted page, in `Railbed.open` and in an embed opened with `session="pay_…"`, and an own-UI button goes straight to its provider with the email set. Taking that email from the browser, or relying on the embed's `email` attribute to skip the step, is a finding.
- The test skill says such a session starts by itself when its page opens, so opening it is enough before a simulation.
- No new tools; works with the same server as 1.6.0.

## 1.6.0 — 2026-12-01

- Own buttons for each way to pay: the integration skill and the reviewer teach a separate Cash App, PayPal, Venmo, Apple Pay or Crypto button in the merchant's own checkout screen. Each button is the started session's provider found by `id` (Apple Pay falls back to `stripe` or `topper` under the dedicated route's minimum), Crypto opens the session's new `crypto_url`, a missing provider hides its button and a fallback stays.
- The assistant can read the business's card providers and what a buyer would be offered for an amount with `railbed_list_payment_methods`.
- Needs server 1.14.0 for `railbed_list_payment_methods`; everything else works as before.

## 1.5.0 — 2026-11-23

- New skill, `manage-subscriptions`: answer who is subscribed, past due or in a trial and what recurring revenue and churn look like (kept per currency), and prepare subscribing a customer to a plan, cancelling now or at the end of the paid time, pausing, resuming or keeping a subscription, for you to confirm in Railbed. Each period is an invoice the customer pays themselves; the assistant never describes it as an automatic charge.
- Needs server 1.11.0 for the subscription tools; everything else works with 1.9.0.

## 1.4.0 — 2026-11-22

- Invoices: The assistant can list and read invoices (`railbed_list_invoices`, `railbed_get_invoice`) and prepare an invoice with line items, discount, tax, a due date, part payments and reminders, or emailing or voiding one, for you to confirm in Railbed (`railbed_create_invoice`, `railbed_send_invoice`, `railbed_void_invoice`).
- Payments read by the assistant carry the invoice they're toward (`invoice_id`) and any `tip`.
- An invoice needs a customer's name and email only to be emailed; one shared by its link can go without them. Invoices also take the card providers they offer and the page the payer lands on after paying.
- The integration skill and the reviewer cover invoices made through the API: `POST /v1/invoices` honors `Idempotency-Key` as checkout sessions do, the `invoice.*` webhook events go only to an endpoint that names them, `PATCH /v1/webhook_endpoints/:id` changes an endpoint's events, and an invoice can pay another saved wallet with `payout_wallet_id`.
- The webhook skill names the invoice events and says an endpoint a tool added through the API is removed once its receiver answers 410 Gone.
- Needs server 1.9.0.
- The README asks for an invoice where it used to ask for a payment link, and names server 1.9.0 as the version it needs.

## 1.3.1 — 2026-11-17

- The author, publisher and copyright name Railbed, LLC, the company behind Railbed. Nothing else changed.

## 1.3.0 — 2026-11-17

- The integration skill starts from the tested recipe for the project's stack and the playbook at checkouts.md, instead of a blank page, and ends with the Test proof.
- Keys without pasting: where it can run commands, the agent gets the app's secret key and webhook signing secret with `npx checkouts.md login` and `npx checkouts.md webhook`, after one approval in the person's browser.
- The webhook skill no longer carries a dated note about older endpoints; it says to check an endpoint's `events`.
- Server 1.7.0 ranks documentation search by the question's words, describes every tool parameter and points integration work at the docs tools and recipes in its instructions.

## 1.2.0 — 2026-11-07

- Payment links can be paid for 1 to 365 days (7 by default) and can choose their card providers with `routing`; left out, the payer chooses from every provider the business offers.
- Prices can also be in Indian rupees (`INR`) and Swedish kronor (`SEK`).
- The payments skill reports what reached the wallet in US dollars, whatever the coin (`merchant_received_usd`, and `received_usd` in period totals).
- The integration skill points the agent at the OpenAPI document for exact `/v1` schemas.
- Needs server 1.5.0.

## 1.1.0 — 2026-10-30

- The integration skill covers embedded checkout for signed-in users: the embed asks the merchant's server for a session at Continue, and the server makes it from a saved checkout with `POST /v1/checkout_sessions`. It points the agent at the existing-app guide.
- Server 1.3.0 returns each checkout's `slug`, the value that request takes as `checkout`.
- The manifest's `repository` names the renamed public repository, `Railbed/railbed-cursor-plugin`.

## 1.0.0 — 2026-10-22

- First release for Cursor and Grok Bot.
- Connects to Railbed's hosted MCP server at `https://mcp.railbed.io/mcp` (server 1.2.0 or later) with OAuth sign-in.
- Skills for connecting an account, building an integration, testing checkout in Test mode, inspecting payments, diagnosing webhooks and preparing browser-confirmed changes.
- A Railbed rule, a read-only integration reviewer agent and slash commands for the common workflows.
