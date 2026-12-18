---
name: railbed-integrate
description: Implement or extend a Railbed integration (checkout, payment tracking, Discord roles, Telegram access, invoices or webhooks) from the current docs.
---

Use the `integrate-railbed` skill. First trace a purchase in the authorized workspace, cite the files and propose the smallest Test integration.

Work out which shape I need from my request and the code, read the current contract with `railbed_docs_search` and `railbed_docs_read`, and cite the URLs you relied on. Keep secret keys and signing secrets as environment-variable names, call the API only from the server, send the signed-in user's email from the server's own record when creating a session when appropriate, save an idempotency key before creating a session or an invoice, verify webhook signatures on the raw body, and fulfil only from a verified `paid`. Keep tracking links private. Check community account confirmation and membership separately. If no repository is open, give me the snippets and the steps to run on my server. Finish with what you verified and what still has to happen in Railbed Developers.
