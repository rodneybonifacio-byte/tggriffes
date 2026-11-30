# Project rules

- Compare local and Shopify catalog status through the read-only `audit_active_products` action in the existing Shopify sync function; mappings alone do not prove Shopify status, and the audit must never change products.
- Share billing calculations between frontend and edge functions; use paid annual invoice coverage dates to suppress covered monthly charges and cancel covered unpaid invoices only after bank confirmation.
- Storefront checkout must explicitly insert draft orders even for staff sessions, then release reservations and finalize; this prevents premature or double stock deductions.
- Shopify inventory repairs use bounded, resumable batches and read back location quantities; this avoids truncated mapping queries and request timeouts without touching prices.- Shopify home changes are written to an unpublished theme copy first via shopify-sync `theme_asset` and copied to the live theme only after user approval; themes cap templates at 25 sections.
