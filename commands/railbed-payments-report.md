---
name: railbed-payments-report
description: Total paid payments for a period with railbed_get_payment_summary, each currency and settlement asset kept separate.
---

Use the `inspect-payments` skill.

Check the business and mode. Resolve the period and timezone before calling `railbed_get_payment_summary` with inclusive `from` and exclusive `to` and explicit offsets. Split at 31 days or less. Show paid attempts by `paid_at`, each currency separately, and settlement by method, network and coin with missing counts. Leave unknown networks unknown. An assigned direct card can have no wallet transfer. Do not infer wallet balances, unique orders or totals from a page. Mark Test figures simulated. Omit tracking links and buyer data.
