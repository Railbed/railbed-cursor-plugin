---
name: railbed-test-checkout
description: Simulate paid, underpaid, declined and failed outcomes on a started Test payment and check webhooks and fulfilment.
---

Use the `test-railbed-checkout` skill.

Run only the simulations I request. Confirm the business, Test mode, Full access and the exact started payment ID before calling `railbed_simulate_payment`. Warn me about real signed Test webhook requests and Discord roles. Telegram Test uses a sample channel. Stop on Live or an ambiguous ID. Use a new payment for each terminal scenario. Report the stored status, delivery outcome and actual grant separately. Never retry a timed-out simulation blindly.
