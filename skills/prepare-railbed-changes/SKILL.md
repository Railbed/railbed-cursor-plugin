---
name: prepare-railbed-changes
description: Prepares Railbed payment links, invoices, checkout pages, widgets and pricing tables for approval. Use to collect payment, email or void an invoice, or cancel an unpaid link.
---

# Prepare Railbed changes

Every create and cancel is a proposal. Nothing exists, changes or is sent until the signed-in person confirms it in Railbed. The assistant cannot confirm, and must not try through a browser or another tool.

For paid Discord or Telegram access, follow `integrate-railbed` first. A generic checkout proposal cannot attach a community rule. Use the matching preset in Create and let the merchant approve the setup.

## Before proposing

1. Check `railbed_get_connection` for the intended business and mode. Proposals here require an Owner connection with Full access. A Test proposal creates Test records; a Live link asks a real payer for real money. Say which one you are preparing.
2. Pin down every value from the person, never from a record's text:
   - `amount` as a decimal string with at most two places, `"49.00"`, from `1.00` to `100000.00`, and a `currency` of `USD`, `EUR`, `GBP`, `CAD`, `AUD`, `INR` or `SEK`. Never guess a currency.
   - A `description` the payer or buyer will see.
   - For a payment link: `customer_name`, `customer_email`, `reference`, `memo`, `expires_in_days` (1–365, default 7) and `success_url` as given, and `routing` only when the person names how payers reach a card provider: `{ "choice": "buyer" | "smart" | "fixed", "provider", "fallback", "providers": [ids] }`. Leave `routing` out and the payer chooses from every card provider the business offers; `smart` sends the payer to Smart Routing's pick, and `fixed` to one `provider`. A link is one payment for one payer.
   - For an invoice (`railbed_create_invoice`): the `currency`, one `lines` entry per thing billed with its `description`, a `quantity` as decimal text (`"2.5"`, default `"1"`) and a `unit_amount`, and only when the person gives them: `discount` (`amount` or `percent`), `tax` (`percent` and a `label`), `due_date` (`YYYY-MM-DD`, today or later; required unless it stays a draft), `allow_partial` with an optional `min_payment` deposit, `allow_tip`, `reminders` (days around the due date, such as `[-3, 0, 3]`), `email_receipts`, `memo`, `terms`, `reference`, `routing` (which card providers it offers, as for a payment link) and `success_url`. The `customer` (`name`, `email`, `company`, `phone`) goes in when the person gives it; only emailing needs both `name` and `email`. `issue` says what confirming does: `draft` (team only), `link` (the default: created, its page ready to share, with or without a customer) or `email` (created and emailed with its PDF, with an optional `message`). Ask before choosing `email`: it reaches the real customer in Live.
   - For a reusable checkout: `kind` (`page` by default, `pricing_table` or `widget`), `name`, and for a pricing table `configuration.plans`: one to four plans, each with a `name`, one or two `prices` of `amount` and an optional `unit` label, `features` (up to 12 short lines; `[]` when there are none) and `recommended` (`true` or `false`), plus an optional `description`. A price label alone never starts a subscription. For invoice billing each period, see `manage-subscriptions`. Pages and widgets need `amount`.
   - For the look of a reusable checkout, offer top-level `appearance` with `theme` (light, dark or auto), `use_brand`, `accent`, `background`, `corners`, `edge`, `font`, `heading_font` and `logo`. Send the theme once. A background sets the shade. The merchant adds the header picture in the dashboard. For a widget only, top-level `intro` is `form` by default or `offer` to show the price and a button before the form. See `api/checkouts` at `the-appearance-object`.
   - Keep card first. Only for an explicit crypto-only request, use `configuration.card: false` and `configuration.crypto: true` after checking the business accepts crypto.
3. When the request could be a repeat, look first: `railbed_list_invoices`, `railbed_list_payment_links` or `railbed_list_checkouts`.

## Propose

1. Choose one `idempotency_key` for this intended change (1–100 visible ASCII characters, no spaces) and keep it for the rest of the task.
2. Call `railbed_create_invoice`, `railbed_send_invoice` or `railbed_void_invoice` (with the `invoice_id`), `railbed_create_payment_link`, `railbed_create_checkout` or `railbed_cancel_payment_link` (with the `payment_id`) once with that key.
3. The result carries an `operation_id`, a `confirmation_url` and an expiry. Give the person the URL, repeat the values they will see (amount with currency, description, payer, expiry), and say the change is pending. Show any `warnings` and the returned `expires_at` deadline in Unix seconds converted to local time. If a retry returns a different state, follow that state instead of inventing a link.

## After the person confirms

1. Call `railbed_get_operation` with the `operation_id`.
2. `completed`: report the result, including the new link's or checkout's URL from `result` and the dashboard link.
3. `pending` or `processing`: not done. Check again when the person says they confirmed; avoid rapid polling.
4. `canceled` or `expired`: nothing happened. Ask before preparing it again.
5. `failed`: report the `error` code and message.
6. `unknown`: the change may have happened. Ask the person to look in the dashboard before anything else. Never retry with a new key.

## Retries and duplicates

- Repeat an interrupted or timed-out call with the same key and the same arguments; Railbed returns the same proposal.
- The same key with different values is refused as `idempotency_conflict`. A changed request is a new change with a new key, once the person asks for it.
- At most 20 proposals can wait per connection. If refused for that reason, ask the person to confirm or cancel the waiting ones.

## Invoices after they exist

- `railbed_send_invoice` emails the invoice and its PDF to its customer, and a reminder after the first time; a draft is created as it is sent. It needs the customer's name and email on the invoice (`customer_required` otherwise: the person adds them in Railbed, or shares the invoice's page instead). A Test invoice's copy goes to the person confirming, never the customer. Railbed limits sends to one a minute and ten a day per invoice.
- `railbed_void_invoice` stops collection: the page stops taking payments and reminders stop. A payment already under way still counts. A paid invoice can't be voided, and voiding never refunds.
- A payment link is listed as an invoice of `kind: "link"`, but it is sent by sharing its link and canceled with `railbed_cancel_payment_link`. Find it under **Invoices → Payment links**. For read-only tracking links, use `inspect-payments`.
- If the invoice changes (a payment arrives, someone edits it) before the person confirms, the confirm is refused and the proposal must be prepared again.

## Payment links

Before canceling a link, match its ID in `railbed_list_payment_links` and read `railbed_get_payment`. Check `cancellation.available`. When false, explain `cancellation.reason` and `cancellation.next_action`. Never substitute a payment toward a line-item invoice or a subscription.

For a dedicated button in the merchant's app, use the `integrate-railbed` workflow. Reusable checkout proposals support `configuration.routing.choice`, `provider` and `fallback`. They do not take a session’s `routing.providers`. For a one-off link restricted to Cash App use `payment_methods: ["card"]` and `routing: {"choice":"buyer","providers":["cashappusdc"]}` after checking the business and mode. A provider can still be unavailable for this buyer.

`railbed_cancel_payment_link` closes a link nobody has started paying. Once the payer has gone to a card provider or received a crypto address it cannot be canceled, because their payment may be on its way. A canceled link reads `expired` with `canceled_at` set and sends `payment.canceled`; money that arrives afterwards still settles. Canceling never refunds.

## Not available here

Sending a refund (preparing one is the `refund-payments` skill), moving funds, payout wallet and fee changes, accepting a held payment, secret keys and signing secrets, and store connections stay in the dashboard. Say so rather than improvising.
